---
title: Rialtoのモデルテストを画像生成に対応させてCodexのキャッシュ周りを修正した
date: 2026-12-23
description: Rialto v3.3.16からv3.3.25までの変更点です。画像生成・埋め込み・音声合成モデルの疎通確認、CodexのスレッドIDの生成方法、Anthropicのキャッシュ制限への対応などをまとめました。
tags:
  - rialto
  - typescript
  - openai
  - anthropic
  - codex
  - opencode
authors:
  - tkgstrator
---

Rialtoには登録したモデルが利用できるかどうかをテストする機能があるのですが、画像生成モデルはテストの対象外にしていました。

というのも、画像生成モデルにチャットのリクエストを投げても意味がないですし、かといって疎通確認のためだけに画像生成の利用枠を消費するのもどうなんだという話です。

で、ストリーミングに対応しているモデルであれば画像が生成されるまで待つ必要はないので、モデルごとにリクエストを出し分けるようにしました。

他にもCodexやClaudeのキャッシュ周りをいくつか修正したので、v3.3.16からv3.3.25までの変更点をまとめておきます。

## モデルテスト

### エンドポイント

従来はOpenAI互換のAPIに対して利用するエンドポイントが`/chat/completions`と`/responses`の二種類だったのですが、以下の三種類を追加しました。

| 用途 | モデル名の例 | エンドポイント |
| --- | --- | --- |
| 画像生成 | `gpt-image-`、`dall-e-`系 | `/images/generations` |
| 埋め込み | `text-embedding-`系 | `/embeddings` |
| 音声合成 | `tts-`、`gpt-4o-mini-tts`系 | `/audio/speech` |

モデルの判定は既存の画像生成専用モデルの判定処理に加えて、モデル名を正規表現でチェックしています。

```typescript
const isOpenAIEmbeddingModel = (model: string): boolean =>
  /^text-embedding-/i.test(model)

const isOpenAISpeechModel = (model: string): boolean =>
  /^(?:tts-|gpt-4o-mini-tts)/i.test(model)
```

なので、OpenAI互換のAPIであっても独自のモデル名を利用している場合は、この判定に引っかからないことがあります。

ちなみにGeminiの場合は埋め込みモデルには`:embedContent`、Imagenには`:predict`を利用します。同じ画像生成でもリクエストの形式が違うので若干めんどくさいです。

### 画像生成

そもそも疎通確認で知りたいのは認証が通って指定したモデルが利用できるかどうかであって、生成された画像が欲しいわけではありません。

GPT Image系のモデルはストリーミングに対応しているので、`stream: true`を指定してHTTP 200が返ってきた時点でストリームをキャンセルします。

が、従来のDALL-Eは`stream`にも`quality: "low"`にも対応していません。OpenAI互換のプロキシでも`stream`を受け付けないものがあるので、その場合は一度だけストリーミングなしでリクエストを送り直すようにしました。

Codexのサブスクリプション経由でテストする場合は、実際に画像を生成するときと同じクライアントヘッダーを付けて`/images/generations`に以下の内容を送ります。

```typescript
body: JSON.stringify({
  model,
  prompt: 'a red dot',
  size: '1024x1024',
  quality: 'low',
  n: 1
})
```

赤い点を一つ描くだけです。

こちらもレスポンスが正常であればボディを読み込まずにキャンセルします。また、通常の疎通確認のタイムアウトは20秒ですが、画像生成に関しては60秒に延ばしました。

> 一括テストでも画像生成専用モデルをスキップしなくなりました。レスポンスの読み込みをキャンセルしても、上流で画像生成の利用枠を消費しないことまでは保証できません。

### Codex

OpenCodeなどからChat Completions経由でCodexを利用する場合、リクエストにスレッドIDやセッションIDが含まれていないことがあります。

従来はクライアントからIDが送られてこなければ新しいUUIDを生成していました。すると同じ会話を続けているだけなのに、Codex側に送られるスレッドIDが毎回変わってしまうわけです。

Codex側で既にキャッシュがあるところにリクエストを振り分けてもらいたいので、できれば会話中は同じIDを利用したいです。

まず、セッションIDとして利用できるヘッダーを増やしました。上から順番にチェックして、空でない最初の値を利用します。

```typescript
const headerId = [
  h['thread-id'],
  h.thread_id,
  h['session-id'],
  h.session_id,
  h['x-session-id'],
  h['x-claude-code-session-id']
].find((value) => typeof value === 'string' && value.length > 0)
```

ちなみにCodex CLI 0.158では`thread-id`なのですが、それ以前のバージョンやCodexのMCPサーバーでは`thread_id`です。ここは統一してほしいところ......

ヘッダーになければリクエストボディの`metadata.user_id`からセッションIDを取り出し、それもなければ`prompt_cache_key`をチェックします。

### スレッドID

では、どこにもIDが指定されていなかった場合はどうするかというと、会話の最初の部分からUUIDを生成します。

