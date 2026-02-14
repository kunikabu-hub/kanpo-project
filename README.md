# かんぽプロジェクト管理

## 概要

かんぽ生命関連プロジェクトのドキュメント管理・ツール連携に関するリポジトリ。

## ディレクトリ構成

Google Drive 共有フォルダの整理済み構成:

```
【社外共有用】SHEAR DRIVE/かんぽ/
├── 01_提案書・企画
├── 02_CX推進
├── 03_ナラティブDB
├── 04_ラジオ体操絵本
├── 05_絵本サンプル
├── 06_MTG・定例
├── 07_契約・見積もり
│   ├── 契約書/
│   └── 見積もり/
├── 08_素材
│   └── スライド画像/
└── 09_システム仕様
```

## プロンプト

- [絵本脚本AI自動採点プロンプト](prompts/script-evaluator.md) - CX通信→絵本脚本の構造品質を40点満点で機械的に採点（PASS/FAIL判定＋改善指示）
- [三層評価統合プロンプト](prompts/three-layer-evaluator.md) - AI構造評価（25%）×アンケート効果（50%）×脚本専門家（25%）の統合QA判定
- [Manus用スライド生成プロンプト](prompts/manus-slide-generator.md) - 評価結果をManusに貼ってPPTX自動生成

## サンプルデータ

- [アンケートサンプルデータ](samples/survey-sample-data.json) - 3脚本×各15名分の回答データ（三層評価統合プロンプトへの入力用）

## ツール連携

- [Manus AI連携ガイド](docs/manus-integration.md)
- [スライド自動化ガイド](docs/slide-automation.md)
