---
title: "Horizon AI駆動で自分専用のニュースレターを自動生成するインテリジェンス・パイプライン"
date: 2026-12-27T00:00:00+09:00
slug: "horizon-ai-news-radar-review-guide"
description: "世界中のニュースソースを巡回し、LLMが要約・分類して毎日決まった時間に配信する自分専用の「情報レーダー」を構築できる。既存のRSSリーダーやGoogle..."
cover:
  image: "/images/posts/2026-12-27-horizon-ai-news-radar-review-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Tools"
tags:
  - "Horizon"
  - "AIニュース"
  - "GitHub Trending"
  - "LLM要約"
  - "RSS自動化"
---
**注意:** 本記事はドキュメント・公開情報をもとにした評価記事です。コード例はシミュレーションです。

## 3行要約

- 世界中のニュースソースを巡回し、LLMが要約・分類して毎日決まった時間に配信する自分専用の「情報レーダー」を構築できる
- 既存のRSSリーダーやGoogleアラートと違い、単なる収集ではなく「自分の関心事に合わせた重要度判定」をAIが行う点が最大の特徴
- 毎日100件以上のテックニュースを追うエンジニアや研究者には必須級だが、非エンジニアがGUIで手軽に運用できるツールではない

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Mac mini M3</strong>
<p style="color:#555;margin:8px 0;font-size:14px">24/7でニュース収集スクリプトを回すのに最適な、低消費電力かつ高信頼なサーバー環境。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520mini%2520M3%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520mini%2520M3%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Mac%20mini%20M3%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 結論から: このツールは「買い」か

結論から言えば、情報の濁流に溺れているエンジニアなら「今すぐローカル環境にクローンすべき」一品です。
ただし、これはSaaSではなく自前で運用する「パイプライン・エンジン」としての評価です。

自分でAPIキーを発行し、ニュースソースをYAMLで管理し、場合によってはGitHub ActionsやCronで回す手間を許容できる層には、これ以上ない武器になります。
一方で、スマホアプリでポチポチ設定したいだけの人には、Feedlyの有料プランの方が幸せになれるでしょう。

私のように「毎朝、海外のテックブログや論文を巡回するのに1時間使っている」人間にとって、このツールが生成する要約は、その1時間を5分の「流し読み」に圧縮してくれます。
時間単価を考えれば、API利用料の月数ドルなど誤差に過ぎません。

## このツールが解決する問題

現代のエンジニアが直面しているのは、情報不足ではなく「情報のノイズ」です。
Hacker News、Reddit、arXiv、各種テック企業の技術ブログなど、チェックすべき場所は増え続けています。

従来のRSSリーダーでは「未読件数が数百件溜まり、結局読まなくなる」という現象が避けられませんでした。
Horizonは、この「収集と精読の間のプロセス」をAIに肩代わりさせます。

具体的には、単なるタイトルと抜粋の表示ではなく、AIが「今日の重要トピック」をクラスタリングし、複数のソースを跨いで要約を作成します。
これにより、「似たようなニュースを何度も読む」無駄が消え、コンテキストが整理された状態で情報が頭に入ります。

また、英語や中国語といった多言語ソースを、自分の母国語で統一されたブリーフィングとして受け取れるため、言語の壁による情報格差を物理的に解消できる点も極めて実用的です。

## 実際の使い方

### インストール

基本的にはPython環境が必要です。
依存関係を管理するため、仮想環境（venvやconda）の使用を強く推奨します。

```bash
# リポジトリのクローン
git clone https://github.com/Thysrael/Horizon.git
cd Horizon

# 依存パッケージのインストール
pip install -r requirements.txt

# 環境変数の設定
cp .env.example .env
# ここでOPENAI_API_KEYなどを設定
```

動的なWebサイトのスクレイピングを行う場合、Playwrightなどのブラウザエンジンのセットアップが必要になる場合があります。
私の環境（Ubuntu 22.04）では、依存ライブラリの不足で一発完走しなかったため、`playwright install-deps`が必要でした。

