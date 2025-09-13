# 駆け出しエンジニア向けポートフォリオサイト構築ガイド

HTML5、CSS3、JavaScriptを使用してモダンなポートフォリオサイトを構築する学習プロジェクトです。駆け出しエンジニアがポートフォリオサイトを作成する際の参考例として設計されています。

## 🎯 このプロジェクトの目的

- **学習目的**: HTML/CSS/JavaScriptの実践的な学習
- **ポートフォリオ作成**: 就職活動や転職活動で使用できるポートフォリオサイト
- **技術習得**: モダンなウェブ開発技術の理解と実装
- **デザイン学習**: プロフェッショナルなUI/UXデザインの実装

## 🚀 実装されている機能（学習ポイント）

### 基礎的なHTML/CSS技術
- **レスポンシブデザイン**: メディアクエリを使用したモバイル対応
- **Flexbox/Grid**: レイアウトの基礎技術
- **CSS変数**: テーマ管理とメンテナンス性の向上
- **セマンティックHTML**: SEOとアクセシビリティを考慮した構造

### JavaScript基礎から応用
- **DOM操作**: 要素の取得と操作
- **イベントハンドリング**: クリック、スクロール、ホバーイベント
- **localStorage**: データの永続化
- **非同期処理**: アニメーションとタイマー処理

