---
title: asc-mcpでビルドのアップロードとmacOSアプリの公証に対応した
date: 2026-12-24
description: App Store Connectを操作するasc-mcpに、Provisioning Profileの作成やビルドのアップロード、TestFlightでの配布、Apple Notary API v2を利用したmacOSアプリの公証機能を追加しました。
tags:
  - rust
  - mcp
  - apple
  - ios
  - macos
  - testflight
authors:
  - tkgstrator
---

App Store ConnectをMCPから操作できるようにしている[qtmleap/asc-mcp](https://github.com/qtmleap/asc-mcp)ですが、元々のツール一覧にはBundle IDの登録やProvisioning Profileの作成といった機能がありませんでした。

せっかくMCPから操作できるのであれば、アプリの配布に必要な作業もまとめてできたほうが便利ですよね。

というわけで、ビルドしたバイナリのアップロードやTestFlightでの配布に加えて、macOSアプリの公証にも対応しました。

## 追加機能

### Provisioning

App Store Connect APIを利用してBundle IDの登録とProvisioning Profileの作成、情報の取得、削除ができるようになりました。

例えば`create_bundle_id`に渡す引数はこんな感じです。

```json
{
  "name": "Shiori",
  "identifier": "jp.qleap.shiori",
  "platform": "IOS"
}
```

`platform`には`IOS`、`MAC_OS`、`UNIVERSAL`が指定でき、省略した場合は`IOS`になります。

で、登録したBundle IDを利用して`create_profile`を呼び出すとProvisioning Profileが作成できます。

> `create_profile`の`bundle_id`に指定するのは`jp.qleap.shiori`ではなく、`create_bundle_id`や`list_bundle_ids`で取得できるリソースIDです。

Bundle IDのIDが必要というのは若干ややこしいですね。

作成時のレスポンスにはメタデータだけでなく、Base64でエンコードされた`profileContent`も含まれます。なので、作成した`.mobileprovision`を別途ダウンロードする必要はありません。

### ビルドのアップロード

MCPツールの`upload_build`に加えて、HTTPのリクエストボディに直接バイナリを渡せるエンドポイントを追加しました。

アップロード先の指定方法は二通りあります。

|アップロード先|必要なパラメータ|
|:--|:--|
|既存のアップロード先を利用|`build_upload_id`|
|新規作成|`app_id`、`version`、`build_number`|

これをRust側では以下のように定義しています。

```rust
pub enum BuildUploadTarget {
    Existing(String),
    Create {
        app_id: String,
        version: String,
        build_number: String,
        platform: String,
    },
}
```

リクエストを受け取る段階ではどのパラメータも`Option<String>`なのですが、バリデーションを通したあとは上のどちらかに確定します。

こうしておけばアップロード処理の途中で`version`が指定されているかどうかを再度チェックしなくて済むわけです。

ちなみにHTTP経由でアップロードする場合のデフォルト値は以下の通り。

|パラメータ|デフォルト値|
|:--|:--|
|`file_name`|`app.ipa`|
|`platform`|`IOS`|
|`asset_type`|`ASSET`|
|`uti`|`com.apple.ipa`|

`uti`には`com.apple.pkg`なども指定できますが、ファイル名から自動で判定しているわけではないので注意しましょう。

また、通常のMCPリクエストはボディサイズの上限を64MiBとしていますが、バイナリのアップロードには別途`MAX_UPLOAD_SIZE`を設定しています。

### Apple Notary API v2

今回の変更で一番実装量が多かったのがmacOSアプリの公証周りです。

追加したMCPツールは以下の五つ。

|ツール|処理|
|:--|:--|
|`submit_notarization`|公証の申請|
|`list_notarizations`|申請履歴の取得|
|`get_notarization_status`|申請状況の取得|
|`get_notarization_log`|ログの取得|
|`staple_notarization`|公証チケットの添付|

Apple Notary APIにファイルをPOSTすれば終わりかというと、そういうわけではありません。

まずは`POST /notary/v2/submissions`で申請を作成し、レスポンスで受け取った一時的な認証情報を利用してAmazon S3にファイルをアップロードします。

なので、AppleのAPIを叩くためにS3へのアップロードや署名処理、マルチパートアップロードの実装が必要になります。正直めんどくさいです。

ちなみに申請時のレスポンスには一時的な認証情報が含まれるので、レスポンスボディを以下のように定義しています。

```rust
pub struct NotaryHttpResponse {
    pub status: u16,
    pub body: Zeroizing<Vec<u8>>,
}
```

`Zeroizing`でラップしておくと、値が破棄されるタイミングでバッファの内容をゼロクリアしてくれます。

### タイムアウト

公証の申請をして結果が返ってくるまで待ちたい場合は、`submit_notarization`に以下のような引数を渡します。

```json
{
  "file_path": "/path/to/App.zip",
  "wait": true,
  "timeout_seconds": 1800,
  "poll_interval_seconds": 10
}
```

デフォルトのポーリング間隔は10秒、結果を待つ時間は最大30分です。

ここでちょっとめんどくさいのが、結果を30分待つのであればMCP側のタイムアウトも30分にしておけば良いかというと、そうではないということです。

公証の結果を待ち始める前にファイルのハッシュを計算したり、S3にアップロードしたりする時間が必要ですし、申請が通らなかった場合にはログも取得したいわけです。

なので、処理ごとに以下の時間を見込んでいます。

|処理|制限時間|
|:--|--:|
|ハッシュ計算と申請の作成|120秒|
|S3へのアップロード|600秒|
|公証結果のポーリング|1800秒(デフォルト)|
|失敗時のログ取得|20秒|
|MCP側の余裕分|60秒|

全部足すと2600秒、つまり43分20秒になります。

> あくまでも`wait: true`でデフォルト値を利用した場合のMCP側のタイムアウトで、実際に公証にかかった時間ではありません。

Apple側では既に申請が作成されているのに、MCP側が先にタイムアウトして`submission_id`がわからなくなると困ります。

なので、内部の処理がタイムアウトしても結果を返せるように、外側の`Server::dispatch`には60秒の余裕を持たせています。

特に結果を待つ必要がなければ`wait`を省略して、あとから`get_notarization_status`で確認するのが良さそうです。

### その他

TestFlightでのベータ配布やAppleの利用状況、クラッシュレポートを取得するツールも追加しました。

また、Developer Portal周りでは指定したiOSのApp IDに対してIncreased Memory Limitを有効化できるようにしています。

こちらは対象のApp IDを固定しているので、任意のアプリのIncreased Memory Limitを変更できるわけではありません。

## まとめ

Bundle IDの登録からProvisioning Profileの作成、ビルドのアップロード、TestFlightでの配布までMCPから操作できるようになりました。

個人的にはmacOSアプリの公証で、申請だけしておいてあとから結果やログを取得できるのが便利そうだと思っています。公証が終わるまでずっとMCPの応答を待つのもめんどくさいですし。

記事は以上。
