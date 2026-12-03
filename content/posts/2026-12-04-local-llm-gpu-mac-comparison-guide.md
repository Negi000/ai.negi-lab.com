---
title: "ローカルLLM用GPUとMacの選び方：モデルのサイズから必要メモリを見積もる"
date: 2026-12-04T00:00:00+09:00
slug: "local-llm-memory-sizing-gpu-mac-guide"
description: "VRAM 8GB・16GBやMacのユニファイドメモリで試せる範囲と、70BモデルのFP16・4bitの違いを整理します。"
cover:
  image: "/images/posts/2026-12-04-local-llm-gpu-mac-comparison-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "RTX 4060 Ti 16GB"
  - "ローカルLLM"
  - "Claude Code"
  - "VRAM比較"
---
## 結論：パソコンより先に、使うモデルを決める

Claude Codeなどでクラウドのモデルを使うだけなら、推論用GPUを買う必要はありません。ローカルで動かしたい場合も、まず手持ちのPCで小さな量子化モデルを試し、速度や回答の質が足りない理由を確かめる方が、金額だけで機種を選ぶより確実です。

## 重みの理論値を出す

以下は重みだけの概算で、単位は十進GBです。実際には量子化の管理情報、長い入力を保持するKVキャッシュ、一時バッファ、OSなどの余裕が必要です。GGUFを使う場合は、候補の実ファイルサイズも見てください。

| モデル規模 | FP16の重み | 4bitの理論値 |
|---|---:|---:|
| 8B | 約16GB | 約4GB |
| 14B | 約28GB | 約7GB |
| 32B | 約64GB | 約16GB |
| 70B | 約140GB | 約35GB |

たとえば32Bの4bitは重みの理論値だけで16GBです。16GBのGPUにすべて載るとは見込まず、一部の処理をCPUとシステムRAMに回す場合の速度も確認しましょう。GPUを2枚使う場合も、メモリが自動で合算されるわけではありません。実行環境のモデル分割対応と転送コストを確認してください。

## Windows/LinuxとMacの選び方

- **手持ちがVRAM 8GB**：数B〜8B級の4bitモデルを短い文脈で試すところから。16GB必須ではありません。
- **16GBのGPUを候補にする場合**：7〜14B級の量子化モデルを検討しやすくなります。ただし長文や同時処理の余裕は別に確認。RTX 4060 Tiは[仕様上8GB版と16GB版](https://www.nvidia.com/en-us/geforce/graphics-cards/40-series/rtx-4060-4060ti/)があるので、商品名だけで判断しないでください。
- **Macの大きなユニファイドメモリを候補にする場合**：CPU・GPU・OSなどで共有する容量です。全容量をモデルに割り当てられるとは限りません。実際のモデル、文脈長、利用する推論ソフトで判断してください。

## 買い替え前に測ること

同じ課題と同じ入力長で、最初の返答までの時間、生成速度、メモリのピーク、回答を採用できた割合を並べます。APIの利用費だけでなく、電気代や調整にかかる時間も比較対象です。日常は小型モデル、大きい作業だけクラウドという併用もできます。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">RTX 4060 Tiには8GB版と16GB版があります。購入前に容量と型番を確認してください。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## よくある質問

### Q1: VRAM 8GBでもローカルLLMを試せますか？

はい。数B〜8B級の軽量な量子化モデルを短い文脈で試せます。収まるかは実ファイルのサイズ、文脈長、実行環境によります。

### Q2: GPUメモリ48GBなら70BをFP16で動かせますか？

全重みをGPUに置く前提では収まりません。70BのFP16重みだけで約140GBです。4bitの理論値は約35GBですが、実際には量子化の管理情報や実行時メモリが加わります。

### Q3: Claude Codeを使うためにGPUを買うべきですか？

クラウド上のモデルを使うだけなら、推論用GPUの購入は不要です。ローカルモデルを使いたい場合は、モデル・ツール・機能の互換性を別に確認してください。

---

## あわせて読みたい

- [Claude CodeとローカルLLM開発環境の選び方：実務で差がつくGPU・Mac比較ガイド](/posts/2026-09-14-claude-code-ai-coding-hardware-guide/)
- [Claude Code時代のPC選び方！エラーをコピペしない最強の開発環境とおすすめスペック比較](/posts/2026-06-30-claude-code-ai-coding-pc-specs-comparison/)
- [Claude Codeのバックグラウンド送信仕様から考えるAI開発環境の選び方とおすすめハードウェア比較](/posts/2026-10-30-claude-code-background-agent-vs-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "VRAM 8GBでもローカルLLMを試せますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい。数B〜8B級の軽量な量子化モデルを短い文脈で試せます。収まるかは実ファイルのサイズ、文脈長、実行環境によります。"
      }
    },
    {
      "@type": "Question",
      "name": "GPUメモリ48GBなら70BをFP16で動かせますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "全重みをGPUに置く前提では収まりません。70BのFP16重みだけで約140GBです。4bitの理論値は約35GBですが、実際には量子化の管理情報や実行時メモリが加わります。"
      }
    },
    {
      "@type": "Question",
      "name": "Claude Codeを使うためにGPUを買うべきですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "クラウド上のモデルを使うだけなら、推論用GPUの購入は不要です。ローカルモデルを使いたい場合は、モデル・ツール・機能の互換性を別に確認してください。"
      }
    }
  ]
}
</script>
