---
title: "AIコーディングとローカルLLMのPC選び｜GPUを買う前に確認すること"
date: 2026-12-03T00:00:00+09:00
slug: "ai-coding-local-llm-hardware-guide-rtx-mac"
description: "クラウド推論とローカルLLMの違いから、手元のPCで測るべき項目、GPUとMacの公式仕様の読み方まで。買い替えが必要かを判断するチェックリスト。"
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "ローカルLLM"
  - "RTX 4090"
  - "Apple Silicon"
  - "Cursor"
  - "AIコーディング"
---

## 結論：今のPCで1つ作業を終わらせてから考える

クラウドでAIコーディングを使うなら、そのためだけにGPUを買い替える必要はありません。ローカルLLMを使うなら、先に「どのモデルに、どれだけのコードを読ませて、何をさせたいか」を決めます。必要なメモリはモデル名だけでなく、量子化（精度を抑えてモデルを小さくする方法）、入力の長さ、同時実行数で変わります。

### クラウドとローカル、どちらから始めるか

| やりたいこと | まず試す方法 | 確認すること |
|---|---|---|
| コードの説明、修正案、テスト作成を試したい | 今のPCでクラウド推論を利用 | APIや契約の費用、コードの送信先と社内ルール |
| 外に出せないコードを扱いたい | 手元のPCで小さな量子化モデルを試す | エディタや拡張機能がコード・ログを外へ送らない設定か |
| 複数ファイルを横断する修正をローカルで任せたい | 実際の作業に近いサンプルで検証 | ファイルを正しく選び、編集し、テストまで完了できるか |

たとえばClineは複数の[ローカル推論プロバイダー](https://docs.cline.bot/running-models-locally/overview)に対応しています。エディタからローカル推論先を指定することと、エディタや周辺サービスまで完全にオフラインで動くことは別です。機密コードを扱う場合は、使う機能ごとに通信先と保存設定を確認してください。

## 手元のPCで測る手順

1. 機密を含まないサンプルで、普段の作業を1件選びます。例：既存関数の不具合を直し、テストを1件追加する。
2. 小さな量子化済みコードモデルを読み込み、モデル名・量子化版・コンテキスト設定を記録します。同じ条件で、回答までの時間とタスク完了までの時間、メモリのピーク、テストの成否を測ります。
3. 短い入力は快適でも普段の長さで落ちるなら、入力を減らすか、より小さいモデルを試します。メモリに余裕があっても誤編集や再試行が多いなら、ハードウェアを買う前にモデルやエディタとの相性を見直します。

配布ファイルのサイズは目安です。実行時はモデル本体のほか、入力の処理や内部キャッシュ、同時実行にもメモリを使います。Macの統合メモリはCPUとGPUで共有され、OSや他のアプリも使うため、搭載量のすべてを推論に割り当てられるわけではありません。

## GPU・Macの仕様を読み違えないために

- **RTX 4060 Ti**：公式仕様は8 GB版と16 GB版です。中古やBTOではカード名だけで判断せず、搭載メモリを確認します。[NVIDIA仕様](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4060-4060ti/)
- **RTX 4090／5090**：4090は24 GB、5090は32 GB。購入前に使う推論ソフトと実測を確認します。4090のNVIDIAリファレンス構成でのシステム電源の目安は850 W。CPUや販売メーカー、電源の配線、ケース寸法に応じて個別に確認してください。[RTX 4090仕様](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4090/)・[RTX 5090仕様](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5090/)
- **Mac Studio**：Appleの2025年モデルではM4 Maxに最大128 GBの構成があり、M3 Ultraには96 GBと256 GBの構成があります。中古はチップ名と実際の搭載量を確認してください。[Appleの技術仕様](https://support.apple.com/en-us/122211)
- **フルサイズのDeepSeek-V3**：Ollamaの671B配布版は約404 GB。24 GBのGPUや64〜128 GBのMacに、その配布版を収める前提では選べません。「DeepSeek」という名前が同じでも、モデル名・タグ・サイズを照合してください。[Ollamaのモデル一覧](https://ollama.com/library/deepseek-v3)

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">価格の参考（購入は動作確認のあとで）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB PC</strong>
<p style="color:#555;margin:8px 0;font-size:14px">すでに16 GB版を比較対象に決めた方向け。製品名だけでなく搭載メモリと保証をご確認ください。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2520%25E3%2583%2587%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%2588%25E3%2583%2583%25E3%2583%2597%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2520%25E3%2583%2587%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%2588%25E3%2583%2583%25E3%2583%2597%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB%20%E3%83%87%E3%82%B9%E3%82%AF%E3%83%88%E3%83%83%E3%83%97&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 購入前の最後の確認

メモリ不足が実測で分かってから、今のPCの増設・換装、完成品、クラウドの費用を比べます。ローカル推論をたまに使う場合と、毎日長時間使う場合では、電気代や待ち時間を含めた費用は違います。業務なら、実際に使うモデルのライセンスと、推論先のデータ取扱いも確認します。価格や作業時間の節約額は、用途ごとの見積もりにしてください。

## よくある質問

### AIコーディングにVRAM 16 GBは必須ですか？

いいえ。クラウド側で推論するなら、PCに専用GPUは必須ではありません。ローカルで動かす場合は、モデルの量子化版、入力の長さ、同時実行数によって必要なメモリが変わります。

### RTX 4090の24 GBやMacの128 GBでDeepSeek-V3のフルモデルは動きますか？

OllamaのDeepSeek-V3 671B配布版は約404 GBです。この配布版をそのメモリ容量に収めて運用する前提では選べません。小型の別モデルやクラウド推論を検討してください。

### GPUは最初から2枚必要ですか？

いいえ。複数GPUへの分割は推論ソフトの対応が必要で、容量や速度が単純に倍になるわけではありません。まず1台で目的の作業を測り、性能不足の原因を確認しましょう。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "AIコーディングにVRAM 16 GBは必須ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。クラウド側で推論するなら、PCに専用GPUは必須ではありません。ローカルで動かす場合は、モデルの量子化版、入力の長さ、同時実行数によって必要なメモリが変わります。"
      }
    },
    {
      "@type": "Question",
      "name": "RTX 4090の24 GBやMacの128 GBでDeepSeek-V3のフルモデルは動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "OllamaのDeepSeek-V3 671B配布版は約404 GBです。この配布版をそのメモリ容量に収めて運用する前提では選べません。小型の別モデルやクラウド推論を検討してください。"
      }
    },
    {
      "@type": "Question",
      "name": "GPUは最初から2枚必要ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。複数GPUへの分割は推論ソフトの対応が必要で、容量や速度が単純に倍になるわけではありません。まず1台で目的の作業を測り、性能不足の原因を確認しましょう。"
      }
    }
  ]
}
</script>
