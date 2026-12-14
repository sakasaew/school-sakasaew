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
