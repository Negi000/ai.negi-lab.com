---
title: "Qwen4はローカルで動く？ Maxと35B-A3Bの違いとPC選び"
date: 2026-11-06T00:00:00+09:00
slug: "qwen4-leak-local-llm-gpu-mac-comparison"
description: "Qwen4-Maxの公式提供先と、ローカル向け公開モデルQwen4-35B-A3Bを区別。Ollamaのファイルサイズと実行時メモリの考え方を解説します。"
cover:
  image: "/images/posts/2026-11-06-qwen4-leak-local-llm-gpu-mac-comparison.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "Qwen4"
  - "ローカルLLM"
  - "Ollama"
lastmod: 2026-12-09T07:10:00+09:00
---

**ローカルで試すならQwen4-35B-A3B、Maxを使うなら公式のホスト版**です。両者は別のモデルです。PC購入の判断に、未確認の「Max 120B」の情報は使わないでください。

| モデル | 公式の提供形態 |
| --- | --- |
| Qwen4-Max | [Alibaba Cloudの発表](https://github.com/AlibabaCloud-Official/Qwen4/discussions/1)ではAPIやQwen Studioなどから利用。ローカル用のMaxの重みの公開は、この案内では確認できません。 |
| Qwen4-35B-A3B | [Qwenの公式モデルカード](https://huggingface.co/Qwen/Qwen4-35B-A3B)から重みを確認できる別モデル。手元での実行はこちらを検討します。 |

## ローカルで試す前に見る数字

35B-A3Bの「3B」は、公式モデルカードで言語部分の処理時に活性化するとされるパラメータ数です。3Bモデルと同じ容量で動くという意味ではありません。モデルカードには別途n-gram埋め込みとMTPも記載されています。

[Ollamaのタグ一覧](https://ollama.com/library/qwen4/tags)では、`qwen4:35b-a3b` が約36〜37 GB、`qwen4:35b-a3b-q4_K_M` が約37 GBと表示されています。**これは配布サイズで、必要RAMやVRAMの実測ではありません。** OSや他アプリ、モデルの配置、入力の長さや実行時に作るキャッシュでも必要量は変わります。

1. 無理なくダウンロードできる空き容量と、ランタイムが対象タグに対応しているかを確認します。
2. 手持ちの機材で、短い入力・一人分の同時利用から試します。モデルカードの最大コンテキストを最初から割り当てる必要はありません。
3. 同じ設定で、応答開始までの時間、生成速度、RAM・VRAMのピークを測ります。メモリが足りないなら、より小さいモデルも同じ仕事で比較します。

## NVIDIAとApple Siliconは、容量だけで決めない

NVIDIA機では、GPUに収まらない部分をRAM側で扱えるかはランタイムとモデル形式にもよります。扱えても、全体がGPUに載る場合と同じ速度にはなりません。Apple Siliconの統合メモリはCPU・GPUで共有され、OSや他アプリも使います。搭載量をすべて推論に使えるわけではありません。

**既存のPCで用途を満たせるなら、買い替えは不要です。** Maxを使うこと自体が目的で、外部サービスへ送れるデータならホスト版を検討できます。ローカル処理が必須なら、入力を外に出さずに試せる対応ランタイムと公開モデルを基準に選びます。機材の比較は[ローカルLLM用PCの確認ポイント](/posts/local-llm-hardware-guide-rtx-vs-mac/)も参考にしてください。この記事では機種別の速度を実測していません。

> 2026年12月9日訂正：旧版の未確認の120B情報と、それを前提としたGPU・Mac購入推奨を撤回し、公式の提供形態と公開モデルを分けました。

## よくある質問

### Qwen4-Maxをローカルで動かせますか？

公式発表で確認できるのはAPIやホスト版の提供です。ローカル用として公開されているQwen4-35B-A3Bは別モデルです。

### A3Bなら3Bモデルと同じメモリで動きますか？

いいえ。3Bは活性化パラメータの表示で、重み全体や実行時のメモリ容量を表しません。

### 37 GBのダウンロードならRAM 37 GBで足りますか？

配布サイズと実行時メモリは別です。選んだランタイム、入力長、CPUとGPUへの配置などを固定して実測してください。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Qwen4-Maxをローカルで動かせますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "公式発表で確認できるのはAPIやホスト版の提供です。ローカル用として公開されているQwen4-35B-A3Bは別モデルです。"
      }
    },
    {
      "@type": "Question",
      "name": "A3Bなら3Bモデルと同じメモリで動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。3Bは活性化パラメータの表示で、重み全体や実行時のメモリ容量を表しません。"
      }
    },
    {
      "@type": "Question",
      "name": "37 GBのダウンロードならRAM 37 GBで足りますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "配布サイズと実行時メモリは別です。選んだランタイム、入力長、CPUとGPUへの配置などを固定して実測してください。"
      }
    }
  ]
}
</script>
