# マンデルブロ/ジュリア集合エクスプローラ

z<sub>n+1</sub>=z<sub>n</sub><sup>2</sup>+c の escape time 法で 600×600 Canvas にリアルタイム描画する単一 HTML アプリ。

- UI: モード切替 (マンデルブロ/ジュリア) ・反復回数 10-1000 スライダ・色相 4 モード (虹/熱/モノクロ/海)・ジュリア c (実部/虚部) スライダ + ショートカット 4 種
- 操作: マウスドラッグでパン・ホイール/+-/Z/X でズーム・ArrowKeys でパン・PNG 書出・スムーズカラーリング
- a11y: 全コントロール aria-label 付与・Canvas tabindex でキーボード操作可
- 依存: Tailwind CDN のみ・vanilla JS・offline 動作可
