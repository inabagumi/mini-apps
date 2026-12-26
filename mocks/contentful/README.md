# Contentful のモックサーバー

開発・テスト用の [Contentful](https://www.contentful.com/) の [Content Delivery API](https://www.contentful.com/developers/docs/references/content-delivery-api/) のモックです。Contentful のローカルエミュレーターの [Foliolet](https://github.com/ykzts/foliolet) で動作し、リポジトリのルートの [`compose.yaml`](../../compose.yaml) で起動します。起動方法は[ルートの README](../../README.md#モックサーバー) を参照してください。

モックサーバーは `http://localhost:4000` で起動します。

## アプリの設定

SDK の `host` と `insecure` で接続先を切り替えます。各アプリでは次の環境変数で設定します。

```dotenv
NEXT_PUBLIC_CONTENTFUL_ACCESS_TOKEN=mock
NEXT_PUBLIC_CONTENTFUL_SPACE_ID=mock
CONTENTFUL_HOST=localhost:4000
CONTENTFUL_INSECURE=true
```

アクセストークンには任意の値を使えます。スペース ID は [`seed.json`](seed.json) の `space` と同じ `mock` にしてください。`CONTENTFUL_HOST` を設定すると、`apps/inaba-jinja` では `next/image` がモックサーバーの画像を読み込めるようになります。

## リクエスト

`content_type`, `sys.id`, `select`, `order`, `limit`, `skip` などのクエリパラメーターは、フィクスチャのデータに対して評価されます。対応している機能は [Foliolet の README](https://github.com/ykzts/foliolet#delivery-api) を参照してください。

アセットのファイルは `/files/` 以下の URL で配信します。CORS と Range リクエストにも対応していますが、Images API のパラメーターは無視して元のファイルを返します。

## フィクスチャ

フィクスチャは Foliolet の[シード形式](https://github.com/ykzts/foliolet#native-seed-format)です。

| パス | 内容 |
| --- | --- |
| [`seed.json`](seed.json) | スペース、環境、ロケール、コンテンツタイプの定義 |
| [`entries`](entries) | エントリー。`fortune-*.json` は `apps/inaba-jinja`、`overlay-*.json` は `apps/neru-camera` で使います。 |
| [`assets`](assets) | アセットのメタデータ。`file` の `localFile` に `files` 以下のファイルを指定します。 |
| [`files`](files) | アセットのファイル |

画像のアセットを追加するときは、`details.image` に画像のサイズを指定してください。

シードは起動時に読み込むので、JSON ファイルを変更したら次のコマンドでモックサーバーを再起動してください。

```console
$ docker compose restart contentful
```
