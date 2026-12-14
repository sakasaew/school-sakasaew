# school-sakasaew
まなびやさかさま

## CSS のビルド

- Tailwind CSS v4 を CLI でビルドし、生成した `tailwind.css` をコミットして配信します（ブラウザ版 CDN は使いません）。
- スタイルの設定（`@theme`・カスタムクラス）は `tailwind.input.css` に書きます。
- `index.html` のクラスや `tailwind.input.css` を変えたら、次を実行して `tailwind.css` をコミットします。

```
npm install
npm run build:css
```

## デプロイ

- Cloudflare Pages（`main` への push で自動デプロイ）。ビルドコマンド `npm run build`、出力ディレクトリ `dist`。
- `scripts/build-dist.mjs` が公開するファイルだけを `dist/` にコピーします。`README.md`・`package.json`・`tailwind.input.css` などはサイトに載りません。配信したくないファイルを足したときは、このスクリプトの `EXCLUDE` に追加してください。
