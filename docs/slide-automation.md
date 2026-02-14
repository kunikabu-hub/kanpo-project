# スライド作成自動化ガイド

## 方法1: Manus AI単体

### 概要

Manusのスライド生成機能でテーマ入力のみで自動生成。

### 手順

1. manus.im にログイン
2. プロンプトを入力（テーマ・対象読者・枚数など）
3. AIがWeb調査→構成→デザインまで自動処理（10枚で約5分）
4. レビュー・編集
5. PPTX / Google Slides / PDF でエクスポート

### メリット

- 手軽にドラフトを作成できる
- Web調査を含めた自動構成
- カスタムPowerPointテンプレートのアップロード対応（2025年11月〜）

### デメリット

- 画像選択の精度が低い（手動差し替えが必要）
- あくまで「ドラフト」品質
- 1回の生成で300〜500クレジット消費
- 高負荷時にエラーが発生することがある

---

## 方法2: Claude Code + PowerPoint MCP（推奨）

### 概要

Claude Codeに直接PowerPoint生成用MCPサーバーを接続し、コンテンツ生成からPPTX出力まで一貫して自動化。

### ワークフロー

```
ユーザーの指示
    │
    ▼
Claude Code（構成・コンテンツ生成）
    │
    ▼
PowerPoint MCP Server（python-pptx経由でPPTX生成）
    │
    ▼
完成したPPTXファイルを出力
```

### 利用可能なMCPサーバー

| MCPサーバー | 特徴 | GitHub |
|---|---|---|
| Office-PowerPoint-MCP-Server | python-pptxベース、25種のテンプレート内蔵 | GongRzhe/Office-PowerPoint-MCP-Server |
| PPT_MCP_Server | PPTX作成・編集の自動化 | socamalo/PPT_MCP_Server |
| claude-office-skills | PPTX/DOCX/XLSX/PDF対応スキルセット | tfriedel/claude-office-skills |
| Google Slides MCP (Composio) | Google Slidesを直接操作 | composio.dev |

### セットアップ例（Office-PowerPoint-MCP-Server）

```bash
claude mcp add pptx-server -s user -- npx office-powerpoint-mcp-server
```

### メリット

- Claudeの言語能力でコンテンツ品質が高い
- python-pptxによる細かいレイアウト制御
- ブランドテンプレートの適用が容易
- Manus側のクレジット消費なし

### デメリット

- 初期セットアップが必要
- ビジュアルデザインはテンプレート依存

---

## 比較まとめ

| 項目 | Manus単体 | Claude Code + PowerPoint MCP |
|---|---|---|
| 手軽さ | ブラウザのみで完結 | 初期セットアップ必要 |
| 品質 | ドラフト向け | カスタマイズ可能で高品質 |
| コスト | クレジット消費あり | 追加コストなし |
| カスタマイズ性 | 限定的 | 高い |
| 繰り返し利用 | クレジット消費が課題 | 制限なし |

## ユースケース別推奨

- **素早くアイデアを形にしたい** → Manus単体
- **クライアント向け資料を繰り返し作成** → Claude Code + PowerPoint MCP
- **既存テンプレートに沿った資料作成** → Claude Code + PowerPoint MCP
