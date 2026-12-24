---
title: "OWASP AISVSから学ぶAIコーディングツールの安全な運用：入力・実行・検査"
date: 2026-12-22T00:00:00+09:00
slug: "owasp-aisvs-ai-coding-security-guide"
description: "OWASP AISVSのコード生成向けAppendix Cを中心に、入力データ、ツール権限、生成コードの検査を分けて整理します。"
cover:
  image: "/images/posts/2026-12-22-owasp-aisvs-ai-coding-security-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI News"
tags:
  - "AISVS"
  - "AIセキュリティ"
  - "Cursor"
  - "脆弱性診断"
---

**訂正（2026年12月24日）:** 初版でAISVSを製品の性能・安全性比較の根拠とした説明、特定GPUで機密コードを安全に扱えるという断定を撤回しました。

## AISVSが示していること

OWASPのAI Security Verification Standard（AISVS）はAIシステムのセキュリティ確認に使う基準です。[Appendix C（1.01、AI for Code Generation）](https://github.com/OWASP/AISVS/blob/main/1.01/en/0x92-Appendix-C_AI_for_Code_Generation.md)では、AIをコード生成に使う組織で検討すべき管理策が整理されています。[NECの2026年10月9日の解説](https://group.nec/jp/ja/solutions/cybersecurity/blog/261009)も関連する実務上の考え方を解説しています。

特定製品が安全という認定でも、ローカルLLMなら情報漏えいが起きないという保証でもありません。

## 3つの境界を分けて考える

1. **入力する情報。** 外部AIに渡せる情報の種類と範囲を決める。機密コード、秘密鍵、顧客情報を許可なくコンテキストに含めない。学習への利用と推論時の送信・保管は区別する。
2. **実行する操作。** エージェントが使えるツールと権限を必要最小限にする。ネットワークやファイル書込み、認証情報を使う作業は別々に制限し、外部コンテンツの指示をそのまま実行しない。
3. **出力の検査。** AI生成コードを通常のコードと同じようにレビューし、テスト、依存関係、ライセンス、認証と認可を確認する。生成したこと自体を検査の代わりにしない。

Appendix Cの管理策（AC1・AC11等）は、組織での入力管理やツール利用、検査のチェックリストを作る際の出発点になります。

## 小さく始めるチェックリスト

- テスト用のリポジトリとダミーデータで、想定外の読取りや書込みができないか確認する。
- コード差分とツールの実行記録を確認できる状態にする。
- 本番デプロイ、外部通信、秘密の利用は用途ごとの権限と承認に分ける。
- ローカル推論でも埋め込み、外部検索、追加ツールの接続先を確認する。

ハードウェアの容量や推論速度は別の評価項目です。AISVSのチェック結果だけで、GPUの選定や製品の安全性ランキングを決めることはできません。
