---
title: "MITNC-1.0とは？ 標準MITとの違いと、Claudeにコードを渡す前の確認点"
date: 2026-12-20T00:00:00+09:00
slug: "mitnc-license-claude-local-llm-gpu-guide"
description: "MITNC-1.0の原文をもとに、標準MITとの違い、除外対象、独立利用者の扱いを整理します。"
cover:
  image: "/images/posts/2026-12-20-mitnc-license-claude-local-llm-gpu-guide.jpg"
  alt: "記事のイメージ画像"
  relative: false
categories:
  - "AI Tools"
tags:
  - "MITNC-1.0"
  - "ソフトウェアライセンス"
  - "Claude Code"
---
MITNC-1.0は、標準MITと同じライセンスではありません。Anthropicなど、原文が定める除外対象には権利を付与しない独自ライセンスです。対象となる行為は学習に限らず、一方で独立した利用者が自分の目的でツールを選ぶ場合も別に扱っています。[MITNCの公式リポジトリ](https://github.com/the-shop/mitnc)・[ライセンス原文](https://github.com/the-shop/mitnc/blob/main/LICENSE)

## 標準MITとの違い

[標準MITライセンス](https://opensource.org/license/mit)は、著作権表示と許諾文の保持を条件に、利用・変更・再配布などを広く許諾します。MITNC-1.0はそこに除外規定を加え、再配布や派生物にもその規定を引き継ぐよう求めています。公開リポジトリでソースを読めることと、標準MITで利用できることは別です。[MITNC原文 第1・2節](https://github.com/the-shop/mitnc/blob/main/LICENSE)

## 「学習禁止」だけではない

第2節では、Anthropicとその関連会社、一定の条件で代理・指示を受けて行動する者や、対象となるサービス・自動化システムを定義しています。除外対象について権利を留保する範囲には、学習のほか、アクセス・複製・索引化・評価なども含まれます。「学習に使わない」という設定だけで、この条項との関係が決まるわけではありません。[MITNC原文 第2節(a)・(b)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

## Claudeにコードを渡す前に確認すること

第2節(c)は、除外対象に承知のうえで成果物を提供することを禁じる一方、独立した第三者がAnthropicのためではない自分の目的で選んだツールやサービスを使うことは制限しない、と述べています。その利用でAnthropic側に保持・学習・評価などの権利が生じるわけでもありません。つまり、原文から「Claudeを使うことは一律に禁止」または「自分の目的なら何を渡してもよい」とは断定できません。[MITNC原文 第2節(c)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

確認すべきなのは、対象ファイルと版に適用されるライセンス、実際にツールへ送られる範囲、サービス側の処理・保持条件です。不明なら、確認できるまで対象コードや派生物を送らないのが無難です。本記事は原文の読みどころを示すもので、個別の利用可否や法的効力を判断するものではありません。

旧版で紹介していたGPU・Macの購入目安は、このライセンスから導けるものではないため削除しました。
