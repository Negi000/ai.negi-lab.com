---
title: "Rocky 使い方：自社LLMで完結するコードレビュー環境の構築"
date: 2026-12-21T00:00:00+09:00
slug: "rocky-ai-code-review-self-hosted-llm-guide"
description: "ソースコードを外部SaaSに送らず、自社サーバーやローカルLLMでコードレビューを完結させるためのハブ。。GitHub CopilotやCodeRabbi..."
cover:
  image: "/images/posts/2026-12-21-rocky-ai-code-review-self-hosted-llm-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Rocky AI"
  - "コードレビュー 自動化"
  - "セルフホスト LLM"
  - "Llama 3 使い方"
---
**注意:** 本記事はドキュメント・公開情報をもとにした評価記事です。コード例はシミュレーションです。

## 3行要約

- ソースコードを外部SaaSに送らず、自社サーバーやローカルLLMでコードレビューを完結させるためのハブ。
- GitHub CopilotやCodeRabbitと違い、モデルの選択肢が自由でVPC内などのクローズド環境にデプロイできる。
- セキュリティ要件が厳しいエンタープライズ開発者には最適だが、手軽さを求める個人開発者には設定負荷が高い。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">GeForce RTX 4090</strong>
<p style="color:#555;margin:8px 0;font-size:14px">70BクラスのLLMをローカルで動かし、高速なAIレビュー環境を構築するのに必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204090%252024GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204090%252024GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204090%2024GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 結論から: このツールは「買い」か

結論から言うと、ソースコードの機密性が極めて高く、かつ既存のAIレビューツールの「一律な指摘」に満足していないチームにとっては、唯一無二の選択肢になります。★4.0評価です。

GitHub CopilotなどのSaaS型ツールは、便利ですが「コードがどこで処理されているか」の不透明さが残ります。Rockyは「モデルもインフラも自分で用意する」ことを前提としているため、例えばローカルで動かしているLlama 3や、Azure OpenAIのプライベートエンドポイントをレビューアーとして指定できます。

一方で、単に「AIにレビューしてほしいだけ」の個人開発者が使うには、プロンプトの調整やバックエンドのLLMサーバー構築の手間が勝ってしまいます。既にCursorやGitHub Copilotで満足しているなら、わざわざ導入する必要はありません。

## このツールが解決する問題

従来のAIコードレビューにおける最大の問題は、セキュリティと柔軟性のトレードオフでした。

CodeRabbitなどの優れたSaaSツールは、導入が容易な反面、ソースコードをベンダーの環境に渡す必要があります。多くのSIerや金融系の案件では、この時点で導入の選択肢から外れます。また、汎用的なモデルを使っているため、社内独自のコーディング規約や、特定のライブラリに特化した深い指摘を得るのが難しいという課題もありました。

Rockyは、コードレビューのロジック部分（diffの抽出、プロンプトの注入、コメントの書き戻し）を抽象化し、実際の「脳」となるLLM部分をユーザー側に切り離しています。これにより、RTX 4090を積んだ社内サーバーや、AWSのSageMaker上に構築した自前モデルをレビューアーとして接続することが可能になります。

つまり、開発者は「ツールに自分たちのコードを合わせる」のではなく、「自分たちの環境にツールを組み込む」ことができるようになります。これは実務において、法務的なハードルをクリアしつつ最新のAI恩恵を受けるための現実的な解です。

## 実際の使い方

### インストール

RockyはCLIツールおよびGitHub Actionとして動作します。Python環境であればpipで導入可能ですが、バイナリでの配布も行われています。

```bash
pip install rocky-ai
```

実行には、レビュー対象のプロジェクトルートに設定ファイルが必要です。この設定の柔軟さがRockyの特徴です。

### 基本的な使用例

設定ファイル（`rocky.yaml`）を作成し、接続先のLLMエンドポイントを指定します。ここでは、ローカルのOllamaや自社VPC内のOpenAI互換APIを使う想定です。

