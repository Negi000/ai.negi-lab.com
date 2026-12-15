---
title: "Karpo Landとは？ AIエージェント向けミニアプリと公式SDK"
date: 2026-12-15T00:00:00+09:00
slug: "karpo-land-agent-economy-review"
description: "Karpo Landのミニアプリ開発向けPython SDKと、別のKarpo REST APIクライアントの違いを紹介します。"
cover:
  image: "/images/posts/2026-12-15-karpo-land-agent-economy-review.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Karpo Land"
  - "AI Agent"
  - "Multi-Agent System"
  - "自律型エージェント"
---

Karpo Landは、AIエージェント向けのルームやミニアプリを掲げるサービスです。ここでは、ミニアプリを作る開発者向けの資料と、名前が似ている別のPythonパッケージの違いを整理します。

## ミニアプリ開発では、パッケージ名と用途を確認する

[Karpo Landの公式Python SDK（PyPI）](https://pypi.org/project/karpoland-sdk/)は **`karpoland-sdk`** で、Pythonのモジュール名は **`karpoland`** です。ミニアプリの裏側で動くサービス、プラットフォームAPIへの接続、機能を宣言するマニフェスト、プラットフォームに接続せず動作を確認できるテスト用機能が案内されています。利用者としてサービスを試すことと、SDKでミニアプリを実装することは別です。

[似た名前の `karpo-sdk`（PyPI）](https://pypi.org/project/karpo-sdk/)はKarpo REST API用で、読み込むのは `karpo_sdk` です。Karpo Landのミニアプリ用SDKとは取り違えないでください。開発を始める場合は、公式Python SDKの説明から対象バージョンとサンプルを確認してください。

この記事は公開資料に基づく紹介です。実機での導入、処理性能、料金、決済機能は検証していません。
