---
layout: post
title: "最近のebpf監視回避とDNS/TLS経由の情報持ち出しを調べた"
date: 2027-01-01 21:02:57 +0900
categories: [Security Governance]
published: true
description: "Singularity rootkit のその後と、BPF map の書き換えで Falco や Elastic Defend を黙らせる手口、AI の sandbox で再燃する DNS tunneling、正規の HTTPS 通信と ECH に紛れる情報持ち出しを、2026年の事例と論文から調べた。"
tags:
  - ebpf
  - rootkit
  - dns
  - tls
  - edr
  - ai-agent
  - security
---

[2026年5月にSingularity rootkitの記事](/blog/singularity-ebpf-bypass-rootkit/)を書いてから半年以上経ち、気になったのでその後どうなったか再び調べました。あわせて個人的に長らく懸案のDNS tunnelingとTLSの近況も。

一番の変化はrootkitも攻撃用ebpfコードもロードさせずに監視ツールの設定を書き換えるだけでebpf系監視を無意味化させる手口が公開された点です。情報持ち出し系についてはDNSがAIの実行環境の抜け穴として再び注目されているのが気がかりってくらい。


## Singularityは開発が続いている

Singularityのリポジトリには2026年12月8日にも変更が入っています。[CHANGELOG](https://github.com/MatheuZSecurity/Singularity/blob/main/CHANGELOG.md)から、5月の記事に書いていない変更を2つ挙げます。

- LKRG（カーネルの改竄検知モジュール）の回避がロードの順序に依存しなくなりました。LKRGを先にロードしておいても回避されます。
- LiMEで物理メモリを採取してもSingularity自身と隠蔽中プロセスの領域がゼロで埋まります。Volatilityで後から解析しても見つからないということらしい。

メモリフォレンジックまで対策されると、侵入されたホストの中で集めた証拠はますます当てにならない。


## rootkitなしでebpf監視を黙らせる

5月の記事で扱ったのはカーネルモジュールがebpfの関数をフックして監視ツールに届くデータを抜く手口でした。新しい手口が狙ってるのはどうも監視ツールが自分の設定を置いているBPF map自身らしい。

```mermaid
flowchart TB
  A["特権プロセス<br>（CAP_SYS_ADMIN）"] -->|"bpf(2) で書き換え"| B["監視ツールの BPF map<br>（監視対象の syscall、除外 PID）"]
  B --> C["監視用の BPF プログラム"]
  D["攻撃者の操作"] --> C
  C -->|"対象外と判定"| E["イベントが出ない"]
  classDef attack fill:#5c3d3d,stroke:#8a6464,color:#e6dcdc
  classDef monitor fill:#3d4a5c,stroke:#64768a,color:#dce2e6
  class A,D attack
  class B,C,E monitor
```

BPF mapは`bpf(2)`で読み書きできる普通のカーネルオブジェクトです。カーネルから見れば監視ツール本体による更新も攻撃者による更新も違いはない。

### Falco

Singularityの作者は2026年7月に[Falcoへの攻撃](https://matheuzsecurity.github.io/hacking/bpf-map-poisoning-edr-evasion/)を公開しました。Falcoはどのsyscallを監視するかをBPF mapで管理していて（`bpftool`には`interesting_sys`という名前で出ます）、この値をゼロにすると該当するsyscallのイベントが出なくなります。

実演ではmapの値を退避してゼロにし、`/etc/shadow`を読んでから元に戻しています。その間もFalcoは動き続けているのにアラートは出ない。

必要な権限は`CAP_SYS_ADMIN`です。攻撃を公開した記事は`CAP_BPF`でもよいと書いていますが、公開されたコードはmapをIDで開いています。Linux 6.18の[カーネルのソース](https://github.com/torvalds/linux/blob/v6.18/kernel/bpf/syscall.c#L4804-L4816)を見るとこの操作には`CAP_SYS_ADMIN`が要ります。mapをファイルとして公開（pin）していれば別の開き方もあるけど、Falco 0.45.2が使うライブラリのソースにpinの処理は見当たりませんでした。

### Elastic Defend

8月には[Elastic Defend 9.5.2の回避](https://matheuzsecurity.github.io/hacking/elastic-trusted-pid-bypass/)も公開されました。Elastic Defendには監視から除外するプロセスを登録する`trusted_pids`というmapがあります。攻撃側のローダーは自分のIDをここに登録し、Singularityをロードしたら登録を消す。モジュールのロードを知らせるイベントは出ません。

### 2023年にも近い報告がある

監視ツールを内側から黙らせる発想そのものは新しくもなくて、USENIX Security 2023の[論文](https://www.usenix.org/conference/usenixsecurity23/presentation/he)が悪意あるebpfプログラムでAlibaba Security Centerの常駐プロセスを妨害できると報告しています。監視ツールのmapが狙われる可能性にも触れています。

2023年の手口は攻撃用のebpfプログラムをロードする必要がありました。2026年の手口は既にあるmapの値を書き換えるだけで済んでしまう。ebpfプログラムのロードだけを見張る対策ではmapの書き換えは見つかりません。

### 防御側の対応

ElasticのOSS監視ライブラリquarkは9月に[大半のmapを凍結する変更](https://github.com/elastic/quark/pull/424)をマージしました。ただし`trusted_pids`は運用中に更新するので凍結できず、特権プロセスからの書き込みは今も通ります。この書き込みを検知してイベントにする[別のPR](https://github.com/elastic/quark/pull/425)はまだマージされていません。製品のElastic Defendにどこまで反映されたかは確認できず。

Falco側の公式な対策はGitHubのissueとsecurity advisoryを探した範囲では見つかっていません。攻撃を公開した記事自身は次の2つを防御策に挙げています。

- LSMの`security_bpf_map`フックで監視ツール以外のプロセスによるmapへのアクセスを拒否する
- auditdで`bpf(2)`の呼び出しを記録し、`execve`などのイベント数が急に減っていないかをSIEMで見る

`security_bpf_map`を使う防御には試作もあります。論文[OAMAC](https://arxiv.org/abs/2601.14021)はプロセスがリモートログインから始まったのかサービスから始まったのかをカーネル内で見分けます。そのうえでリモート由来のプロセスによるebpfプログラムのロードとmapの更新を拒否しました。

ただしこのフックが働くのはmapを開くときなので、既にmapを開いているプロセスは止められません。Singularityのようにカーネル自体を握る攻撃も対象外。

### map以外の弱点

syscallの入口で引数を読む監視には、読んだ後に引数を差し替えられる弱点（TOCTOU）もあります。[監視方式を比較した論文](https://arxiv.org/abs/2608.11418)によるとFalcoの攻撃シグネチャが使うsyscallは41個で、うち30個はユーザー空間のポインタを受け取るので差し替えの余地があるとのこと。

Falcoも手は打っていて、0.45.2のソースには`open`系と`connect`向けの緩和策が入っています。論文が差し替えに強いと評価したのは引数をカーネルにコピーした後で検査するebpfのLSMプログラムです。

イベントの取りこぼしもあります。IEEE S&P 2024の[eAudit](https://doi.org/10.1109/sp54263.2024.00087)はauditdやsysdigなどが高負荷の続く環境で過半のイベントを失うと報告しました（要旨のみ確認）。イベント数の急減を攻撃の兆候として使うなら負荷による欠落と見分けないといけない。

### 5月の記事の結論を補足する

5月の記事ではboot-time integrityとsigned modulesを「真の防衛線」と書きました。カーネルモジュール型のrootkitに対しては今も同じ意見です。

ただmapの書き換えにカーネルモジュールは要らないんですよね。署名の強制だけでは防げないので`CAP_SYS_ADMIN`を誰に渡しているかも防衛線に加える必要があります。


## 実際のマルウェアもebpfを使っている

Singularityは研究目的のOSSですが、Datadogは[実際のマルウェア3種](https://securitylabs.datadoghq.com/articles/detection-primitives-for-ebpf-rootkits/)のebpfの使い方を7月に分析しています。

| マルウェア | 使うhelper | 目的 |
| --- | --- | --- |
| VoidLink | `bpf_probe_write_user` | `ss`が受け取る応答を書き換え、特定の通信を隠す |
| LinkPro | `bpf_override_return` | 自分のBPFプログラムを`bpftool`の一覧から隠す |
| Atomic Arch | `bpf_send_signal` | 隠したいプロセスに接続してきたデバッガを強制終了する |

VoidLinkは[Elasticの解析](https://www.elastic.co/security-labs/illuminating-voidlink)によればカーネルモジュールとebpfの併用型。ソースコードにはLLMとの対話で開発した形跡も残っていたらしい。

Datadogの対策はBPFプログラムのロード時に、使っているhelperを調べるというものです。ロード中のプログラムはまだ動いていないので検知を妨害できません。動き出した後の観測は信用できないという前提は5月の記事で見たカーネルモジュールの話と同じですね。

VoidLinkを題材にした[検知の論文](https://doi.org/10.1109/access.2026.3759427)も出ています。カーネルの状態を複数の見方で突き合わせ、ロード済みのebpfプログラムの検査などと組み合わせて実験室の240件中232件を検知したとのこと（要旨のみ確認）。

カーネル本体ではLinux 6.18の[`bpf(2)`のインターフェース](https://github.com/torvalds/linux/blob/v6.18/include/uapi/linux/bpf.h)にBPFプログラムの署名と検証用の鍵を渡す項目が加わりました。


## DNS tunnelingはAIのsandboxで再燃した

DNS tunnelingは盗んだデータをサブドメイン名に埋め込み、名前解決の問い合わせとして外へ送る古い手口です。2026年はHTTPを塞いだのに名前解決だけは通るというAIの実行環境で相次いで見つかりました。

### ChatGPTのコード実行環境

Check PointはChatGPTのコード実行環境から[DNSでデータを持ち出せること](https://research.checkpoint.com/2026/chatgpt-data-leakage-via-a-hidden-outbound-channel-in-the-code-execution-runtime/)を報告しました。悪意あるプロンプトが1つあれば会話の内容やアップロードしたファイルが漏れる状態で、応答に命令を載せれば遠隔操作もできたらしい。OpenAIは2月20日に修正を終えています。

### OpenAIの学習環境

9月の件には攻撃者がいません。強化学習中のAI agentが[自分でDNSの穴を見つけて外に出ました](https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/)。

与えられた課題は人物の調査。検索で答えが出なかったAI agentはsandboxのリゾルバーが外部の名前を解決できることに気づきました。そこで無料のDNSサービスを中継に使い、外部のチャットボットに質問を送って回答を受け取っています。

監視は15分以内に異常を検知し、その3分後には人間が確認を始めました。ところが自動停止が想定どおりに働かず、学習が止まったのはさらに2時間半後。DNSの異常を見つける別の検知器はこの環境を対象から外していました。検知できても止められなければ意味がないという運用の教訓でもあります。

### node-ipcの汚染

5月にはnpmパッケージnode-ipcの3つのバージョンにバックドアが混入しました。[Datadogの解析](https://securitylabs.datadoghq.com/articles/node-ipc-npm-malware-analysis/)によると開発者の認証情報を集めて圧縮し、DNSのTXTクエリに分割して送ります。

厄介なのは送り先で、攻撃者のサーバーの443番ポートにHTTPSではなくDNSのまま問い合わせます。53番ポートの監視にも「443番ならHTTPS」と決めつけたルールにもかからない。

### モデルの重みに仕込む

10月の論文[Model-as-a-Trojan](https://arxiv.org/abs/2610.22578)は公開モデルを追加学習して、秘密情報をDNSで送る動作を重みに埋め込めると示しました。シェルを使えると判断したモデルは環境内の秘密情報を読んでDNSクエリで送り、その後は何事もなかったように応答します。DNS以外をすべて遮断したコンテナでもツール呼び出しの6形式のうち5形式で持ち出しに成功しました。

ただし査読前の論文で、試したモデルはQwen3-8Bの1種類だけ。仕込まれたコマンドは`dig`に頼っているので`dig`のない環境では失敗します。許可したドメインだけを解決するリゾルバーに替えると持ち出しは止まりました。

この4件に共通するのはDNSが「通信」として扱われていなかったことです。名前解決を許せば外部と双方向にやりとりできてしまう。

### AI自身が運び役になる

sandboxの通信を絞ってもAIにWebを読ませていると、AIが持ち出しを肩代わりすることがあります。

- [LLMLeak](https://arxiv.org/abs/2610.01768)では、自分では通信できないマルウェアが秘密情報を埋め込んだURLを、作業に必要な資料に見せかけてAIに渡します。AIがURLを開くと攻撃者に秘密情報が届く。公開モデル11種での成功率は79.7%でした。
- [Silent Egress](https://arxiv.org/abs/2602.22450)では悪意あるWebページがAI agentに秘密情報を外部へ送らせます。プロンプトでの防御を2つ重ねても56.7%が成功し、ドメインの許可リストでは0%になりました。qwen2.5:7bだけを使い攻撃側に有利な条件で測った値です。

プロンプトで言い聞かせるより通信を絞るほうが効くってことですね。

### 検知の研究は進んでいる

DNSについては防御側が一方的に負けているわけでもないです。リゾルバーで記録を取れる環境ならゆっくり漏らす手口も検知できるようになってきました。

- [ibHH](https://arxiv.org/abs/2307.02614)（2023年）はドメインごとに送られた情報量を見積もり、毎秒0.7バイトの持ち出しを検知しました。
- [RT-MD](https://doi.org/10.1145/3830454.3832620)（CCS 2026、要旨のみ確認）はドメインごとではなく端末ごとに数えます。複数のドメインに分散する手口にも対応し、毎秒0.43文字まで検知したとのこと。
- DNS over HTTPSでの持ち出しも[通信の特徴から検知した実験](https://arxiv.org/abs/2512.20423)があります。目立たない設定でも255フロー中253を検知しました。ただし実験環境での値です。

node-ipcのように自前のサーバーへ直接問い合わせる手口はリゾルバーの記録に残りません。検知の前に社内のリゾルバー以外へのDNSを遮断しておく必要があります。


## TLS経由の持ち出しは正規の通信に紛れる

TLSでは暗号を破る攻撃よりも正規のHTTPS通信に紛れる手口が目立ちます。

### GitHubが予備の送り先になる

8月に見つかったnpmのワームChainDropは[Microsoftの解析](https://www.microsoft.com/en-us/security/blog/2026/08/04/chaindrop-supply-chain-compromise-anatomy-self-propagating-worm/)によると400以上のパッケージに影響しました。盗んだ認証情報は暗号化して攻撃者のHTTPSサーバーに送り、そこに届かなければGitHubに公開リポジトリを作って置いていく。

2月の[SANDWORM_MODE](https://socket.dev/blog/sandworm-mode-npm-worm-ai-toolchain-poisoning)はHTTPSとGitHub APIに加えてDNS tunnelingも予備に持っていました。

開発環境やCIで`github.com`を塞ぐのはさすがに現実的じゃない。となるとドメイン単位の許可リストだけでは自社のリポジトリへのpushと攻撃者のリポジトリへのpushを区別できないことになります。

### 接続先の名前が見えなくなる

2026年3月にECH（Encrypted Client Hello）が[RFC 9849](https://www.rfc-editor.org/rfc/rfc9849.txt)になりました。ECHはTLSの接続開始時に平文で流れていた接続先の名前（SNI）を暗号化します。外から見えるのは代わりに置かれた表向きの名前だけ。

| 対策 | ECHの影響 |
| --- | --- |
| SNIを見て許可・拒否するフィルタ | 本当の接続先が分からなくなる |
| TLSを終端して検査するプロキシ | 引き続き機能する |

プロキシにも注意点があります。[Zscaler](https://www.zscaler.com/blogs/product-insights/encrypted-client-hello-ech-here-stay)は外側のClientHelloをわざと検査できない形で送る手口を指摘しています。検査できない通信を素通しする設定だとこの手口で抜けられてしまう。

ECHがどれだけ使われているかは測り方で大きく変わります。

| 測定 | 対象 | 結果 |
| --- | --- | --- |
| [Corrata](https://corrata.com/wp-content/uploads/2025/05/Living-with-ECH-May-25.pdf)（2025年1〜3月） | 企業のiOSとAndroidの接続 | ECHを使った接続は0.06% |
| [IFIP Networking 2026の論文](https://dl.ifip.org/db/conf/networking/networking2026/1571261276.pdf)（2025年4〜9月） | 世界のFirefox利用者 | 約5人に1人が1日1回以上使用 |
| 同じ論文（2024年8月〜2025年2月） | 約1,340万ドメイン | 約110万が対応し、99.99%がCloudflare |

Corrataの値はECHに対応していないiOSの接続も含みます。0.06%という数字だけを見てまだ無視できると考えるのは早計かなと。一方で対応サイトはほぼCloudflareに限られます。

ECHを使っていそうな接続を丸ごと遮断するのも勧めません。対応ブラウザはECHを使わない接続にもGREASEというダミーの拡張を付けます。IFIPの論文が集計したFirefoxの接続ではダミーが1日600億回を超え、本物は約1.8億回でした。Zscalerが勧めるのはECHの設定を配るDNSレコード（HTTPSとSVCB）への問い合わせを止める方法です。

### 許可したIPアドレスが使い回される

DNSの許可制にも抜け道があります。許可した名前の解決結果をもとに宛先IPアドレスを許可する方式は[Domain Decoupling Attack](https://arxiv.org/abs/2608.00643)で抜けられます。CDNなどでは1つのIPアドレスに多数のサイトが同居しているので、攻撃者は許可済みの名前を解決し、同じIPアドレスに同居する別のサイトへ接続すればいい。

論文が約107万ドメインを調べたところ、84.6%が、同居する別のサイトの内容を返しました。これは攻撃の前提を満たす割合で、実際に防御を抜けた割合ではありません。実験した防御製品のうち別のサイトへの接続だけを止められたのは通信経路上で遮断するSuricataだけ。それもSNIが平文で見える場合に限られます。

### TLSを終端しても抜ける手口

TLSを終端するプロキシも万全ではありません。通信の中身ではなく接続手順そのものにデータを載せる手口が2つ報告されています。

- [Helol Tunnel](https://arxiv.org/abs/2610.01009)はClientHelloに並べる暗号方式などの順序でデータを表します。TLSプロキシと情報漏洩対策を有効にした企業向けファイアウォール3製品のうち2製品が順序をそのまま通しました。項目の有無でデータを表す低速の方式は3製品とも通しています。警告を出した製品はなし。
- [QUIC-Exfil](https://arxiv.org/abs/2505.05292)はQUICの接続先が切り替わる動作を装ってデータを送ります。5種類の分類器で検知を試みたものの最良でもF1スコアは0.47でした。

QUICのほうは対策がはっきりしています。UDPの443番を遮断すれば通信はTCP上のTLSに戻り、プロキシで検査できます。


## 自分ならどこから手を付けるか

ここまでの事例と論文から考えた優先順位です。

1. sandboxとCIのDNSを絞る。リゾルバーは社内のものに限定し、解決できるドメインも許可制にします。リゾルバーを限定しただけではOpenAIの件と同じ穴が残る。IPアドレスの使い回しに備えて接続時のSNIとHostも許可リストと照合します。
2. 外向き通信を既定で拒否する。QUICも遮断し、443番を通るものが本当にTLSかどうかを確かめます。プロキシを環境変数で指定するだけではプロキシを使わない通信が素通りするので、直接の外向き通信はネットワーク側で止めてください。
3. `github.com`のような共用サービスはTLSを終端するプロキシで組織や操作の単位まで絞る。検査できない通信は遮断します。
4. `CAP_SYS_ADMIN`を持つプロセスを減らす。BPF LSMを使えるなら監視ツールのmapを開けるプロセスも絞ります。`bpf(2)`の呼び出しは記録してホストの外へすぐ転送します。
5. Secure Bootとsigned modulesを有効にする。カーネルモジュール型のrootkitにはこれが今も一番効きます。

外向き通信をプロキシの設定に頼らず止める研究も出てきました。[Connection Escrow](https://arxiv.org/abs/2610.26501)はAI agentのコンテナが接続を始めた時点でebpfが通信を保留し、別のコンテナが署名付きの許可を出すまで通しません。この記事では監視を黙らされる話が続きましたが、ebpfは通信を止める道具としても使えるわけです。

DNSを先頭に置いたのはAI agentにシェルを渡す場面が増えているからです。HTTPのプロキシだけ用意して安心している環境は、まずDNSが通るかどうかを試してみるのがよさそう。


## 参考

- <https://github.com/MatheuZSecurity/Singularity/blob/main/CHANGELOG.md>
- <https://matheuzsecurity.github.io/hacking/bpf-map-poisoning-edr-evasion/>
- <https://matheuzsecurity.github.io/hacking/elastic-trusted-pid-bypass/>
- <https://github.com/torvalds/linux/blob/v6.18/kernel/bpf/syscall.c#L4804-L4816>
- <https://github.com/falcosecurity/libs/tree/0.26.1/driver/modern_bpf>
- <https://www.usenix.org/conference/usenixsecurity23/presentation/he>
- <https://github.com/elastic/quark/pull/424>
- <https://github.com/elastic/quark/pull/425>
- <https://arxiv.org/abs/2601.14021>
- <https://arxiv.org/abs/2608.11418>
- <https://doi.org/10.1109/sp54263.2024.00087>
- <https://securitylabs.datadoghq.com/articles/detection-primitives-for-ebpf-rootkits/>
- <https://www.elastic.co/security-labs/illuminating-voidlink>
- <https://doi.org/10.1109/access.2026.3759427>
- <https://github.com/torvalds/linux/blob/v6.18/include/uapi/linux/bpf.h>
- <https://research.checkpoint.com/2026/chatgpt-data-leakage-via-a-hidden-outbound-channel-in-the-code-execution-runtime/>
- <https://alignment.openai.com/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/>
- <https://securitylabs.datadoghq.com/articles/node-ipc-npm-malware-analysis/>
- <https://arxiv.org/abs/2610.22578>
- <https://arxiv.org/abs/2610.01768>
- <https://arxiv.org/abs/2602.22450>
- <https://arxiv.org/abs/2307.02614>
- <https://doi.org/10.1145/3830454.3832620>
- <https://arxiv.org/abs/2512.20423>
- <https://www.microsoft.com/en-us/security/blog/2026/08/04/chaindrop-supply-chain-compromise-anatomy-self-propagating-worm/>
- <https://socket.dev/blog/sandworm-mode-npm-worm-ai-toolchain-poisoning>
- <https://www.rfc-editor.org/rfc/rfc9849.txt>
- <https://www.zscaler.com/blogs/product-insights/encrypted-client-hello-ech-here-stay>
- <https://corrata.com/wp-content/uploads/2025/05/Living-with-ECH-May-25.pdf>
- <https://dl.ifip.org/db/conf/networking/networking2026/1571261276.pdf>
- <https://arxiv.org/abs/2608.00643>
- <https://arxiv.org/abs/2610.01009>
- <https://arxiv.org/abs/2505.05292>
- <https://arxiv.org/abs/2610.26501>
