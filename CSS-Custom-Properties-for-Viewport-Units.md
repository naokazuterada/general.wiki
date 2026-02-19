# CSS Custom Properties for Viewport Units

JSでビューポートサイズをCSS変数に設定し、CSSの `100vh` / `100vw` の代わりに使用する手法。

## 背景・課題

- モバイルブラウザでは、アドレスバーの表示/非表示により `100vh` の値が動的に変化し、レイアウトがガタつく
- `100vw` はスクロールバーの幅を含むため、横方向のレイアウトずれが起きる
- CSS の `svh` / `dvh` / `lvh` だけでは「読み込み時のサイズで固定」という要件に対応できない

## CSS変数一覧

| 変数名 | 値 | 更新タイミング | 用途 |
|--------|-----|---------------|------|
| `--initial-vh` | `window.innerHeight` (px) | 読み込み時のみ | MVなど初期表示で固定したい要素の高さ |
| `--initial-vw` | `window.innerWidth` (px) | 読み込み時のみ | 読み込み時の幅で固定したい場合 |
| `--vh` | `window.innerHeight` (px) | 読み込み時 + resize | リアルタイムのビューポート高さ |
| `--vw` | `window.innerWidth` (px) | 読み込み時 + resize | スクロールバーを含まない正確な幅 |

## JavaScript 実装

```js
// 読み込み時に初期値を固定（リサイズで変わらない）
document.documentElement.style.setProperty('--initial-vh', `${window.innerHeight}px`);
document.documentElement.style.setProperty('--initial-vw', `${window.innerWidth}px`);

// リアルタイムに追従する値
const updateViewportVars = () => {
  document.documentElement.style.setProperty('--vh', `${window.innerHeight}px`);
  document.documentElement.style.setProperty('--vw', `${window.innerWidth}px`);
};
window.addEventListener('resize', updateViewportVars);
updateViewportVars();
```

### 配置場所

- `<body>` 閉じタグ直前の `<script>` 内、または JS エントリポイントのトップレベル（DOMContentLoaded の外）に記述する
- DOMContentLoaded を待つ必要はない（`document.documentElement` は即座に利用可能）

## CSS での使用例

```css
:root {
  /* JSが実行される前のフォールバック値 */
  --initial-vh: 100vh;
  --vh: 100vh;
}

/* メインビジュアル：読み込み時の高さで固定 */
.mv {
  height: var(--initial-vh, 100vh);
}

/* フルスクリーンモーダル：リサイズに追従 */
.modal {
  height: var(--vh, 100vh);
}

/* calc() との組み合わせ */
.main-content {
  min-height: calc(var(--vh, 100vh) - 80px);
}
```

## 使い分け

| ユースケース | 使う変数 | 理由 |
|-------------|---------|------|
| MV / ファーストビュー | `--initial-vh` | スクロール中にアドレスバーが消えても高さが変わらない |
| フルスクリーンオーバーレイ | `--vh` | 常に現在のビューポートにフィットさせたい |
| 横幅の精密な制御 | `--vw` | スクロールバー幅を除いた正確な値が得られる |

## 必要に応じて追加できる変数

| 変数名 | 値 | 用途 |
|--------|-----|------|
| `--body-client-w` | `document.body.clientWidth` (px) | `body` の実際の描画幅 |
| `--scrollbar-w` | `window.innerWidth - document.body.clientWidth` (px) | スクロールバーの幅 |

## 注意点

- `--initial-vh` / `--initial-vw` は **読み込み時に1回だけ** 設定する。resize イベントで更新してはいけない
- フォールバック値（`var(--initial-vh, 100vh)`）を必ず指定し、JS 未実行時にもレイアウトが崩れないようにする
- CSS 側の `:root` にもフォールバック用のデフォルト値を定義しておくとより安全
