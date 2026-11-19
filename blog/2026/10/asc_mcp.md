---
title: App Store ConnectのMCPサーバーをRustで作りました
date: 2026-10-14
description: 審査状況の確認からApp Reviewへの返信まで、MCPクライアントから済ませられるサーバーをRustで作りました
tags: [Rust, MCP, App Store Connect]
authors: ['tkgstrator']
---

## asc-mcp

https://github.com/qtmleap/asc-mcp

App Store ConnectをMCP経由で操作するサーバーです。[9月の記事](https://blog.tkgstrator.work/blog/2026/09/suumo)で書いたLocal MCPとSUUMOに続く、MCPサーバーになります。

ゼロから書いたわけではなく、上流の[antisynthesis/asc-mcp](https://github.com/antisynthesis/asc-mcp)(Go製)の履歴を引き継いで、全体をRustに書き直したうえで、App Reviewとの会話(審査状況の確認、リジェクト理由の読み取り、返信)を追加しました。ライセンスは上流と同じMITです。

元々のコードがなんでレビュワーとのやり取りを実装しなかったのかが不思議でなりません。ここをLLMにやってもらうのが一番楽なので。

### 何ができるか

認証の仕組みが二系統あって、お互いに代わりにはなりません。ここが一番ややこしいところだと思います。

| | 公式APIのツール | Reviewerのツール |
| --- | --- | --- |
| 認証 | チームキー(`.p8`、Key ID、Issuer ID) | App Store ConnectのWebセッション(Apple ID) |
| ツール数 | 356 | 14 |
| できること | メタデータ、ビルド、審査提出、TestFlight、課金、Game Center、レポートなど | 審査状況、リジェクト理由、Appleからのメッセージの確認、返信 |

審査状況などは公式APIをそのまま叩くだけでは使えません。よって、Apple Store Connectで発行するTeam Keyを使ってもレビュワーとやり取りは出来ません。

そこをfastlaneのコードを参考に、セッションのリフレッシュや永続化を実現しながらMCPとしてLLMから呼べるようにしたのが本レポジトリの最大の骨子と言えるかもしれません。

### App Reviewとの会話

App Store Connectの管理画面が内部で使っている非公開のAPI(Iris)を叩いていて、Apple IDでログインしたWebセッションのCookieで認証します。

非公開APIなので、Appleの都合で予告なく変わる可能性があります。使えなくなったらPR出して下さい、直します。

### 審査状況の確認

審査状況を読むツールは5つあって、すべて読み取り専用です。ログインもPOSTも、監視用の状態ファイルの書き込みもしません。

- `list_review_apps`
- `get_app_review_status`
- `get_all_app_review_statuses`
- `get_app_rejection_details`
- `get_review_connection_status`

### レビュワーに返信する

一番慎重に作ったのがここです。返信は次の順番で進みます。

1. 返信先のアプリ、提出、スレッドの関係が正しいか確認する
2. 返信できる状態か確認する(`canDeveloperAddNote`)
3. 自分が見たAppleのメッセージが、まだ最新か確認する(新しい返信が来ていたら送らない)
4. 同じ本文の送信済みメッセージや、既存の下書きがないか確認する
5. 下書きを作って読み戻し、送信の直前にもう一度読む
6. 送信する。POSTは再送しない
7. GETで読み戻して、配信されたことを確認する

送信の前に、スレッドごとに本文のハッシュだけを残した記録をファイルに書いておきます。途中で止まったり、結果が分からなかったりした記録が残っているスレッドは、人間が確認するまで以降の送信をすべてブロックします。この記録が自動で消えることはありません。

### ログイン

Apple IDのログインも、ブラウザやfastlaneを使わずにRustで実装しています。

fastlaneはRubyで実装されているので、自分の思想設計に合いませんでした。Goは別に嫌いではないのですが、折角なので脱Rubyを記念してRust化しました。

パスワードと確認コードは、対話的なターミナルでしか入力できません。コマンドライン引数や環境変数、MCPのツール引数では受け取りません。

対応しているのは、SRP認証、信頼済みデバイスやSMSなどによる二段階認証、古い形式の4桁の二段階確認です。

## 使い方

macOSでDockerを使って動かします。公開済みのGHCRイメージを使うので、git cloneもRustのインストールも不要です。初期設定とログインもDocker Composeで済ませます。

### compose.yaml

作業用のフォルダに、次の `compose.yaml` を保存します。Compose 2.30以上が必要です。これは記事用の構成で、レポジトリにあるソースビルド用のComposeとは別です。

```yaml
name: asc-mcp

services:
  setup:
    image: alpine:3.22
    profiles: [tools]
    volumes:
      - .:/workspace
      - credentials:/credentials
      - state:/state
      - login-trust:/login-trust
    command:
      - sh
      - -ec
      - |
        umask 077
        if [ ! -f /workspace/.env ]; then
          token=$$(od -An -N32 -tx1 /dev/urandom | tr -d ' \n')
          printf 'ASC_MCP_AUTH_TOKENS=%s\n' "$$token" > /workspace/.env
        fi
        if [ -f /workspace/AuthKey.p8 ]; then
          cp /workspace/AuthKey.p8 /credentials/AuthKey.p8
          chmod 600 /credentials/AuthKey.p8
          chown 65532:65532 /credentials/AuthKey.p8
        fi
        chown 65532:65532 /credentials /state /login-trust
        chmod 700 /credentials /state /login-trust
        grep '^ASC_MCP_AUTH_TOKENS=' /workspace/.env

  login: &reviewer-login
    image: ghcr.io/qtmleap/asc-mcp:latest
    profiles: [tools]
    user: '65532:65532'
    command: ['reviewer-login', '--fresh']
    environment:
      HOME: /state
      ASC_REVIEW_COOKIE_PATH: /credentials/session.cookie
      ASC_REVIEW_TRUST_ROOT: /login-trust
      ASC_REVIEW_STATE_ROOT: /state/Library/Application Support/ASC MCP
    volumes:
      - credentials:/credentials
      - state:/state
      - login-trust:/login-trust
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ['no-new-privileges:true']

  refresh:
    <<: *reviewer-login
    command: ['reviewer-login']

  token:
    image: alpine:3.22
    profiles: [tools]
    volumes:
      - .:/workspace:ro
    command: ['sed', '-n', 's/^ASC_MCP_AUTH_TOKENS=//p', '/workspace/.env']

  asc-mcp:
    image: ghcr.io/qtmleap/asc-mcp:latest
    user: '65532:65532'
    command: ['serve-http', '--addr', '0.0.0.0:8080']
    env_file:
      - path: .env
        required: false
        format: raw
    environment:
      HOME: /state
      ASC_REVIEW_COOKIE_PATH: /credentials/session.cookie
      ASC_REVIEW_STATE_ROOT: /state/Library/Application Support/ASC MCP
    ports:
      - '127.0.0.1:8878:8080'
    volumes:
      - credentials:/credentials:ro
      - state:/state
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ['no-new-privileges:true']
    init: true
    restart: unless-stopped

volumes:
  credentials:
  state:
  login-trust:
```

`setup` と `login` は必要なときだけ実行するサービスです。認証情報とセッションはDockerのvolumeに保存し、サーバーには認証情報を読み取り専用で渡します。

### 初期設定

`compose.yaml` を置いたフォルダで実行します。

```bash
docker compose run --rm setup
```

MCP用のBearerトークンが `.env` に自動生成され、設定の最後に `ASC_MCP_AUTH_TOKENS=...` とコンソールに表示されます。この値をMCPクライアントに設定して下さい。再実行しても既存のトークンは変更せず、同じ値を表示します。AppleのAPIキーとは別物で、自分で値を考えて設定する必要はありません。

### APIキーを取得する

公式APIのツールも使うなら、App Store ConnectでTeam Keyを取得します。レビュワーとのやり取りだけなら不要です。

1. Account Holderが `Users and Access` > `Integrations` > `App Store Connect API` で `Request Access` を選ぶ(承認待ちになることがある)
2. Account HolderかAdminが `Team Keys` で `Generate API Key`(または `+`)を選び、名前と `Access` のロールを設定する
3. `Download API Key` で `.p8` をダウンロードする。**ダウンロードできるのは一度だけ**
4. **Key ID** と **Issuer ID** を控える。Issuer IDはDeveloper Team IDとは別物

メタデータの編集、ビルドの選択、審査提出までならApp Managerで足ります。Developerはビルドをアップロードできますが、審査提出はできません。Team Keyはアプリ単位では権限を絞れず、Individual Keyには対応していません。

ダウンロードしたファイルを `AuthKey.p8` という名前で `compose.yaml` と同じフォルダに置き、生成済みの `.env` に次の三つを追記します。

```dotenv
ASC_ISSUER_ID=your-issuer-id
ASC_KEY_ID=your-key-id
ASC_PRIVATE_KEY_PATH=/credentials/AuthKey.p8
```

もう一度初期設定を実行すると、APIキーが認証用のvolumeにコピーされます。

```bash
docker compose run --rm setup
```

### ログインと起動

App Reviewとのやり取りを使うなら、先にログインします。返信には、ログインするApple AccountのAccount Holder、Admin、App Managerのいずれかの権限が必要です。

```bash
docker compose run --rm login
docker compose up -d
```

パスワードと確認コードはターミナルで入力します。セッションの確認・更新とトークンの表示もComposeから実行します。

```bash
# 保存済みセッションを確認し、期限切れなら対話的に再ログインする
docker compose run --rm refresh

# MCPクライアントに設定するBearerトークンを表示する
docker compose run --rm token
```

この構成ではMacのKeychainによる無人の自動更新は使いません。Appleが再認証を求めたらターミナルで入力します。サーバーの再起動だけでセッションが消えることはありません。

### MCPクライアントに登録する

接続先は `http://127.0.0.1:8878/mcp` です。クライアントの接続設定には、`.env` に生成されたトークンを使って `Authorization: Bearer <ASC_MCP_AUTH_TOKENSの値>` を指定します。

Codexの場合は、Codexを起動する環境に同じ値の `ASC_MCP_AUTH_TOKENS` を設定して登録します。

```bash
codex mcp add asc-mcp --url http://127.0.0.1:8878/mcp \
  --bearer-token-env-var ASC_MCP_AUTH_TOKENS
```

秘密鍵、Cookie、`.env` はGitやチャットに貼らないで下さい。volumeを削除するとセッションや返信の記録も消えるので、`docker compose down -v` は使わないで下さい。

## まとめ

iOSアプリの開発のめんどくささの一つがAppleのレビュワーとのやり取りということは間違いなくあったので、今回それを大幅に簡略化出来てよかったです。

これからガンガンアプリリリースしていかなくちゃ（使命感3

記事は以上。
