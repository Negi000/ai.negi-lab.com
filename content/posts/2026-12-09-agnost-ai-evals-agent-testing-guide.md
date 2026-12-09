---
title: "Evals by Agnost AI 評価テストの自動化とメンテナンス負荷の解消"
date: 2026-12-09T00:00:00+09:00
slug: "agnost-ai-evals-agent-testing-guide"
description: "AIエージェントの出力評価（Evals）における、正解データ（Ground Truth）の作成と更新を自動化するツール。。プロンプトやモデルを変更するたび..."
cover:
  image: "/images/posts/2026-12-09-agnost-ai-evals-agent-testing-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Agnost AI"
  - "LLM Evals"
  - "AIエージェント評価"
  - "テスト自動化"
---
**注意:** 本記事はドキュメント・公開情報をもとにした評価記事です。コード例はシミュレーションです。

## 3行要約

- AIエージェントの出力評価（Evals）における、正解データ（Ground Truth）の作成と更新を自動化するツール。
- プロンプトやモデルを変更するたびに評価セットが陳腐化する「評価のメンテナンス地獄」をLLM-as-a-Judgeの仕組みで解決する。
- 複雑な自律型エージェントを本番運用するチームには必須だが、単純なチャットボット開発者には機能過多。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">大量の評価ログとコードを並べて比較するAI開発には4K広視野角モニタが必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 結論から: このツールは「買い」か

結論から言うと、複数のツールを使い分ける「AIエージェント」を本番環境で運用し、頻繁にアップデートを行うエンジニアにとっては「買い」なツールです。★評価は 4.2 / 5.0。

これまでの評価手法は、一度テストケースを作っても、LLMのモデルをGPT-4oからClaude 3.5 Sonnetに変えるだけで、期待される出力形式が微妙に変わり、テストが誤判定（False Positive）を起こすことが多々ありました。Evals by Agnost AIは、評価指標自体を動的に適応させる「Self-maintaining（自己メンテナンス）」を掲げており、評価セットの修正に追われる時間を80%以上削減できる可能性があります。ただし、設定の初期コストと、評価自体にLLMのAPIコストがかかる点は理解しておく必要があります。

## このツールが解決する問題

AI開発における最大のボトルネックは「改善したつもりが、別の場所でデグレ（品質低下）が起きる」ことに気づけない点です。従来のSIer的な開発なら、入力と出力が1対1で決まるため、単体テストを書くのは容易でした。しかし、AIエージェントの場合、出力は非決定的（毎回変わる）であり、正解が一つではないため、従来のテスト手法が通用しません。

これまでは「Promptfoo」や「OpenAI Evals」を使って、人間が手動で「期待される回答」を数百件用意していました。しかし、開発が進みエージェントの機能が増えるたびに、この数百件のテストケースを手動で更新するのは苦行でしかありません。結果として「評価が面倒だから、なんとなく動いているから良しとする」という、実務では許されない妥協が生まれます。

Evals by Agnost AIは、この「評価セットの鮮度維持」を自動化します。エージェントのトレースデータから学習し、評価基準を自動でアップデートする仕組みを提供することで、エンジニアがコードとプロンプトの改善だけに集中できる環境を作ってくれます。

## 実際の使い方

### インストール

Python環境（3.9以上推奨）で、SDKをインストールします。

```bash
pip install agnost
```

Agnost AIはクラウドプラットフォームとしての側面が強いため、事前にダッシュボードでAPIキーを発行しておく必要があります。

### 基本的な使用例

エージェントの出力を評価するための基本的なスクリプトは以下のようになります。ここでは、ユーザーの質問に対してエージェントが「正確に答えたか」と「トーンが適切か」を評価する例を想定します。

```python
from agnost import Agnost
from agnost.evals import EvalClient, Metric

# クライアントの初期化
client = EvalClient(api_key="your_agnost_api_key")

# 評価対象のエージェント実行（擬似的な関数）
def my_agent(query):
    # ここにLangChainや独自の実装が入る
    return "富士山の高さは3776メートルです。"

# 評価の実行
query = "富士山の高さを教えて"
response = my_agent(query)

result = client.evaluate(
    input=query,
    output=response,
    metrics=[
        Metric.ACCURACY,
        Metric.TONE_CONSISTENCY
    ],
    context="日本の地理に関する質問です。"
)

print(f"スコア: {result.score}") # 0.0 ~ 1.0 で返却
print(f"理由: {result.reasoning}") # なぜそのスコアになったかの言語化
```

### 応用: 実務で使うなら

実務では、CI/CDパイプライン（GitHub Actionsなど）に組み込み、デプロイ前に「過去の成功ケースと現在の出力に乖離がないか」をチェックします。Agnostの強みは、一度定義した評価基準が、実行データに基づいて「自己更新」される点にあります。

```python
# 評価セット（Dataset）への追加と自動学習
dataset = client.get_dataset("customer_support_eval")

# 新しい実行結果をデータセットにフィードバック
# これにより、次回以降の評価基準が洗練される
dataset.add_feedback(
    input="予約をキャンセルしたい",
    output="承知いたしました。予約番号を教えていただけますか？",
    label="correct",
    metadata={"model": "gpt-4o"}
)

# 評価基準の自動メンテナンス（バックグラウンドで処理される）
dataset.sync_metrics()
```

このように、本番での良好なレスポンスをそのまま評価セットに取り込むことで、常に「最新の正解」に基づいたテストが可能になります。

## 強みと弱み

**強み:**
- 評価セットのメンテナンス自動化: 人間がCSVファイルをポチポチ更新する必要がなくなります。
- 根拠（Reasoning）の可視化: 単に「不合格」とするだけでなく、なぜダメだったのかをLLMが詳細に解説してくれるため、プロンプト修正の指針が明確になります。
- 既存フレームワークとの親和性: LangChainやLlamaIndexのトレースデータをインポートしやすく、既存プロジェクトへの導入がスムーズです。

