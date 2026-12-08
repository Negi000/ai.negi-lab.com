---
title: "Claude Codeの障害報告はいつ送信される？ トークン利用と追加請求の確認方法"
date: 2026-12-08T00:00:00+09:00
slug: "claude-code-vs-local-llm-pc-selection-guide"
description: "Claude Codeの障害報告の下書きと送信の違い、自動下書きをオフにする方法、API料金とサブスク利用枠を確認する手順を解説します。"
cover:
  image: "/images/posts/2026-12-08-claude-code-vs-local-llm-pc-selection-guide.jpg"
  alt: "Claude CodeとローカルLLMを題材にしたサムネイル"
  relative: false
categories:
  - "AI Buyer Guide"
tags:
  - "Claude Code"
  - "利用料金"
  - "ローカルLLM"
  - "Ollama"
  - "開発用PC比較"
---

## まず、下書きと送信は別

Claude Code v2.1.238以降では、コマンドが繰り返し失敗したときなどに、Claudeが障害報告を下書きすることがあります。下書きは端末に保存され、利用者が送信を選ぶまではAnthropicに送られません。

`/feedback` を引数なしで開くと、保留中の下書きを読んだり、編集・破棄したりできます。送信するなら、報告だけにするか、会話の記録も添付するかを確認してください。報告だけを選んだ場合も、Claude CodeのバージョンやOS、モデルなどの情報は含まれます。自動下書きが要らなければ、`/config` の **Claude-drafted feedback** をオフにします。1セッションだけ止めたい場合は、起動時に環境変数 `CLAUDE_CODE_SEND_FEEDBACK=0` を設定できます。[Anthropic公式：SendFeedbackの仕様](https://code.claude.com/docs/en/tools-reference#sendfeedback-tool-behavior)

## お金がかかったかは、契約と請求を分けて見る

公式の機能説明だけでは、障害報告の自動下書きが単独で追加請求を発生させるかは確認できません。逆に、「送信していない」ことだけでは、セッション全体のモデル利用がゼロだったとも言えません。費用を確かめるには、Claude Codeで `/usage` を実行し、認証方法と契約に合った数字を見ます。

| 利用方法 | 確認する数字 |
| --- | --- |
| API利用 | `/usage` のセッション費用はトークン数などから計算した目安。確定額は契約先の請求明細で確認。 |
| Claudeのサブスクリプション | プランの利用枠を確認。セッションにドル換算値が表示されても、その額がそのまま追加請求されるわけではない。 |
| サブスクリプションで追加利用クレジットを有効化 | 設定の利用状況で、今月の追加利用額や上限を確認。 |

出典：[Anthropic公式：Claude Codeの費用と利用状況](https://code.claude.com/docs/en/costs)

## PCを買う前に、小さく比べる

支出を下げたいなら、まず既存PCで、テストの雛形や短いコードの説明など、切り出しやすい仕事を一つ試すのがおすすめです。同じ仕事でクラウドとローカルを比べ、**結果を直す時間まで含めて**どちらが安く済むかを見ます。モデルを大きくすると必要メモリは増えますが、用途を決めずに高価なGPUを買う必要はありません。

機材を買う場合、回収の目安は「初期費用 ÷ 毎月の純削減額」です。例えば30万円を半年で回収するには毎月5万円の純削減が必要です。API代が月1万円減っても、電気代や保守費を無視した最短で30か月かかります。メモリやVRAMの見積もり方は、[ローカルLLMの機材ガイド](/posts/local-llm-hardware-guide-rtx-vs-mac/)にまとめています。
