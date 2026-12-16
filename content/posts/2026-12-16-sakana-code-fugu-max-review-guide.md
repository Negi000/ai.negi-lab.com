---
title: "Sakana CodeとFugu Max v2：公開CLIとクラウド推論の違い"
date: 2026-12-16T00:00:00+09:00
slug: "sakana-code-fugu-max-review-guide"
description: "Sakana Codeの公開範囲、既定のFugu Max v2の提供形態、手持ちの環境で試す前の確認点を整理します。"
cover:
  image: "/images/posts/2026-12-16-sakana-code-fugu-max-review-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Sakana Code"
  - "Fugu Max"
  - "日本語LLM"
  - "コーディングエージェント"
---

Sakana AIは2026年12月15日、コーディングエージェントの **Sakana Code** と、既定モデルの **Fugu Max v2** を発表しました。公開されたツールを手元で動かせることと、既定モデルの推論を手元で行えることは別です。[Sakana AI公式発表](https://sakana.ai/sakana-code-release/)

## 何が公開されたのか

Sakana CodeのコアエンジンとCLIはApache 2.0で公開されています。ツールの呼び出し方や処理の流れ、モデルに渡す指示を調整できるのが特徴です。一方、Fugu Max v2はタスクに応じて複数のモデルを使い分ける仕組みで、公式発表ではSakana AIのAPIで提供されています。**CLIの公開を、Fugu Max v2のモデル重みの公開やオフライン動作の根拠にしないでください。**

## 手元の環境で何を確認するか

- **対応環境：** 発表時点でデスクトップ版はmacOS、CLIはmacOSとLinuxです。Windowsネイティブ版は発表時点では提供されていません。
- **通信：** 既定のAPI経由で使う場合、クライアントをローカルに置いても推論は外部のサービスです。機密コードを入れる前に、送信対象と利用条件を確認してください。
- **機材：** この使い方のためだけにRTX 4090などを買う必要はありません。まず、対応環境で機密情報を含まない小さな作業を試すのが無難です。

## 比較するなら、モデルとツールを分ける

同じ日本語の指示を、同じテスト付きの小さな課題で試し、生成されたコードが条件を満たすか、手直しが何回必要かを見ます。ツール側の指示や設定を変えた効果を見たいなら、モデルと課題を固定します。公式のベンチマークは評価条件つきの発表値であり、日本語の要件定義や手元のプロジェクトでの結果を保証するものではありません。本記事では実機の速度測定や機密データの送信試験は行っていません。
