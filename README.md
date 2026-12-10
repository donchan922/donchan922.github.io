# donchan922.github.io

Daiki Tsukuda のアプリのサイト（https://donchan922.com）。Hugo で作っていて、テーマは使わずに `layouts/` に自作のテンプレートを置いています。

## Requirement

- Hugo >= 0.112.4

## 構成

| パス | 内容 |
|---|---|
| `data/apps.yaml` | アプリの一覧（名前、説明、アイコン、ストアのリンク、お問い合わせフォーム） |
| `content/<アプリ>/privacypolicy.md`, `terms.md` | プライバシーポリシーと利用規約。URL は `/<アプリ>/privacypolicy/` など |
| `layouts/` | テンプレート（トップ、アプリページ、規約ページ、404） |
| `assets/css/main.css` | スタイル |
| `static/` | そのまま公開するファイル（アイコン、ストアのバッジ、`app-ads.txt`、`CNAME`） |
| `docs/` | ビルド結果。GitHub Pages はここを公開する |

## アプリを追加する

1. `static/images/<アプリID>.png` にアイコンを置く。
2. `data/apps.yaml` に同じIDでアプリを追加し、紹介文とストア・お問い合わせ先のURLを登録する。
3. プライバシーポリシーと、必要に応じて利用規約を作成する。以下の `myapp` は実際のアプリIDに置き換える。

```bash
hugo new myapp/privacypolicy.md
hugo new myapp/terms.md
```

本文とタイトルを編集し、公開する文書は `draft: false` にする。アプリページの生成には、同じIDのディレクトリに公開対象の文書が少なくとも1つ必要。

## ローカルで確認する

```bash
hugo server
```

http://localhost:1313/ で確認できます。

## Deploy

```bash
hugo --cleanDestinationDir
git add .
git commit -m "サイトを更新" -m "Co-Authored-By: Codex <noreply@openai.com>"
git push origin HEAD
```
