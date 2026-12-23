---
title: JellyfinでKindleのメタデータを取得するプラグインを作ってみた
date: 2026-12-18
description: Jellyfinで電子書籍のメタデータや表紙を取得するプラグインを作りました。EPUBやCalibreのメタデータの読み込み、日本語の書籍名の正規化、ASINやISBNを利用した書籍情報の取得に対応しています。
tags:
  - jellyfin
  - kindle
  - epub
  - dotnet
  - csharp
  - github-actions
authors:
  - tkgstrator
---

Jellyfinで電子書籍を管理するにあたって、KindleのASINから表紙を取得したり、手元にあるEPUBから書籍情報を読み込んだりしたかったので[プラグイン](https://github.com/tkgstrator/Jellyfin-Kindle-Metadata)を作ってみました。

Kindleという名前をつけていますが、書籍情報の取得にはOpenBDや楽天ブックス、Google Booksなども利用する仕様になっています。

## メタデータの取得

JellyfinのProviderはローカルとリモートの二種類に分け、それぞれ書籍情報と表紙を取得できるようにしました。

| 取得元 | 書籍情報 | 表紙 |
| --- | --- | --- |
| ローカル | `KindleLocalBookProvider` | `KindleLocalBookImageProvider` |
| リモート | `KindleRemoteBookProvider` | `KindleRemoteBookImageProvider` |

### EPUB

EPUBはZIPファイルなので、C#であれば`ZipFile.OpenRead`で中身を読み込むことができます。

```cs
using var archive = ZipFile.OpenRead(epubPath);
var opfEntry = FindOpfEntry(archive);
if (opfEntry is null)
{
    return null;
}

using var stream = opfEntry.Open();
var doc = XDocument.Load(stream);
var opfDir = GetArchiveDirectory(opfEntry.FullName);
return ParseOpfDocument(doc, opfDir, epubPath);
```

書籍情報はOPFというXML形式のファイルに記載されているので、アーカイブ内から該当するファイルを探してパースするだけです。

で、Calibreで管理している場合には書籍と同じディレクトリに`metadata.opf`があるので、こちらも利用できるようにしました。

```cs
var sidecarPath = Path.Combine(dir, "metadata.opf");
if (File.Exists(sidecarPath))
{
    var sidecar = ReadFromOpfFile(sidecarPath);
    if (sidecar is not null)
    {
        return Merge(sidecar, epubMeta);
    }
}
```

両方からメタデータが取得できた場合にはマージします。

ちなみに`metadata.opf`を探す処理は拡張子が`.epub`かどうかの判定の外にあるので、EPUB以外の書籍でも同じディレクトリに`metadata.opf`があれば読み込めるようになっています。

### ASINとISBN

書籍を特定するのにタイトルと著者名で検索しても良いのですが、ASINやISBNがわかっているのであればそっちを利用したいわけです。

なのでファイル名やパス、OPFに含まれる文字列からこれらを抽出する`AsinExtractor`を実装しました。

KindleのASINについては、

```cs
[GeneratedRegex(@"(?<![A-Z0-9])(B0[A-Z0-9]{8})(?![A-Z0-9])", RegexOptions.CultureInvariant)]
private static partial Regex AsinRegex();
```

として、`B0`から始まる10文字の英数字を探しています。入力は事前に大文字に変換するのでファイル名が小文字でも問題ありません。

> AmazonのASIN全般を判定しているわけではなく、抽出対象は`B0`から始まるものに限定しています。

ISBNについてはISBN-13を優先して探し、見つからなければISBN-10を探します。こちらはハイフンやスペースを取り除いたあとにチェックディジットも検証するようにしました。

### 表紙

で、ASINがわかっていると何が嬉しいかというと、Amazonの画像配信用のURLを組み立てることができます。

```cs
var regionCode = storefront == KindleStorefront.Japan ? "09" : "01";
return string.Create(
    CultureInfo.InvariantCulture,
    $"https://images-na.ssl-images-amazon.com/images/P/{asin.ToUpperInvariant()}.{regionCode}.LZZZZZZZ.jpg");
```

日本の場合は`09`、アメリカの場合は`01`を指定します。どちらを利用するかはプラグインの設定画面から変更できるようにしました。

これなら表紙を取得するためにわざわざタイトルで検索する必要がありません。

ただ、URLが組み立てられることと実際に表紙が取得できることは別の話なので、どのくらいの書籍で利用できるのかは気になるところです。

### 書籍情報

リモートからの書籍情報の取得は`BookCatalog`にまとめています。

| サービス | 用途 |
| --- | --- |
| OpenBD | ISBNから日本の書籍情報を取得 |
| 楽天ブックス | ISBNやタイトル、著者名を利用した検索 |
| Google Books | 書籍情報の検索 |
| 国立国会図書館サーチ | OpenSearchを利用した書籍情報の検索 |
| Amazon Image CDN | ASINから表紙を取得 |

OpenBDは認証が不要なので、ISBNがわかっていて設定で有効になっていれば問い合わせます。楽天ブックスについてはApplication IDが設定されている場合のみ利用するようにしました。

で、OpenBDで書籍情報が取得できたらそこで終了かというとそうではなく、楽天ブックスの検索結果も候補に追加します。

ただ、ライブラリをスキャンする度に複数のサービスに問い合わせるのもあれなので、検索結果はメモリ上にキャッシュできるようにしています。

```cs
var cacheKey = string.Create(
    CultureInfo.InvariantCulture,
    $"search:{isbn ?? string.Empty}|{asin ?? string.Empty}|{title ?? string.Empty}|{author ?? string.Empty}");

if (config.EnableCache && TryGetCached(cacheKey, out var cached))
{
    return cached;
}
```

キャッシュのキーにはISBN、ASIN、タイトル、著者名の四つを利用しています。

つまりISBNが同じでもタイトルの表記が違えば別のキャッシュになるわけですね。実際のライブラリのスキャンでどのくらいキャッシュが効くのかは謎です。

また、リクエストの送信間隔を調整する処理と、HTTP 429が返ってきた場合にしばらく問い合わせを控える処理も入れています。

### 日本語の正規化

個人的にめんどくさいと思うのが書籍名の表記揺れです。

例えば巻数だけでも`第1巻`だったり`(1)`だったりしますし、タイトルの末尾にレーベル名が入っていることもあります。

このあたりを処理するために`BookTextNormalizer`を実装しました。

```cs
private static readonly char[] CoAuthorSeparators =
    [',', '、', '，', '+', '＋', '/', '／'];
```

共著者の区切り文字だけでもこんな感じです。全角と半角の両方を考慮しないといけないのがめんどくさいですね。

また、パスから書籍情報を拾う際に`books`や`calibre`といったディレクトリ名まで候補に入ると困るので、無視する文字列も定義しています。

とはいえ、末尾の括弧内の文字列がレーベル名なのかタイトルの一部なのかを機械的に判定するのは難しそうです。日本語の正規化については設定から無効にできるようにしておきました。

### ビルド

プラグインは`net9.0`と`net10.0`の両方をターゲットにしており、Jellyfinのバージョンごとに配布用のZIPファイルを分けています。

| Jellyfin | アーカイブ |
| --- | --- |
| 10.11.x | `kindle-metadata_{version}_jellyfin-10.11.zip` |
| 12.0.x | `kindle-metadata_{version}_jellyfin-12.0.zip` |

GitHub Actionsで`develop`ブランチにPushすると開発版、`v`から始まるタグをPushすると安定版をリリースするようにしました。

ここで若干めんどくさいのがJellyfinのバージョン番号が4桁必要な点です。

```bash
version="${GITHUB_REF_NAME#v}"
while [ "$(echo "$version" | tr -cd '.' | wc -c)" -lt 3 ]; do
  version="$version.0"
done
```

例えば`v1.2.3`というタグをPushするとプラグインのバージョンは`1.2.3.0`になります。開発版については最後の数字にGitHub Actionsの実行番号を利用しています。

ちなみにGitHub Pagesのジョブで利用する`scripts/manifest.py`に実行権限がついていなかったので、こちらも修正しました。

## まとめ

とりあえずJellyfinでEPUBやCalibreのメタデータを読み込んだり、ASINから表紙を取得したりするためのプラグインのひな形ができました。

カタログのパースやEPUBの読み込み、書籍名の正規化などについてはテストも追加しています。ただ、実際に何冊中何冊の書籍情報を正しく取得できるのかはまだわかりません。

特に漫画で別の巻の表紙が表示されると困るので、巻数の判定がどのくらい正確なのかは検証してみたいところです。

記事は以上。
