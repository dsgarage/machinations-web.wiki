# アーキテクチャ (Architecture)

Machinations Web シミュレーターの内部設計を説明します。

---

## ファイル構成と責務

```
machinations-web/
├── index.html          (320行) メイン HTML - 全UIレイアウト、SVGキャンバス、モーダル
├── css/
│   └── style.css                スタイルシート (ダークモード対応)
├── js/
│   ├── graph.js        (558行) データモデル: Node, Connection, Graph, History クラス
│   ├── engine.js      (1195行) シミュレーションエンジン: 14フェーズステップ処理
│   ├── renderer.js    (1091行) SVGレンダリング: ノード/接続描画、アニメーション、ミニマップ
│   ├── editor.js       (583行) ユーザー操作: マウス/キーボードハンドリング、選択、コピペ
│   ├── main.js         (704行) アプリケーション: 初期化、UI連携、モンテカルロ
│   ├── properties.js   (279行) プロパティパネル: ノード/接続プロパティ編集UI
│   ├── io.js           (690行) I/O: JSON保存/読込、12サンプルデータ定義
│   └── toolbar.js      (105行) ツールバー: ツール選択UI
└── .github/
    └── workflows/
        └── pages.yml            GitHub Actions: GitHub Pages 自動デプロイ
```

---

## モジュール詳細

### graph.js -- データモデル

ダイアグラムのデータ構造を定義します。

**定義されるクラス/定数:**

| エクスポート | 種別 | 説明 |
|------------|------|------|
| `NODE_TYPES` | オブジェクト | 13種のノードタイプ定義 (形状、色、デフォルトプロパティ) |
| `CONNECTION_TYPES` | オブジェクト | 2種の接続タイプ定義 (resourceConnection, stateConnection) |
| `STATE_CONNECTION_TYPES` | オブジェクト | 4種のState Connectionサブタイプ |
| `ACTIVATION_MODES` | オブジェクト | 4種の起動モード (automatic, passive, interactive, onStart) |
| `PULL_MODES` | オブジェクト | 4種のフローモード (pull, push, pushAll, any) |
| `Node` | クラス | ノードインスタンス。id, type, x, y, properties, resources |
| `Connection` | クラス | 接続インスタンス。id, type, sourceId, targetId, properties |
| `Graph` | クラス | グラフ全体。nodes, connections, stepCount の管理 |
| `History` | クラス | Undo/Redo 履歴管理 (最大50エントリ) |

**Nodeクラスの主要メソッド:**
```javascript
canAcceptResource(amount)  // 容量チェック
addResources(amount)       // リソース追加 (容量制限あり)
removeResources(amount)    // リソース削除 (保有量が上限)
toJSON() / fromJSON()     // シリアライズ/デシリアライズ
```

**Graphクラスの主要メソッド:**
```javascript
addNode(node) / removeNode(nodeId)
addConnection(conn) / removeConnection(connId)
getIncomingConnections(nodeId, type)  // 入力接続の取得
getOutgoingConnections(nodeId, type)  // 出力接続の取得
reset()      // 全ノードを初期状態に戻す
toJSON() / fromJSON()  // 全体のシリアライズ
```

---

### engine.js -- シミュレーションエンジン

シミュレーションのコアロジックを実装します。

**Engineクラスの主要メソッド:**

| メソッド | 説明 |
|---------|------|
| `start()` | タイマーベースの自動実行を開始 |
| `stop()` | 自動実行を停止 |
| `step()` | 1ステップを実行 (14フェーズ) |
| `setSpeed(speed)` | 実行速度を変更 (1-20) |
| `reset()` | グラフを初期状態にリセット |
| `quickRun(steps)` | アニメーションなしでN ステップ高速実行 |
| `multipleRun(runs, stepsPerRun)` | モンテカルロ分析 |
| `activateInteractiveNode(nodeId)` | インタラクティブノードを手動起動 |

---

### renderer.js -- SVGレンダリング

SVG要素の生成・更新・アニメーションを担当します。

**主要機能:**
- ノード描画 (13種の形状)
- 接続描画 (ベジェカーブ)
- リソースフローアニメーション (トークン移動 + バーストエフェクト)
- ミニマップ (Canvas 2D)
- ズーム/パン (座標変換)
- 選択状態の視覚化

**座標変換:**
```javascript
screenToWorld(screenX, screenY)  // 画面座標 → ワールド座標
zoomAt(delta, screenX, screenY)  // マウス位置基準のズーム
pan(dx, dy)                      // パン移動
```

---

### editor.js -- ユーザー操作

マウス・キーボードイベントを処理し、ノード配置・接続作成・選択・ドラッグ・コピペを実装します。

**状態管理:**
- `_dragging`: ノードドラッグ中
- `_connecting`: 接続作成中
- `_panning`: パン操作中
- `_spaceDown`: Space キー長押し
- `_clipboard`: コピーデータ

---

### main.js -- アプリケーション

全モジュールを統合し、UIイベントとモジュール間の連携を管理します。

**App クラスが管理するもの:**
- ヘッダーボタンのイベントバインド
- シミュレーション制御 (start/stop/step/reset)
- チャートデータパネルの表示・更新
- モンテカルロ分析の実行と結果表示
- ダークモード切替
- 自動保存 (5秒間隔で localStorage)
- フィードバック機能 (GitHub Issues API)

---

### properties.js -- プロパティパネル

選択中のノード/接続のプロパティを表示・編集するUIを生成します。