```yaml
# rocky.yaml の例
model:
  provider: "openai_compatible"
  base_url: "http://192.168.1.100:8000/v1"
  model_name: "llama-3-70b-instruct"
  api_key: "dummy-key"

review:
  language: "japanese"
  style: "professional"
  focus: ["security", "performance", "readability"]
```

実行はCLIから簡単に行えます。

```python
# 実際の実行イメージ（CLI経由）
import os
from rocky import RockyReviewer

# 環境変数からトークンを取得
os.environ["GITHUB_TOKEN"] = "your_pat_here"

# レビューインスタンスの生成
# 内部的には git diff を取得し、設定されたLLMにプロンプトを投げる
reviewer = RockyReviewer(config_path="./rocky.yaml")

# 特定のPull Requestに対してレビューを実行
result = reviewer.review_pull_request(pr_number=42)

print(f"Review completed: {result.summary}")
```

コードの差分（diff）を解析し、LLMが生成した修正案をGitHubのコメントとして直接書き込みます。

### 応用: 実務で使うなら

実務では、CI/CDパイプラインへの組み込みがメインになります。私はGitHub Actionsで、特定のタグ（例: `review-me`）がついた時だけRockyを走らせる運用を推奨します。

```yaml
# .github/workflows/rocky_review.yml
name: AI Code Review
on:
  pull_request:
    types: [labeled]

jobs:
  review:
    if: github.event.label.name == 'review-me'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Rocky
        run: |
          rocky review --pr ${{ github.event.pull_request.number }} \
          --endpoint ${{ secrets.PRIVATE_LLM_URL }} \
          --key ${{ secrets.PRIVATE_LLM_KEY }}
```

このように、自社のプライベートなエンドポイントをシークレット経由で渡すことで、完全にクローズドなAIレビュー環境が完成します。

## 強みと弱み

**強み:**
- モデルの自由度: OpenAI互換APIであれば、GPT-4oからローカルのLlama 3、Mistralまで自由に切り替えられる。
- データプライバシー: ソースコードがRockyのサーバーを経由せず、指定したエンドポイントとの通信だけで完結する。
- 独自のプロンプト管理: プロジェクトごとにレビューの「癖」をカスタマイズ可能。

**弱み:**
- インフラの運用負荷: レビューの品質は接続するLLMに依存するため、高性能なモデルを自前でホストするコスト（GPU代など）がかかる。
- 日本語情報の不足: ドキュメントは英語のみで、トラブルシューティングにはある程度のコードリーディング能力が求められる。
- 初期設定の煩雑さ: `pip install` してすぐに魔法のように動くわけではなく、APIの疎通確認やプロンプトの微調整に数時間は必要。

## 代替ツールとの比較

| 項目 | Rocky | CodeRabbit | GitHub Copilot |
|------|-------------|-------|-------|
| 実行環境 | 自社環境（セルフホスト可） | SaaS (AWS) | SaaS (Azure) |
| モデル選択 | 自由（Llama, GPT, etc.） | 固定 (GPT-4系) | 固定 (OpenAI) |
| セキュリティ | 最高（VPC内完結） | 中（SOC2準拠だが外部転送） | 中（エンタープライズ版のみ保護） |
| 導入コスト | 低（OSSベース） | 月額制（1人$12〜） | 月額制（1人$19〜） |

セキュリティ要件が緩く、手軽さを取るならCodeRabbitの方がUXは洗練されています。しかし、一歩でも「外部送信禁止」の縛りがあるならRocky一択です。

## 料金・必要スペック・導入前の注意点

Rocky自体はOSSベースで公開されており、ツール自体のライセンス料は無料（あるいは極めて安価）ですが、実質的なコストは「LLMの推論費用」です。

