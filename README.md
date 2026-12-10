# donchan922.github.io

[Daiki Tsukuda のアプリ紹介サイト](https://donchan922.com/)。

## 構成

| パス | 内容 |
|---|---|
| `data/apps.yaml` | アプリ情報とトップページの表示順 |
| `content/<アプリID>/` | `privacypolicy.md` と `terms.md` |
| `layouts/` | HTMLテンプレート |
| `assets/css/main.css` | スタイル |
| `static/` | アイコン、ストアバッジ、`app-ads.txt`、`CNAME` |
| `docs/` | ビルド結果。GitHub Pages は `main` の `/docs` を公開する |

## アプリを追加する

1. `data/apps.yaml` に名前、紹介文、アイコン、ストア、お問い合わせ先を登録する。
2. `static/images/<アプリID>.png` にアイコンを置く。
3. 同じIDの `content/` 配下にプライバシーポリシーと、必要に応じて利用規約を作成する。

アプリページの生成には、同じIDのディレクトリに公開対象の文書が少なくとも1つ必要になる。`hugo new` で作成した文書は公開時に `draft: false` にする。

## 確認と公開

- プレビューは `hugo server --renderToMemory` を起動し、[localhost:1313](http://localhost:1313/) で確認する。
- 公開用ファイルは `hugo --cleanDestinationDir` で再生成する。変更はソースに加え、生成された `docs/` と一緒にコミットする。

- 公開時は `main` にプッシュする。