**ノードタイプごとの表示:**
- Pool: 初期値, 容量, 起動モード, プル/プッシュ
- Source: 生産量, 起動モード, リソース色
- Drain: 消費量, 起動モード
- Converter: 入力レート, 出力レート, 起動モード
- Gate: ゲートタイプ, 分配, 起動モード
- Register: 値, 計算式
- Chart: 最大データ点, 記録中の系列名
- 他

---

### io.js -- I/O

ファイル保存/読込と12サンプルの定義を担当します。

**機能:**
- `save()`: JSON ファイルとしてダウンロード
- `load()`: ファイル選択ダイアログからJSON読込
- `autoSave()` / `autoLoad()`: localStorage への自動保存/復元
- `loadSample(name)`: 12種の内蔵サンプルを読込

---

### toolbar.js -- ツールバー

ツール切替UIとカーソルモードの管理を行います。

**ツール判定メソッド:**
```javascript
isNodeTool()        // ノード配置ツール
isConnectionTool()  // 接続ツール
isSelectTool()      // 選択ツール
isDeleteTool()      // 削除ツール
```

---

## シミュレーションの14フェーズ

`engine.step()` で実行される1ステップの処理順序:

| Phase | メソッド | 処理内容 |
|:-----:|---------|---------|
| 0 | (reset rates) | 全 Resource Connection の `currentRate` をベースレート (`properties.rate`) にリセット |
| 1 | `_activateNodes()` | Automatic モードのノードを `activated = true` に設定 |
| 2 | `_evaluateStateConnections()` | Register の数式を評価、Label Modifier / Node Modifier / Activator を適用 |
| 3 | `_processResourceFlows()` | Resource Connection に基づく一般的なリソースフロー処理。Pull/Push/PushAll/Any の判定 |
| 4 | `_processConverters()` | Converter ノード: 入力レート分を消費し、出力レート分を生成 |
| 5 | `_processGates()` | Gate ノード: 入力リソースを収集し、gateType に応じて分配 |
| 6 | `_processSources()` | Source ノード: production に基づくリソース生成、出力接続へ配信 |
| 7 | `_processDrains()` | Drain ノード: consumption に基づくリソース消費、入力接続から吸収 |
| 8 | `_processDelays()` | Delay ノード: 入力リソースをキューに格納、遅延経過分を出力へ送出 |
| 9 | `_processQueues()` | Queue ノード: FIFO キューへの格納、先頭要素の出力 |
| 10 | `_processTraders()` | Trader ノード: 双方向交換の実行 |
| 11 | `_updateCharts()` | Chart ノード: 接続元ノードの値を記録 |
| 12 | `_evaluateEndConditions()` | End Condition ノード: 条件評価、true ならシミュレーション停止 |
| 13 | `_evaluateTriggers()` | Trigger サブタイプの State Connection: 条件を評価し、ターゲットを起動 |
| 14 | (step counter) | `graph.stepCount++`、OnStart ノードの `activated` を false に戻す |

---

## 名前空間パターン

全モジュールは IIFE (即時実行関数式) パターンで `window.Machinations` 名前空間にエクスポートされます:

```javascript
window.Machinations = window.Machinations || {};

(function(M) {
    'use strict';

    function ClassName(/* ... */) {
        // コンストラクタ
    }

    ClassName.prototype.methodName = function() {
        // メソッド
    };

    M.ClassName = ClassName;

})(window.Machinations);
```

**特徴:**
- **ES5 互換:** `var` 宣言、`function` ベースのクラス、`prototype` ベースの継承
- **グローバル汚染の回避:** 全てが `window.Machinations` 名前空間下
- **外部依存なし:** Vanilla JS のみ、ライブラリやフレームワーク不使用
- **SVGベース:** DOM API で直接 SVG 要素を生成・操作

---

## データフロー

```
ユーザー操作
    │
    ▼
Editor (editor.js)
    │  マウス/キーボードイベント
    ▼
Graph (graph.js)          ←──── IO (io.js)
    │  データモデル更新           JSON保存/読込/サンプル
    ├──────────────────┐
    ▼                  ▼
Renderer (renderer.js)  Engine (engine.js)
    │  SVG更新          │  シミュレーション実行
    ▼                  │
ブラウザ表示             ├──→ Graph 更新 → Renderer 更新
                      │
                      ▼
                   App (main.js)
                      │  UIコールバック
                      ├──→ Properties Panel (properties.js)
                      └──→ Toolbar (toolbar.js)
```

---

## JSON データフォーマット

ダイアグラムは以下の JSON 構造で保存されます:

```json
{
  "name": "machinations-diagram",
  "nodes": [
    {
      "id": "n_xxx",
      "type": "pool",
      "x": 400,
      "y": 200,
      "properties": {
        "name": "所持金",
        "capacity": -1,
        "startValue": 10,
        "activationMode": "passive",
        "pullMode": "pull"
      }
    }
  ],
  "connections": [
    {
      "id": "c_xxx",
      "type": "resourceConnection",
      "source": "n_src",
      "target": "n_pool",
      "properties": {
        "rate": 3,
        "label": ""
      }
    }
  ],
  "variables": {}
}
```

---

## 関連ページ

- [[Simulation]] -- シミュレーション操作方法
- [[Node Types]] -- ノードのデータ定義
- [[Connection Types]] -- 接続のデータ定義
- [[References]] -- 設計の参考文献
