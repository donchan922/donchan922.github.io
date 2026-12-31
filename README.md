# donchan922.github.io

## 構成

| パス | 内容 |
|---|---|
| `data/apps.yaml` | アプリ情報とトップページの表示順 |
| `content/<アプリID>/` | `privacypolicy.md` と `terms.md`。英語版は `privacypolicy.en.md` と `terms.en.md` |
| `i18n/` | 画面の文言（日本語・英語） |
| `layouts/` | HTMLテンプレート |
| `assets/css/main.css` | スタイル |
| `static/` | アイコン、ストアバッジ、`app-ads.txt`、`CNAME` |
| `docs/` | ビルド結果。GitHub Pages は `main` の `/docs` を公開する |

## アプリを追加する

1. `data/apps.yaml` に名前、紹介文、アイコン、ストア、お問い合わせ先を登録する。
2. `static/images/<アプリID>.png` にアイコンを置く。
3. 同じIDの `content/` 配下にプライバシーポリシーと、必要に応じて利用規約を作成する。

アプリページの生成には、同じIDのディレクトリに公開対象の文書が少なくとも1つ必要になる。`hugo new` で作成した文書は公開時に `draft: false` にする。

## 英語版

日本語は今までどおりの URL、英語は `/en/` 配下に出力する。英語版には、`data/apps.yaml` に `en` の項目があるアプリだけを表示する。

アプリを英語版に追加するときは、`en` に英語の名前・紹介文・ストアの URL を登録し、`content/<アプリID>/` に `privacypolicy.en.md` と `terms.en.md` を作成する。

規約やプライバシーポリシーは日本語版を正とする。日本語版を変更したら、英語版の本文と `lastmod` も合わせて更新する。

## 確認と公開

- プレビューは `hugo server --renderToMemory` を起動し、[localhost:1313](http://localhost:1313/) で確認する。
- 公開用ファイルは `hugo --cleanDestinationDir` で再生成する。変更はソースに加え、生成された `docs/` と一緒にコミットする。

- 公開時は `main` にプッシュする。
