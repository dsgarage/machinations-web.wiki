# Machinations Web シミュレーター

**Engineering Emergence** (Joris Dormans 著, 2012) に基づく、Machinations フレームワークのオープンソース Web 実装です。ブラウザ上でゲーム内経済のビジュアルシミュレーションを設計・実行できます。

> **[デモを試す](https://dsgarage.github.io/machinations-web/)**

---

## 目次

| ページ | 内容 |
|--------|------|
| [[Getting Started]] | ローカル実行方法、画面構成、最初のダイアグラム作成 |
| [[Node Types]] | 13種類のノードの詳細仕様 |
| [[Connection Types]] | Resource Connection / State Connection の詳細 |
| [[Rate Notation]] | レート記法 (数値, ダイス, インターバル, All-or-Nothing 等) |
| [[Activation and Flow]] | 起動モード (Automatic/Passive/Interactive/OnStart) とフローモード (Pull/Push) |
| [[Simulation]] | 実行・停止・Quick Run・Multiple Run (モンテカルロ)・チャート |
| [[Keyboard Shortcuts]] | 全キーボードショートカット一覧 |
| [[Samples]] | 内蔵12サンプルの詳細解説 |
| [[Architecture]] | ファイル構成・シミュレーションフェーズ・設計パターン |
| [[References]] | 参考文献・外部リンク |

---

## 主な機能

- **13種類のノード** -- Pool, Source, Drain, Converter, Gate, Trader, Register, End Condition, Chart, Delay, Queue, Text Label, Group
- **2種類の接続** -- Resource Connection (リソース転送) / State Connection (状態制御、4サブタイプ)
- **多彩なレート記法** -- 数値, ダイス (`D6`, `2d6+1`), インターバル (`/3`), All-or-Nothing (`&5`), パーセント (`25%`), `all`
- **シミュレーション** -- 実行・停止・ステップ・リセット / 速度調整 (1-20) / Quick Run / Multiple Run (モンテカルロ分析)
- **12種の内蔵サンプル** -- 基本パターン、デザインパターン (付録B)、実ゲーム分析
- **ダークモード** / **ミニマップ** / **チャートデータテーブル** / **自動保存**
- **外部依存なし** -- Vanilla JS (ES5) のみで動作、インストール不要

---

## クイックスタート

```bash
git clone https://github.com/dsgarage/machinations-web.git
cd machinations-web
python3 -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

または直接 **[GitHub Pages デモ](https://dsgarage.github.io/machinations-web/)** をお試しください。

詳細は [[Getting Started]] を参照してください。

---

## ライセンス

[MIT License](https://github.com/dsgarage/machinations-web/blob/main/LICENSE)
