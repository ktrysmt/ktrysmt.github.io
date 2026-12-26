---
layout: post
title: "tmuxでもcmux chiefしたい"
date: 2026-12-26 02:33:45 +0900
categories: [AI Engineering]
published: true
description: "1つのClaude Codeと会話するだけで、tmuxの各windowで動くClaude Codeやzshに作業を任せられるzsh plugin「servant」の紹介。使い方と、監視や送信の実装について。"
tags:
  - tmux
  - zsh
  - claude-code
  - ai-agent
---

[](https://github.com/ktrysmt/servant){:.card-preview}

[cmux](https://github.com/manaflow-ai/cmux) の次期版 [cmux NEXT](https://cmux.com/next) には、[Chief](https://cmux.com/next/docs/home-and-chief) というアシスタントが入っています。Chief に普段の言葉で頼むと、Chief が coding agent を専用の workspace で起動し、様子を見て、結果を同じ会話で報告してくれます。

これを tmux でもやりたい。ということで `servant` という zsh plugin を作りました。

以前 [Claude Code の状態を tmux の window 名に出す記事](/blog/tmux-window-claude-status/)を書きました。window 名に状態を出したのは、「どの window が終わったか」を自分の目で確かめるためでした。今回の servant では、window を見て回る役も Claude Code に任せます。


## コンセプト

1. 会話の相手は1人 - 利用者は servant という1つの Claude Code とだけ会話します。window の作成、指示の送信、結果の報告は servant がやります。
2. 任せる相手は普通の tmux window - servant が管理する window を worker と呼びます。中身はいつもの Claude Code か zsh なので、気になったら window を切り替えて直接操作できます。
3. 頼まれていない window には触らない - servant が操作するのは、servant が作った window と、利用者が名指しで任せた window だけです。
4. 待つだけの処理に LLM を使わない - 監視や順番待ちは Python のスクリプトがやります。

## 構成

```mermaid
graph TD
    USER["利用者"]
    SERVANT["servant<br>利用者と会話する Claude Code"]
    CLI["servant-worker<br>送信・監視・記録をするコマンド"]
    DB[("servant.db<br>sqlite")]
    W1["window 1<br>Claude Code"]
    W2["window 2<br>Claude Code"]
    W3["window 3<br>zsh"]
    USER -->|会話| SERVANT
    SERVANT -->|実行| CLI
    CLI -->|変化があれば起こす| SERVANT
    CLI --> DB
    CLI -->|入力| W1
    CLI -->|入力| W2
    CLI -->|入力| W3
    USER -.->|直接操作もできる| W1
    classDef person fill:#4a5568,stroke:#718096,color:#e2e8f0
    classDef core fill:#3d5a6c,stroke:#5f7f92,color:#e2e8f0
    classDef store fill:#5a5240,stroke:#7d7359,color:#e2e8f0
    classDef out fill:#3f3f46,stroke:#63636b,color:#d4d4d8
    class USER person
    class SERVANT,CLI core
    class DB store
    class W1,W2,W3 out
```

servant は worker の操作に、`servant-worker` という Python のコマンドだけを使います。`tmux send-keys` や `tmux kill-window` などの直接実行は、servant 用の設定ファイルの `permissions.deny` で禁止しています。


## 使い方

### インストール

[sheldon](https://github.com/rossmacarthur/sheldon) なら `~/.config/sheldon/plugins.toml` に2行足します。

```toml
[plugins.servant]
github = "ktrysmt/servant"
```

zinit や antidote での書き方は [README](https://github.com/ktrysmt/servant#readme) にあります。

* macOS か Linux、zsh 5.9 以降、tmux 3.2 以降、Python 3.9 以降、Claude Code が必要です
* plugin を入れる前から開いている zsh では、`exec zsh` で plugin を読み込みます

### 起動

tmux の中で `servant` と打ちます。

| コマンド | 動作 |
|---|---|
| `servant` | servant を起動。起動済みなら servant の window に移動 |
| `servant --model sonnet` | servant だけモデルを指定して起動。worker のモデルは変わらない |
| `servant list` | worker と状態の一覧 |

### 頼み方

servant には普段の文で頼めます。window は `%2` のように、tmux のステータスラインに出ている番号で指定します。

| 入力 | 動作 |
|---|---|
| `%2 はどうなってる?` | window 2 の画面を読んで答える |
| `%2 でテストも直して` | window 2 に指示を送る。以後 window 2 は worker になる |
| `/servant:new @~/src/app テストを直して` | 新しい window で Claude Code を起動し、依頼を原文のまま送る |
| `/servant:next %2 次は README を直して` | window 2 の作業が終わるのを待ち、`/clear` してから依頼を送る |

今の会話の続きなら普段の文、新しい window で始めるなら `/servant:new`、同じ window で会話を空にして始めるなら `/servant:next`、という使い分けです。

`/clear` の前には、worker の最後の回答の全文を保存します。「さっきの回答をファイルに出して」や「前の会話を開き直して」と servant に頼めば取り出せます。

### tmux.conf

`tmux.conf` に2行足すと、worker の window 名の前に `+` が付きます。

```tmux
set -g window-status-format         '#I:#{?@servant-window,+,}#W#F'
set -g window-status-current-format '#I:#{?@servant-window,+,}#W#F'
```


## 実装

### 変化があるまで servant を起こさない

servant は `servant-worker watch` をバックグラウンドの Bash として起動しておきます。`servant-worker watch` は5秒ごとに worker の状態を読み、対応の要る変化があると終了します。コマンドが終わると Claude Code が servant を起こすので、servant はそこで worker の結果を読んで報告します。

作業の終了だけでなく、質問や権限確認で止まっている worker も知らせます。変化がない間は LLM が動かないので、利用枠を消費しません。

### 送る前に確かめる

`tmux send-keys` は、相手が何をしていても文字を送ってしまいます。権限確認の画面に文字を送ると、Claude Code は文字を回答として扱います。そこで `servant-worker send` は送信の前に worker の状態を確かめ、次のどれかに当てはまれば何も入力しません。

- Claude Code が作業中、または質問や権限確認の回答待ち
- 入力欄に書きかけの文がある
- copy mode に入っている
- servant が最後に指示を送った後で、利用者が同じ window に直接入力した

書きかけの文を調べる方法は、Claude Code と zsh で違います。Claude Code では、画面から入力欄の枠を読みます。zsh はプロンプトの形が人によって違うので、画面からは判別できません。代わりに ZLE の hook で、入力行の文字数をファイルに書いています。

```sh
function _servant_line_changed() {
  builtin emulate -L zsh
  _servant_line_write $(( $#PREBUFFER + $#BUFFER ))
}
```

利用者がパスワードを打っていることもあるので、書くのは文字数だけです。servant を zsh plugin の形で配っているのは、ZLE の hook を各 window の zsh に読み込ませるためでもあります。

### `/servant:next` はモデルを通さない

`/servant:next` は Claude Code の `UserPromptExpansion` hook で受け取ります。hook が依頼を sqlite に登録し、`servant-worker deliver` というプロセスが、worker の手が空いたところで `/clear` と依頼を送ります。`/clear` してよいかどうかをモデルに判断させないための作りです。

### コンテキストの引き継ぎ

worker のコンテキスト使用率が40%以上のときは、会話の要点を worker にファイルへ書かせ、`/clear` し、書いたファイルを読ませてから次の指示を送ります。

使用率は Claude Code の statusline にしか渡されないので、引き継ぎを使うには statusline の設定に `servant-context` を挟む必要があります。設定しなければ、servant は引き継ぎなしで今の会話に指示を送ります。


## 補足

### Chiefとの違い

| | cmux の Chief | servant |
|---|---|---|
| 動く場所 | cmux NEXT（Mac アプリ） | tmux（macOS、Linux） |
| 任せる相手 | Claude Code、Codex など | Claude Code、zsh |
| 画面 | メッセージアプリ風の Home | いつもの tmux window |

会話や差分をアプリの画面で見たい、Codex なども使いたいという場合は cmux のほうが向いています。servant は、今の tmux の環境に Chief のような役だけを足したい人向けです。

### 権限

servant は `servant-worker` を許可の確認なしで実行します。つまり、worker の Claude Code に許可してある操作は、servant の指示でも実行されます。

push や削除などを worker に指示する前には利用者に尋ねるよう、servant に指示しています。ただし尋ねるかどうかを決めるのはモデルなので、強制力はありません。絶対に止めたい操作は、Claude Code の設定の `permissions.deny` に書いておくのがよいです。

### Claude Codeの更新に弱い

servant は Claude Code の画面と `~/.claude` 以下の記録を読んで動いています。どちらも Claude Code の更新で形式が変わることがあります。形式が変わると、`servant-worker` は送信を中止してエラーを返します。動作を確かめた Claude Code の版は 2.1.358 です。


## おわり

servant はもともと [dotfiles](https://github.com/ktrysmt/dotfiles) に置いていたもので、再配布しやすいように zsh plugin として切り出しました。切り出しの作業も、dotfiles時代の servant に頼んで別の window でやらせてます。

思考や命令をつぎつぎにenqueueしていくのがシングルスレッドな脳に合ってるみたいで体感でかなり効率が上がりました。久々に楽しさが戻ってきた。


### 参考

- <https://github.com/ktrysmt/servant>
- <https://github.com/manaflow-ai/cmux>
- <https://cmux.com/next>
- <https://cmux.com/next/docs/home-and-chief>
