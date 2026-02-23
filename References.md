# リファレンス (References)

Machinations Web シミュレーターに関連する参考文献と外部リンクをまとめます。

---

## 書籍

### Engineering Emergence -- Joris Dormans (2012)

> Joris Dormans, *"Engineering Emergence: Applied Theory for Game Design"*, 2012

このプロジェクトの理論的基盤となる書籍です。以下の内容を解説しています:

- **Machinations フレームワーク** -- ゲーム内経済をビジュアルに設計・分析するためのフレームワーク
- **ノードタイプ** -- Pool, Source, Drain, Converter, Gate 等の基本要素
- **接続タイプ** -- Resource Connection と State Connection
- **デザインパターン** (付録B) -- 静的エンジン、動的摩擦、負のフィードバック等の設計パターン
- **実ゲーム分析** -- リスク、モノポリー等の既存ゲームの経済メカニクス分析
- **創発 (Emergence)** -- 単純なルールの組み合わせから複雑な振る舞いが生まれる原理

本プロジェクトの [[Samples|サンプル]] は、同書の Chapter 4 (基本パターン) と Appendix B (デザインパターン) に対応しています。

---

## 関連論文

### Machinations: A Framework for Game Economies

Joris Dormans による Machinations フレームワークの学術論文。ゲーム経済の形式的なモデリング手法を提案しています。

---

## このプロジェクト

| 項目 | リンク |
|------|--------|
| **GitHub Pages (デモ)** | https://dsgarage.github.io/machinations-web/ |
| **GitHub リポジトリ** | https://github.com/dsgarage/machinations-web |
| **GitHub Wiki** | https://github.com/dsgarage/machinations-web/wiki |
| **Issues** | https://github.com/dsgarage/machinations-web/issues |

### 技術スタック

- **言語:** JavaScript (ES5, Vanilla JS)
- **レンダリング:** SVG (DOM API 直接操作)
- **依存ライブラリ:** なし
- **デプロイ:** GitHub Actions → GitHub Pages
- **名前空間:** `window.Machinations` (IIFE パターン)

---

## 外部リンク

### Machinations 公式

| リンク | 説明 |
|--------|------|
| [Machinations.io](https://machinations.io/) | Machinations 公式ツール (商用 SaaS) |

Machinations.io は Joris Dormans が共同設立した企業が提供する商用版ツールです。本プロジェクトは同フレームワークのコンセプトに基づくオープンソースの独立実装であり、公式ツールとの互換性はありません。

---

## Wiki ページ一覧

| ページ | 内容 |
|--------|------|
| [[Home]] | トップページ |
| [[Getting Started]] | はじめに (ローカル実行方法、画面構成、最初のダイアグラム) |
| [[Node Types]] | 13種類のノードタイプの詳細仕様 |
| [[Connection Types]] | Resource Connection / State Connection の詳細 |
| [[Rate Notation]] | レート記法 (数値, ダイス, インターバル, All-or-Nothing 等) |
| [[Activation and Flow]] | 起動モードとフローモード |
| [[Simulation]] | シミュレーション操作 (実行, Quick Run, モンテカルロ) |
| [[Keyboard Shortcuts]] | 全キーボードショートカット一覧 |
| [[Samples]] | 内蔵12サンプルの詳細解説 |
| [[Architecture]] | ファイル構成・シミュレーションフェーズ・設計パターン |
| [[References]] | 参考文献・外部リンク (このページ) |

---

## ライセンス

本プロジェクトは [MIT License](https://github.com/dsgarage/machinations-web/blob/main/LICENSE) で公開されています。
