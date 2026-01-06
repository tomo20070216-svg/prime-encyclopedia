# 素数大百科 (Prime Encyclopedia)

HTML, CSS, JavaScriptのみで動作する、高機能な素数判定兼・図鑑Webアプリケーションです。

## 機能 | Features

*   **素数判定**: BigIntを使用し、非常に大きな数値（$2^{53}$以上も可）の判定に対応。
*   **多言語対応**: 日本語と英語の切り替えが可能。
*   **特殊素数チェック**: メルセンヌ素数、双子素数、ソフィー・ジェルマン素数、四つ子素数など、20種類以上の特殊な素数の性質を判定。
*   **近傍素数**: 入力値の直前・直後の素数を表示し、クリックでその数値へジャンプ可能。
*   **美しいUI**: Glassmorphismを採用したモダンなダークモードデザイン。
*   **数式表示**: KaTeXによる美しい数式レンダリング。

## 使い方 | Usage

1.  `index.html` をブラウザで開きます。
2.  数値を入力して「診断 (Analyze)」ボタンを押すか、Enterキーを押します。
3.  結果が表示されます。

## 技術スタック | Tech Stack

*   HTML5
*   CSS3 (Modern CSS variables, flexbox/grid)
*   JavaScript (ES6+, BigInt)
*   [KaTeX](https://katex.org/) (Math rendering)

## License

MIT
