---
title: "Inferrax（inferrex）とは？ Apple SiliconのLLMメモリ実測とMac・RTX比較の注意点"
date: 2026-12-24T00:00:00+09:00
slug: "inferrax-llm-engine-mac-rtx-comparison-guide"
description: "公開リポジトリの特定モデルの測定値を整理し、ディスク容量、実行メモリ、GPUのメモリ分割を区別します。"
cover:
  image: "/images/posts/2026-12-24-inferrax-llm-engine-mac-rtx-comparison-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "Inferrax"
  - "Metal 4.1"
  - "Apple Silicon"
  - "ローカルLLM 選び方"
  - "RTX 4090 比較"
---

**訂正（2026年12月24日）:** 初版のMac Studio 128GB必須、RTX 4090二枚が最低条件、未確認の速度・費用比較を撤回しました。以下は公開リポジトリの報告に基づく説明で、独自の性能測定ではありません。

## 何が公開されているのか

[inferrexの公開リポジトリ](https://github.com/erfanzar/inferrex)では、Apple Silicon向けの推論エンジンと、特定のモデル・構成での測定結果が公開されています。大きなMoEモデルの実行時メモリを抑える事例ですが、モデルのパラメータ数だけで必要容量が決まるわけではありません。

| 公開例の指標 | 意味 |
|---|---|
| 95B-A7B | 特定のMoEモデルの規模・有効パラメータ |
| 約46.55 GiB | MXFP4とMTPを含む当該チェックポイントのディスク容量 |
| 約23.2 GiB | M5 Max・64 GiBメモリ環境の報告されたピーク使用量（19 GiB上限設定の例） |

これらは同じ測定量ではありません。ディスク容量、実行時メモリ、設定上限を混同しないことが重要です。他のモデルや文脈長、複数同時処理の性能を保証する値ではありません。

## MacとRTXで比較する前に

Apple SiliconのユニファイドメモリはCPUとGPUで共有され、OSや他アプリも消費します。[Mac mini M4/M4 Pro仕様](https://support.apple.com/en-am/121555)では、M4の最大構成は32GB、M4 Proは64GBです。モデル名と搭載可能なメモリを区別して確認します。

[NVIDIA RTX 4090の仕様](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4090/)は24GBのGPUメモリで、NVLinkは搭載していません。二枚使っても自動的に一枚の48GB GPUとして利用できるわけではなく、推論エンジン側の分割対応や通信負荷が関係します。

## 実際の選び方

- 対象モデル、量子化、実行エンジンの対応機種を確認する。
- 同じ入力と出力長で、初回応答時間、生成速度、ピークメモリを測る。
- 同時タスク、コンテキストの長さ、OSのメモリ使用も含める。
- 推論と学習・微調整の必要量を分ける。
- 電力、追加機材、クラウド利用料を実測に基づいて比較する。

公開された単一のベンチマークを理由に128GBのMacや複数GPUを購入する必要はありません。まず現在の環境で使いたいモデルを小規模に試し、不足が確認できた部分に投資する方が判断しやすくなります。
