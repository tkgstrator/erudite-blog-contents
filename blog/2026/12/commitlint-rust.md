---
title: CommitGuardでGitHubとGitLabのコミット名義を使い分ける
date: 2026-12-22
description: CommitGuardにGitLabのアカウントを利用したコミット名義のチェックと、リポジトリごとに適用できるコンテンツルールを追加しました。ローカルの変更を調べるscanとGitHubのリポジトリを巡回するauditにも対応しています。
tags:
  - rust
  - git
  - github
  - gitlab
  - commitguard
authors:
  - tkgstrator
---

個人開発ではGitHub、仕事ではGitLabを利用している場合、同じPCで開発しているとコミットの名義を間違える可能性があります。

Gitの設定でディレクトリごとにメールアドレスを切り替えておけばいいのですが、そもそも設定が正しいかどうかは別問題です。

で、コミットの名義が正しくてもソースコードのヘッダーに本名が入っていたり、仕事用の設定ファイルをそのままコミットしてしまったりする可能性もあるわけです。

というわけで[CommitGuard](https://github.com/tkgstrator/commitlint-rust)でこのあたりをまとめてチェックできるようにしました。

## CommitGuard

### GitLab対応

GitHubであれば`gh`でログインしているアカウントを利用してコミットの名義をチェックできるのですが、当然ながらGitLabのリポジトリで同じことをしても意味がありません。

ではGitLabの場合はどうすればいいかというと、GitLabにも`glab`というCLIがあるのでこれを利用します。

```zsh
glab api --hostname gitlab.corp.example user
```

するとログインしているアカウントの情報が取得できるので、以下の優先順位でコミットに利用するメールアドレスを取得します。

| 優先順位 | キー | 内容 |
| --- | --- | --- |
| 1 | `commit_email` | コミット用のメールアドレス |
| 2 | `email` | プロフィールのメールアドレス |

コミット用のメールアドレスが別に設定されている場合があるので、単純に`email`を取得すればいいというわけではないんですね。

あとはGitの`author`と`committer`のメールアドレスが両方ともこのアドレスと一致するかどうかをチェックします。片方だけ正しくてもダメです。

ちなみにGitLabの名義チェックでは名前の比較もコミットメッセージの形式のチェックもしません。テストでも以下のようなコミットが通ることを確認するようにしています。

```zsh
git commit -m "仕事用の変更を追加"
```

仕事用のリポジトリにまで個人開発で利用しているコミットメッセージのルールを適用する必要はないですし。

> GitLabの名義チェックが有効な場合、`glab`がインストールされていなかったり、対象のホストにログインしていなかったりするとコミットやPushは拒否されます。

### 自動判定

毎回リポジトリごとに`gh`と`glab`のどちらを利用するか設定するのもめんどくさいので、`origin`のドメインをもとに判定できるようにしました。

また、GitLabのアカウント情報はキャッシュするようにしています。

GitLabの場合はコミットのたびにAPIを叩きにいくと待ち時間が気になるところですが、実際にキャッシュでどのくらい速くなるのかは今回の変更だけではわかりません。

### rules.json

で、名義以外のチェックもしたいわけですが、公開したくない文字列をチェックするためにその文字列をリポジトリに書いてしまっては本末転倒です。

なのでルールは`~/.config/commitguard/rules.json`に書けるようにしました。

例えば個人用のGitHubと仕事用のGitLabでルールを分けたい場合はこんな感じです。

```json
{
  "schema_version": 1,
  "scopes": [
    {
      "name": "personal-github",
      "remotes": ["github.com/tester/*"],
      "identity": "gh",
      "rules": ["no-work-domain", "no-work-files"]
    },
    {
      "name": "work-gitlab",
      "remotes": ["gitlab.corp.example/**"],
      "identity": "gitlab",
      "rules": []
    }
  ],
  "rules": [
    {
      "id": "no-work-domain",
      "targets": ["message", "diff", "pr"],
      "patterns": [
        { "literal": "corp.example", "case_insensitive": true }
      ]
    },
    {
      "id": "no-work-files",
      "targets": ["path"],
      "patterns": [
        { "glob": ".pr_agent.toml" },
        { "glob": "**/.env.corp" }
      ]
    }
  ]
}
```

この設定だと個人用のGitHubでは仕事用のドメインが差分やコミットメッセージなどに含まれていると弾かれます。

一方で仕事用のGitLabでは当然仕事用のドメインが含まれていても構わないので、メールアドレスのチェックだけをおこないます。

`scopes`にはリモートURL以外にも`gitdirs`でディレクトリのプレフィックスが指定できます。名義のチェック自体が不要であれば`identity`に`passthrough`を指定することもできます。

> `scopes`は最初に一致したものが採用されるので、条件が重複する場合は書く順番に注意してください。

### チェック対象

`targets`に指定できるのは以下の六種類です。

| キー | チェック対象 |
| --- | --- |
| `author` | コミットの作者 |
| `committer` | コミットの作成者 |
| `message` | コミットメッセージ |
| `diff` | 差分 |
| `path` | ファイルパス |
| `pr` | プルリクエスト |

パターンには`literal`、`regex`、`glob`が利用できます。特定のパスやリポジトリだけ除外したい場合は`allow_paths`と`allow_repos`も指定可能です。

個人的にチェックしておきたいのがソースコードのヘッダーです。

```swift
// Created by Alice Smith on 2026/01/01.
struct Delegate {}
```

例えばこういうSwiftのファイルが追加された場合、いくらGitの名義をチェックしてもソースコードには名前が残ったままです。

なので`diff`に対しても名前をチェックするルールを設定しておけば、こういったケースも検出できます。

ただ、検出した文字列をそのまま出力すると今度はCIのログに残ってしまうので、違反時に出力する情報は`rule_id`、`target`、`location`だけにしています。

### Git Hooks

ルールファイルがある場合は以下のタイミングでチェックします。

| Hook | チェック対象 |
| --- | --- |
| `pre-commit` | ステージングされたファイルパスと差分 |
| `commit-msg` | コミットメッセージ |
| `pre-push` | Push対象のコミット |

`pre-push`ではPush対象のコミットを調べるので、最終的なファイルの状態だけをチェックするのとは若干意味合いが異なります。

一度コミットしてから次のコミットで該当箇所を削除しても、最初のコミットには残っていますからね。

### scan

既にコミットしてしまったものや、これからコミットする変更を手動でチェックしたい場合は`scan`が利用できます。

```zsh
commitguard scan --staged --rules ~/.config/commitguard/rules.json
```

これでステージングされた変更とGitの名義をチェックできます。

コミットの範囲とツリーを指定することもできます。

```zsh
commitguard scan --range origin/main..HEAD --tree HEAD \
  --rules ~/.config/commitguard/rules.json
```

コミット単位のチェックでは`git cat-file`で作者やコミットメッセージを取得し、`git diff-tree`でファイルパスや追加された行を調べています。

ルールを追加したあとに既存のファイルもまとめてチェックしたい場合は`--tree`が便利そうです。

### audit

ローカルにあるリポジトリは`scan`でいいのですが、GitHubにあるリポジトリを全部手元に用意するのは正直めんどくさいです。

なのでGitHubのリポジトリを対象にした`audit`も追加しました。

```zsh
commitguard audit --owners my-user,my-org --since 48h \
  --rules-env COMMITGUARD_RULES_JSON
```

この場合は指定したユーザーとOrganizationのリポジトリのうち、直近48時間以内に更新されたものが対象になります。

ルールは環境変数からも読み込めるので、GitHub Actionsやcronで一日一回実行するといった使い方を想定しています。

> ちなみにGitLabに対応したのはコミットの名義チェックで、`audit`の対象はGitHubです。

## まとめ

GitHubとGitLabを使い分けている場合でも、それぞれログインしているアカウントをもとにコミットの名義をチェックできるようになりました。

個人的には名義のチェックだけでなく、ソースコードに入ってしまった名前や仕事用の設定ファイルまでコミット前に弾けるのが便利かと思います。

今回の変更を含むv0.5.0はHomebrewのFormulaも更新済みです。

記事は以上。