```typescript
const seed = JSON.stringify([
  model,
  instructions,
  opening,
  firstUser === undefined ? null : firstUser,
  tools
])
return stableUuid('thread', seed)
```

`opening`は会話の先頭から連続する`developer`メッセージ、`firstUser`は最初の`user`メッセージです。

ここでちょっとハマりやすいのが、`developer`メッセージは必ずしも会話の先頭にしかないわけではないという点です。

例えば、以下のような会話があったとします。

| 順番 | role | 内容 |
| --- | --- | --- |
| 1 | developer | 最初の指示 |
| 2 | user | 質問 |
| 3 | assistant | 回答 |
| 4 | developer | 追加の指示 |
| 5 | user | 次の質問 |

従来のプロンプトキャッシュキーの生成処理では`filter`で`developer`メッセージを全て取得していたので、4番目のメッセージが追加された時点でキーが変わってしまいます。

なので、最初に`developer`以外のメッセージが出てきたところで切るようにしました。

```typescript
function openingDevelopers(input: unknown[]): unknown[] {
  const firstNonDev = input.findIndex(
    (item) => !(isObject(item) && item.role === 'developer')
  )
  return firstNonDev === -1 ? input : input.slice(0, firstNonDev)
}
```

これで先ほどの例だと1番目のメッセージだけが`opening`に含まれます。スレッドIDとプロンプトキャッシュキーのどちらもこの処理を利用します。

ただし、同じモデル、同じ指示、同じツール構成で最初の質問まで全く同じであれば、別の会話でも同じスレッドIDになります。クライアントからIDが送られてこない以上、この方法では区別できません。

なお、先頭の`developer`メッセージも`user`メッセージもない場合は従来通りランダムなUUIDを生成します。

### Anthropic

Anthropicにはキャッシュのブレークポイントを最大4箇所までしか指定できないという制限があります。

RialtoではClaude Agent SDK用にシステムメッセージを書き換える際、SDKの識別用メッセージに`cache_control`を付けていたのですが、クライアント側で既に4箇所指定していたらどうなるでしょうか？

当然、合計で5箇所になります。

わざわざクライアントが指定したブレークポイントを消してまで追加したいものでもないので、上流に送信するリクエストに空きがある場合だけ追加するようにしました。

```typescript
const breakpoints = countAnthropicCacheBreakpoints(body, remainingSystem)
const identity = { type: 'text', text: AGENT_SDK_IDENTITY }
const identityBlock =
  breakpoints < ANTHROPIC_MAX_CACHE_BREAKPOINTS
    ? { ...identity, cache_control: { type: 'ephemeral' } }
    : identity
```

`system`だけを数えれば良いのかと思いきや、リクエストボディ直下、`tools`、各メッセージの`content`にも`cache_control`を指定できるので全部数えます。

また、書き換え時に取り除くシステムメッセージを数えても意味がないので、削除後の`remainingSystem`を渡しています。

ちなみにこの修正はRialtoが余計なブレークポイントを追加しないようにするものです。クライアントが最初から5箇所以上指定していた場合に4箇所に減らす処理ではありません。

### Betaヘッダー

AnthropicのAPIキーを利用してリクエストを中継する場合、クライアントの認証情報などをそのまま転送しないようにヘッダーを作り直しています。

ただ、リクエストボディにベータ機能用のフィールドが残っているのに`anthropic-beta`だけが消えるのは困ります。

なので、APIキーを利用する場合でも`anthropic-beta`はクライアントから受け取った値を引き継ぐようにしました。

### その他

他にも以下の変更を加えています。

| バージョン | 変更内容 |
| --- | --- |
| v3.3.20 | OpenCodeのプロバイダーと利用金額だけで制限するプランを追加 |
| v3.3.21 | `_only`モードで利用できなくなる接続方式が一つしかないモデルに対して、モデル単位の上書き設定を許可 |
| v3.3.22 | APIキーの利用状況のデフォルト表示期間を7日から30日に変更 |
| v3.3.23 | サブスクリプションの利用枠が予定より早く回復した場合にルーティングの優先順位を復元 |
| v3.3.24 | Claudeで会話の途中にシステムメッセージが追加された場合にキャッシュ対象の先頭部分を維持 |
| v3.3.25 | Claudeが対応していない位置にあるシステム指示を先頭に移動し、ツールの変更は上流で検証できるように維持 |

APIキーの利用状況に関しては、表示期間が7日だとたまにしか利用しないキーが一覧に出てこなくなるので30日に変更しました。

## まとめ

画像生成モデルも他のモデルとまとめて疎通確認できるようになりました。ただ、利用枠を消費する可能性はあるので、一括テストを実行する際は注意してください。

Codexに関してはクライアントがセッションIDを送ってこない場合でも、会話の途中でスレッドIDが変わりにくくなりました。実際にどのくらいキャッシュが効くようになったのかは謎です。

記事は以上。