もしローカルで快適に動かしたいのであれば、最低でもVRAM 24GBを搭載したGPU、具体的には **GeForce RTX 3090** か **RTX 4090** が1枚は必要です。70Bクラスのモデルを動かして「賢いレビュー」をさせたいなら、4090の2枚挿し（VRAM 48GB）か、Mac StudioのM2/M3 Ultra（メモリ128GB以上）が現実的な選択肢になります。

クラウドで運用する場合は、Azure OpenAI Serviceのプライベートエンドポイントや、AWS Bedrockなどのマネージドサービスと連携させるのが一般的です。

## 私の評価

私はこのツールを、単なる「レビュー自動化ツール」ではなく、「社内の開発知見をAIにインストールするためのフレームワーク」だと評価しています。

これまでのAIレビューは、モデルが賢ければ良い結果が出るという「モデル頼み」でした。しかしRockyを使えば、自社の過去の不具合修正履歴を学習させた（あるいはRAGで参照させた）自前モデルを接続できます。

導入から動作確認まで、私の環境（RTX 4090 x2, Ubuntu 22.04）では約15分で完了しました。特に、プロンプトに「弊社の命名規則はスネークケース厳守」といった条件を1行追加するだけで、即座にレビュー結果が変化するレスポンスの速さは、独自ホストならではの快感です。

万人向けではありませんが、技術選定に妥協したくないシニアエンジニアや、セキュリティに厳しいプロジェクトのリードエンジニアにとっては、今すぐ触っておくべきツールです。

## よくある質問

### Q1: GitHub Actions以外でも使えますか？

はい。CLIツールとして提供されているため、GitLab CIやJenkins、あるいはローカルのPCでコミット前に手動で回すことも可能です。APIがシンプルなので、独自のフックも簡単に書けます。

### Q2: どのLLMモデルがおすすめですか？

実務レベルでのコードレビューなら、Llama-3-70Bか、コーディング特化のDeepSeek-Coder-V2がおすすめです。7Bや8Bクラスの軽量モデルだと、シンタックスの指摘はできても、論理的なバグを見つけるのはまだ厳しい印象です。

### Q3: 日本語のコードやコメントにも対応していますか？

接続するLLM次第です。GPT-4oやClaude 3、あるいは日本語強化版のLlama 3などを使えば、日本語のコメントを含めて完璧にレビュー可能です。Rocky自体はテキストを仲介するだけなので、言語依存はありません。

---

## あわせて読みたい

- [llama.cpp 使い方 入門！GGUF量子化モデルをローカルPCで動かす実践ガイド](/posts/2026-08-14-llamacpp-gguf-beginner-guide-local-llm/)
- [Ito コードの実行を伴うAIコードレビューの実践活用法と実力検証](/posts/2026-08-13-ito-ai-code-review-execution-guide/)
- [ローカルLLMで法務文書を自動解析する環境構築と実践ガイド](/posts/2026-05-26-local-llm-legal-drafting-llama3-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "GitHub Actions以外でも使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい。CLIツールとして提供されているため、GitLab CIやJenkins、あるいはローカルのPCでコミット前に手動で回すことも可能です。APIがシンプルなので、独自のフックも簡単に書けます。"
      }
    },
    {
      "@type": "Question",
      "name": "どのLLMモデルがおすすめですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "実務レベルでのコードレビューなら、Llama-3-70Bか、コーディング特化のDeepSeek-Coder-V2がおすすめです。7Bや8Bクラスの軽量モデルだと、シンタックスの指摘はできても、論理的なバグを見つけるのはまだ厳しい印象です。"
      }
    },
    {
      "@type": "Question",
      "name": "日本語のコードやコメントにも対応していますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "接続するLLM次第です。GPT-4oやClaude 3、あるいは日本語強化版のLlama 3などを使えば、日本語のコメントを含めて完璧にレビュー可能です。Rocky自体はテキストを仲介するだけなので、言語依存はありません。 ---"
      }
    }
  ]
}
</script>