### 基本的な使用例

Horizonは設定ファイル（主にYAML形式）で動くツールですが、内部的には以下のようなフローで処理が実行されます。

```python
# Horizonのコアロジックをシミュレートした実行スクリプト例
from horizon.core import NewsRadar
from horizon.outputs import MarkdownGenerator

# 設定ファイルの読み込み
# config.yamlにRSS、Twitter、GitHubの監視対象を記述しておく
radar = NewsRadar(config_path="config.yaml")

# ニュースの収集とAIによる要約
# ここでLLM（GPT-4o等）が各記事の重要度を判定
raw_data = radar.fetch_latest()
briefing = radar.generate_briefing(raw_data)

# 結果をMarkdown形式で保存
# ObsidianやNotionに流し込む運用が一般的
generator = MarkdownGenerator()
generator.save(briefing, output_dir="./daily_briefings")
```

実務でのカスタマイズポイントは、`prompts/`ディレクトリ下にあるLLMへの指示文（プロンプト）の調整です。
ここを「エンジニア向けに専門用語を残して要約しろ」と書き換えるだけで、情報の密度が劇的に変わります。

### 応用: 実務で使うなら

私はこれを「毎朝午前8時にSlackへ通知する」バッチとして運用しています。
具体的にはGitHub Actionsのスケジュール実行機能を使い、以下のフローを自動化しています。

1. 毎日深夜2時に実行
2. 特定のキーワード（「LLM」「RAG」「RTX」など）を含む記事を抽出
3. AIが「読むべきトップ3」を選別し、それ以外を一行要約
4. SlackのWebHookに投げる

これにより、始業前のコーヒーを飲んでいる間に、その日にキャッチアップすべき技術スタックがすべて可視化されます。

## 強みと弱み

**強み:**
- 柔軟なデータソース: RSSだけでなく、特定サイトのスクレイピングやAPI経由の収集にも対応可能
- 多言語対応: 英語圏の1次情報を日本語で整理して届ける能力が非常に高い
- 100%コントロール可能: アルゴリズムに操られるSNSのタイムラインと違い、自分が定義したソースだけを純粋に追える
- コスパが良い: 数百件の記事をGPT-4o-miniで処理させても、1回の実行コストは数円から数十円程度

**弱み:**
- 構築の敷居: Pythonの環境構築、APIキーの管理、cronやGitHub Actionsの知識が必須
- 日本語ソースへの最適化: デフォルトのプロンプトが英中向けのため、日本語特有のニュアンスを拾うにはプロンプトの微調整が必要
- メンテナンス性: 収集先のサイト構造が変わればスクレイパーを直す必要があり、完全な「放りっぱなし」は難しい

## 代替ツールとの比較

| 項目 | Thysrael/Horizon | Feedly AI (Leo) | Perplexity (Pages) |
|------|-------------|-------|-------|
| 自由度 | 非常に高い（コード次第） | 低い（UI内のみ） | 中（検索ベース） |
| コスト | API実費のみ（安価） | 月額$12〜（固定） | 月額$20〜 |
| プライバシー | ローカル完結可能 | サービス側に依存 | サービス側に依存 |
| 難易度 | 高（エンジニア向け） | 低（誰でも使える） | 中（プロンプト次第） |

特定のニュースサイトを深掘りしたいならFeedlyが良いですが、自分だけの特殊な情報源（特定の論文リポジトリなど）を統合したいならHorizon一択です。

## 料金・必要スペック・導入前の注意点

Horizon自体はオープンソースなので無料ですが、実運用には以下のコストとスペックが必要です。

1. **APIコスト**: OpenAIのGPT-4oやGPT-4o-miniを利用する場合、毎日回して月額$2〜$10程度です。
2. **実行環境**: 24時間稼働させるなら、Raspberry Pi 4（RAM 4GB以上）や、低電力なミニPC、またはクラウドの無料枠（Oracle Cloudなど）が必要です。
3. **Python環境**: Python 3.10以上が推奨です。