### 外部ライブラリの活用
- **[AOS](https://michalsnik.github.io/aos/)**: スクロールアニメーション（学習コスト：低）
- **[particles.js](https://vincentgarreau.com/particles.js/)**: パーティクル背景（視覚効果）
- **[Font Awesome](https://fontawesome.com/)**: アイコンライブラリ
- **[Google Fonts](https://fonts.google.com/)**: タイポグラフィ

## 📚 学習できる技術要素

### 1. HTML構造設計
```html
<!-- セマンティックなHTML構造の例 -->
<header class="header">
  <nav class="nav">
    <!-- ナビゲーション -->
  </nav>
</header>
<main class="main">
  <section class="hero">
    <!-- ヒーローセクション -->
  </section>
</main>
```

### 2. CSS設計パターン
```css
/* CSS変数を使用したテーマ管理 */
:root {
  --primary-color: #007bff;
  --background-color: #ffffff;
  --text-color: #333333;
}

/* レスポンシブデザイン */
@media (max-width: 768px) {
  .container {
    padding: 1rem;
  }
}
```

### 3. JavaScript実装例
```javascript
// ダークモード切り替え機能
function toggleTheme() {
  const body = document.body;
  const isDark = body.classList.contains('dark-theme');
  
  if (isDark) {
    body.classList.remove('dark-theme');
    localStorage.setItem('theme', 'light');
  } else {
    body.classList.add('dark-theme');
    localStorage.setItem('theme', 'dark');
  }
}
```

## 🛠️ 使用技術スタック

### フロントエンド基礎
- **HTML5**: セマンティックマークアップ
- **CSS3**: Flexbox、Grid、アニメーション
- **JavaScript (ES6+)**: モダンJavaScript構文

### 学習に適した外部ライブラリ
- **AOS**: アニメーションライブラリ（軽量・簡単）
- **particles.js**: 視覚効果ライブラリ
- **Font Awesome**: アイコンライブラリ

## 📁 プロジェクト構造と学習ポイント

```
learn-html-and-css/
├── index.html              # メインページ（HTML構造学習）
├── project-ec.html         # プロジェクト詳細ページ
├── project-task.html       # 複数ページ構成の学習
├── project-dashboard.html  # ナビゲーション実装
├── styles.css             # CSS設計とメンテナンス性
└── README.md              # プロジェクトドキュメント
```

### 各ファイルの学習ポイント
- **index.html**: セマンティックHTML、フォーム実装
- **styles.css**: CSS設計、レスポンシブデザイン、アニメーション
- **project-*.html**: 複数ページサイトの構築方法

## 🎨 デザイン学習要素

### 1. カラーパレット設計
- プライマリカラー、セカンダリカラーの選定
- ダークモード対応のカラー設計
- アクセシビリティを考慮したコントラスト比

### 2. タイポグラフィ
- フォントファミリーの選択
- フォントサイズの階層設計
- 行間、文字間隔の調整

### 3. レイアウト設計
- グリッドシステムの理解
- 余白（マージン・パディング）の設計
- コンテンツの優先順位付け

## 🌙 実装されている機能（コード例付き）

### ダークモード実装
```javascript
// テーマの永続化
function loadTheme() {
  const savedTheme = localStorage.getItem('theme');
  if (savedTheme === 'dark') {
    document.body.classList.add('dark-theme');
  }
}
```

### レスポンシブデザイン
```css
/* モバイルファーストアプローチ */
.container {
  width: 100%;
  padding: 1rem;
}

@media (min-width: 768px) {
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
  }
}
```

## 📱 レスポンシブデザインの学習

### ブレークポイント設計
- **モバイル**: 320px - 767px
- **タブレット**: 768px - 1199px  
- **デスクトップ**: 1200px以上

### 学習ポイント
- モバイルファーストアプローチ
- メディアクエリの使い方
- フレキシブルなレイアウト設計

## 📖 学習の進め方

### 1. 基礎学習
1. HTMLの基本構造を理解
2. CSSの基礎（セレクタ、プロパティ）
3. JavaScriptの基本（変数、関数、イベント）

### 2. 実践学習
1. このプロジェクトをクローン
2. コードを読みながら理解
3. 自分なりにカスタマイズ

### 3. 応用学習
1. 新しい機能を追加
2. デザインを変更
3. パフォーマンスを最適化

## 📚 学習リソース

### 推奨学習順序
1. **HTML基礎**: MDN Web Docs
2. **CSS基礎**: CSS-Tricks
3. **JavaScript基礎**: JavaScript.info
4. **レスポンシブデザイン**: A List Apart

### 参考書籍
- 「HTML&CSSとWebデザインが1冊できちんと身につく本」
- 「JavaScript本格入門」
- 「レスポンシブWebデザイン」

## 🎯 次のステップ

このプロジェクトを学習した後は：
1. **フレームワーク学習**: React、Vue.js
2. **バックエンド学習**: Node.js、Python
3. **データベース学習**: MySQL、MongoDB
4. **デプロイ学習**: Netlify、Vercel

## 🚀 はじめに

### 学習環境の準備
1. コードエディタ（VS Code推奨）をインストール
2. ブラウザの開発者ツールの使い方を学習
3. Gitの基本操作を学習

### プロジェクトの実行
```bash
# リポジトリをクローン
git clone https://github.com/crossraidmerry/learn-html-and-css.git

# プロジェクトディレクトリに移動
cd learn-html-and-css

# ブラウザでindex.htmlを開く
# または Live Server拡張機能を使用
```

## 💡 学習のコツ

1. **コードをコピー&ペーストしない**: 手打ちで入力して理解を深める
2. **エラーを恐れない**: エラーから学ぶことが多い
3. **小さく始める**: 一度にすべてを理解しようとしない
4. **実践する**: 学んだことを実際に使ってみる

## 📄 ライセンス

このプロジェクトは学習目的で作成されており、自由に使用・改変できます。

## 👨‍💻 作者

**Cross** - 駆け出しエンジニアの学習をサポート
- Email: crossraidmerry@gmail.com
- GitHub: [@crossraidmerry](https://github.com/crossraidmerry)

## 🤝 学習コミュニティ

- 質問や疑問があれば、GitHubのIssuesでお気軽にどうぞ
- 改善提案やプルリクエストも歓迎します
- 他の学習者との交流も大切にしましょう

## ⭐ 学習継続のコツ

- 毎日少しずつでもコードに触れる
- 学習記録を残す（ブログ、SNS等）
- 他の人のコードを読む習慣をつける
- 実際のプロジェクトに挑戦する

---

*駆け出しエンジニアの皆さんの学習を応援しています！一緒に頑張りましょう！🚀*
