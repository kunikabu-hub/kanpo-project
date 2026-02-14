# Manus AI 連携ガイド

## Manus AIとは

- 自律型AIエージェント（2025年3月ローンチ、Butterfly Effect Pte Ltd開発）
- タスクを自動で分解し、検索・データ解析・コード実行などをバックグラウンドで遂行
- 内部的にAnthropicのClaudeモデルを利用
- 2025年12月にMetaが約20億ドルで買収

## Claude Codeとの連携方法

### MCP（Model Context Protocol）経由

Manus AIはMCPにネイティブ対応しており、Claude Codeから接続可能。

#### セットアップ手順

1. ManusダッシュボードでAPIキーを取得（Settings > API Keys）

2. Claude CodeにMCPサーバーを追加:

```bash
claude mcp add manus-mcp -s user -e MANUS_MCP_API_KEY="your-api-key" -- npx manus-mcp
```

3. 接続確認:

```bash
claude mcp list
```

### 利用可能なMCPサーバー

| サーバー | 概要 |
|---|---|
| `manus-mcp`（公式/npm） | タスク作成、Webhook管理、ワークフロー統合 |
| `nanameru/Manus-MCP`（GitHub） | コミュニティ製の実装 |
| `Iron Manus MCP` | 6フェーズのタスクオーケストレーション |

### 注意点

- Claude → MCP → Manus → Claude という二重呼び出しになる
- ManusのAPIキーが必要
- Manus側のクレジット消費に注意

## Manusの料金体系

| プラン | 月額 | クレジット |
|---|---|---|
| 無料 | 0円 | 毎日300（初回1,000ボーナス） |
| Starter | 約3,000円（$20） | 月4,000 + 毎日300 |
| Pro | 約6,000円（$40） | 月8,000〜 + 毎日300 |
| Max | 約30,000円（$200） | 月40,000 + 毎日300 |

## 参考リンク

- [Manus AI公式](https://manus.im/)
- [Manus MCP Connectors](https://manus.im/docs/integrations/mcp-connectors)
- [nanameru/Manus-MCP (GitHub)](https://github.com/nanameru/Manus-MCP)
