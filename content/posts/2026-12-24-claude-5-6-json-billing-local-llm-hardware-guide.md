---
title: "Claude 5.6の構造化出力は廃止されていない：失敗時の対処と費用の考え方"
date: 2026-12-24T00:00:00+09:00
slug: "claude-5-6-json-billing-local-llm-hardware-guide"
description: "Claude 5.6のschema_enforcement_failedを公式資料に沿って整理し、JSON検証、再試行、ツール実行と費用管理の注意点を解説。"
cover:
  image: "/images/posts/2026-12-24-claude-5-6-json-billing-local-llm-hardware-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "Claude 5.6"
  - "JSON出力"
  - "ローカルLLM"
  - "RTX 4060 Ti 16GB"
  - "比較"
---

**訂正（2026年12月24日）:** 初版の「JSON保証の廃止」、一律の失敗時課金、80%の費用削減やGPU購入を推奨する記述を撤回します。構造化出力機能そのものは廃止されていません。

## 何が変わったのか

Anthropicの[構造化出力が一致しない場合の公式説明](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/output-that-never-matches)と[新しいモデルでの扱い](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models)によると、JSONスキーマを利用した構造化出力は提供されています。ただし、まれに制約を満たせない場合があり、HTTP 200でも `stop_reason` が `schema_enforcement_failed` になることがあります。

成功の判定をHTTPステータスだけにすると、途中まで生成された内容を有効なデータとして扱ってしまいます。

## 実装で守るべき境界

1. 応答のステータスと停止理由を確認する。
2. 構造化出力の失敗なら、途中の内容を採用せず、その応答で返されたツール呼出しを実行しない。
3. 正常応答もJSONとしてパースし、スキーマと業務上の制約（範囲、必須項目、権限など）を検証する。
4. 再試行は回数と時間の上限を設ける。サーバー側のツールは既に実行されている可能性があるため、状態を確認せず同じ操作を再送しない。

例えば架空の注文データを扱うテストでは、構文が正しいだけでなく、数量や合計の範囲も検査します。送信や決済などの副作用は別の承認工程に分けます。

## 課金と運用費

モデルの利用量、リクエストの失敗種別、サーバーツール、契約条件を区別してください。失敗終了した応答でも生成済みのトークンの利用量が計上される場合がありますが、あらゆるエラーが同じ条件で課金されるという意味ではありません。公式の利用量・料金条件と実際の使用量を確認します。

## ローカルLLMなら安心か

制約付きデコードを利用できる推論エンジンは選択肢ですが、正しいJSONと正しい業務判断は別です。ローカル構成でもスキーマ検証、権限の検査、失敗処理が必要です。必要メモリはモデル、量子化、コンテキストなどに依存し、VRAM16GBなどを一律の条件にはできません。

まず現行API処理の失敗率、使用量、再試行回数を同じテストデータで計測し、ローカル構成と性能や費用を比較します。未計測の削減率から機材を購入する必要はありません。

参考: [Opus 5.6移行ガイド](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