**弱み:**
- APIコストの増大: 評価自体にLLM（GPT-4等）を使用するため、テストを回すたびに費用が発生します。100件のテストで数ドル飛ぶことも珍しくありません。
- 日本語への最適化不足: UIやドキュメントは完全に英語です。日本語のニュアンス評価も可能ですが、評価プロンプト自体が英語ベースのため、日本語特有の敬語表現などの評価には工夫が必要です。
- 依存性の懸念: Agnost AIのプラットフォームに評価データを預けることになるため、ベンダーロックインを気にする企業にはハードルが高いかもしれません。

## 代替ツールとの比較

| 項目 | Evals by Agnost AI | Promptfoo | LangSmith (LangChain) |
|------|-------------|-------|-------|
| 主な用途 | エージェントの評価自動化 | プロンプト比較・テスト | トレース・監視・評価 |
| メンテナンス | 自己メンテナンス機能あり | 手動管理が中心 | 半自動（手動の割合高） |
| 実行環境 | クラウド/SDK | ローカルCLI中心 | クラウド/SDK |
| 導入コスト | 中（SDK連携が必要） | 低（YAML形式で即開始） | 高（フルスタック連携） |

Promptfooは「ローカルでサクッとプロンプトを比較したい」時には最強ですが、エージェントの継続的な評価には向きません。一方でLangSmithは多機能すぎて、評価機能だけを使いたい場合には重すぎます。Agnost AIはその中間、特に「評価の自動更新」に特化したポジションです。

## 料金・必要スペック・導入前の注意点

Agnost AIは基本的にSaaSモデルです。無料枠（Free Tier）も用意されていますが、実務で使うなら月額$50〜の有料プランが現実的でしょう。

必要スペックについては、評価自体はクラウド側で行われるため、開発機の性能は問いません。ただし、大量の評価ログを確認したり、複数のエージェント実行結果を並べて比較したりするため、解像度の高いモニターは必須です。私は27インチ4Kモニター（DELL U2723QEなど）を縦横2枚構成にして、コードと評価結果を同時に眺めています。

商用利用については可能ですが、機密情報をLLMに送ることになるため、データプライバシーポリシーの確認は必須です。エンタープライズ向けの「自社VPC内デプロイ」オプションがあるかどうかが、大規模導入の分かれ目になります。

## 私の評価

私はこのツールを「RAG（検索拡張生成）を超える、複雑な自律型エージェントの開発」において採用すべきだと考えます。

単純なFAQボットなら、Promptfooで十分です。しかし、ユーザーの入力に応じてツールを使い分け、複数のステップを踏むエージェントの場合、どこで失敗したかの特定と、その評価基準の策定は人間には不可能です。Agnost AIが提供する「評価の自動メンテナンス」は、エンジニアを「テストケースの更新」という低付加価値な作業から解放してくれます。

ただし、まだ若いサービスであるため、APIの破壊的変更やドキュメントの不備は覚悟しておくべきです。Python 3.10以降のモダンな環境で、新しい技術を積極的に取り入れるチームに向いています。

## よくある質問

### Q1: 日本語の出力も正しく評価できますか？

はい、可能です。ただし、評価基準（Metrics）の定義を記述する際に「Answer in Japanese」といった指示を明確に含める必要があります。LLM-as-a-Judgeの特性上、日本語のニュアンス評価もかなり精度高く行えます。

### Q2: 評価にかかるコストを抑える方法はありますか？

評価に使用するモデルをGPT-4oから、GPT-4o-miniやClaude 3 Haikuなどの軽量モデルに切り替える設定が可能です。開発初期のラフな評価は軽量モデルで行い、リリース前の最終チェックだけ高性能モデルを使う運用が賢明です。

### Q3: 既存のCI/CD（GitHub Actions）と連携できますか？

可能です。AgnostのSDKはPythonで動作するため、GitHub Actionsのステップ内で評価スクリプトを実行し、スコアが閾値を下回った場合にビルドをエラーにするといった連携が標準的に行えます。

---

## あわせて読みたい

- [NVIDIA SkillEvaluatorでAIエージェント開発を加速するおすすめGPUと開発環境の選び方](/posts/2026-11-15-nvidia-skillevaluator-ai-agent-gpu-guide/)
- [PandaProbe AIエージェント評価プラットフォームの使い方と実務での活用レビュー](/posts/2026-05-03-pandaprobe-ai-agent-evaluation-review/)
- [Macのプライバシーを守り抜く「AI Dictation by Snaply」の実力を暴く](/posts/2026-01-15-854daf8d/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "日本語の出力も正しく評価できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、可能です。ただし、評価基準（Metrics）の定義を記述する際に「Answer in Japanese」といった指示を明確に含める必要があります。LLM-as-a-Judgeの特性上、日本語のニュアンス評価もかなり精度高く行えます。"
      }
    },
    {
      "@type": "Question",
      "name": "評価にかかるコストを抑える方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "評価に使用するモデルをGPT-4oから、GPT-4o-miniやClaude 3 Haikuなどの軽量モデルに切り替える設定が可能です。開発初期のラフな評価は軽量モデルで行い、リリース前の最終チェックだけ高性能モデルを使う運用が賢明です。"
      }
    },
    {
      "@type": "Question",
      "name": "既存のCI/CD（GitHub Actions）と連携できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。AgnostのSDKはPythonで動作するため、GitHub Actionsのステップ内で評価スクリプトを実行し、スコアが閾値を下回った場合にビルドをエラーにするといった連携が標準的に行えます。 ---"
      }
    }
  ]
}
</script>
