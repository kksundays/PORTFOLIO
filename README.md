# ポートフォリオ

HTMLとCSSだけで作った、シンプルなポートフォリオの土台です。

## ファイル構成

- `index.html`：ページの構造
- `styles.css`：デザインとレスポンシブ対応

## ローカルで確認する

ブラウザで `index.html` を開くか、VS Codeのターミナルで次を実行します。

```bash
python3 -m http.server 8000
```

表示後は `http://localhost:8000` を開いてください。

## GitHub Pagesで公開する

1. このリポジトリをGitHubへpushする
2. リポジトリの **Settings** → **Pages** を開く
3. **Source** で `Deploy from a branch` を選択する
4. ブランチは `main`、フォルダは `/ (root)` を選ぶ

公開後、GitHub PagesのURLでポートフォリオを表示できます。