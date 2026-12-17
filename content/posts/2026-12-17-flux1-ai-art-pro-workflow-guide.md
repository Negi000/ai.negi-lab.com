---
title: "FLUX.1入門：買い替え前にComfyUIで試すこと"
date: 2026-12-17T00:00:00+09:00
slug: "flux1-ai-art-pro-workflow-guide"
description: "手持ちのPCでFLUX.1を試す方法と、モデル・生成画像の利用条件を公式資料に沿って整理します。"
cover:
  image: "/images/og-default.png"
  alt: "Negi AI Labの共通サムネイル"
  relative: false
categories:
  - "AI News"
tags:
  - "FLUX.1"
  - "ComfyUI"
  - "ローカル画像生成"
---

FLUX.1は[Black Forest Labsが2024年8月に公開した画像生成モデル群](https://bfl.ai/blog/24-08-01-bfl)です。作品ギャラリーへの掲載は、新モデルの発表や性能比較ではありません。

## 手持ちのPCで試す
[ComfyUI公式ガイド](https://docs.comfy.org/tutorials/flux/flux-1-text-to-image)から、用途に合う公式例を一つ選びます。複数ファイルの構成と、小さい単一ファイルのFP8構成が紹介されています。まず追加ノードなしで、小さめの画像を1枚ずつ試してください。

ゲーム用の背景なら、速さだけでなく、手や小物の崩れ、看板の文字、手直しまでの時間を比べます。正確な文字は背景と分けて後から載せる方法もあります。必要なGPUメモリは構成と画像サイズで変わるので、購入は手持ちの環境で試してから判断してください。

## モデルと生成画像の利用条件は別
[FLUX.1 devの配布ライセンス](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/LICENSE.md)はモデル・派生モデルの利用を非商用目的に限ります。生成済み画像を条件付きで商用利用できる条項は、重みを商用目的で動かす許可ではありません。[schnellの公式配布](https://huggingface.co/black-forest-labs/FLUX.1-schnell)はApache-2.0です。

日本で生成画像が著作物に当たるかは、人の創作意図と寄与を制作過程全体から個別に判断すると[文化庁](https://www.bunka.go.jp/seisaku/chosakuken/kaizoku/faq.html)は説明しています。レタッチが必須でも、権利を保証するものでもありません。

*訂正：初出時の生成速度、機材の必須条件、他モデルとの比較には裏付けがなかったため削除し、利用条件と著作権の説明を公式資料に沿って改めました。*