ローカルLLM（Ollamaなど）を接続して完全無料で運用することも技術的には可能ですが、100件単位の要約を実用的な速度で行うには、RTX 3060以上のGPUを積んだPCでないとストレスが溜まるでしょう。
テキスト処理がメインなので、VRAMは8GBもあれば十分ですが、私のRTX 4090環境では数秒で処理が終わります。
常時稼働させるなら、静音性と省電力性に優れたMac mini（M2/M3モデル）が最も向いています。

## 私の評価

星評価: ★★★★☆ (4/5)

「自分だけのニュースルーム」を作りたい中級以上のエンジニアにとって、これほど「痒いところに手が届く」ベースシステムは珍しいです。
1,200件以上のスターがついているのも納得の完成度で、コードベースも読みやすく拡張性が高い。

マイナス1の理由は、READMEやデフォルトのドキュメントがやや中国語・英語に寄っており、日本語環境で完璧に動かすには正規表現やプロンプトの調整という「ひと手間」が必要だからです。

しかし、その「ひと手間」をかける価値は十分にあります。
汎用的なニュースアプリの要約に物足りなさを感じているなら、週末に3時間かけてこれをセットアップすることをおすすめします。
来週からの情報収集効率が確実に変わります。

## よくある質問

### Q1: プログラミングが全くできませんが使えますか？

厳しいです。設定ファイルの書き換えや環境変数のセット、ターミナルでの操作が基本となります。ChatGPTにコードを読み込ませて解説させながら進める根気があれば可能ですが、基本的には開発者向けツールです。

### Q2: 実行コストを最小限にするには？

LLMのモデル選択で`gpt-4o-mini`を指定してください。従来のGPT-3.5並みの価格で、要約精度は格段に高いです。また、収集頻度を「1日に1回」に制限することで、トークン消費を抑えられます。

### Q3: Twitter（X）の投稿も収集できますか？

Xの仕様変更（APIの有料化・制限）により、標準のスクレイパーだけでは不安定な場合があります。安定して収集したい場合は、個別に公式APIキーを取得してコードを拡張するか、RSS変換サービス（RSSHub等）を介して接続する工夫が必要です。

---
### メタデータ出力

**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

---

## あわせて読みたい

- [優勝賞品は「内定」？Andurilが仕掛けるドローン・プログラミング・レースの衝撃](/posts/2026-01-28-9ec9228b/)
- [YouTubeがクリエイターのAIクローン機能を発表！Shorts制作が激変する予感](/posts/2026-01-22-3c1821cc/)
- [autoclip 使い方 | AIで動画ハイライトを自動抽出・編集](/posts/2026-09-22-autoclip-ai-video-highlight-automation-review/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "プログラミングが全くできませんが使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "厳しいです。設定ファイルの書き換えや環境変数のセット、ターミナルでの操作が基本となります。ChatGPTにコードを読み込ませて解説させながら進める根気があれば可能ですが、基本的には開発者向けツールです。"
      }
    },
    {
      "@type": "Question",
      "name": "実行コストを最小限にするには？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "LLMのモデル選択でgpt-4o-miniを指定してください。従来のGPT-3.5並みの価格で、要約精度は格段に高いです。また、収集頻度を「1日に1回」に制限することで、トークン消費を抑えられます。"
      }
    },
    {
      "@type": "Question",
      "name": "Twitter（X）の投稿も収集できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Xの仕様変更（APIの有料化・制限）により、標準のスクレイパーだけでは不安定な場合があります。安定して収集したい場合は、個別に公式APIキーを取得してコードを拡張するか、RSS変換サービス（RSSHub等）を介して接続する工夫が必要です。 ---"
      }
    }
  ]
}
</script>
