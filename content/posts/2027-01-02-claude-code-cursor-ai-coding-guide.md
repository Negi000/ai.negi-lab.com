---
title: "Claude CodeとCursorの併用で開発効率を最大化する環境構築"
date: 2027-01-02T00:00:00+09:00
slug: "claude-code-cursor-ai-coding-guide"
cover:
  image: "/images/posts/2027-01-02-claude-code-cursor-ai-coding-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AIコーディング"
  - "Anthropic API 設定"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

Open-Meteo APIと連携し、現在地の気温から「今日着るべき服」を提案するPythonツールを作成します。
Cursorで全体のディレクトリ構造とUIの骨組みを作り、Claude Code（CLI）でロジックの実装とテスト、デバッグを完結させるフローを体験します。

- 前提知識: Pythonの基本的な読み書きができる、ターミナルの基本操作ができる。
- 必要なもの: Anthropic APIキー、Cursor（有料プラン推奨）、Node.js（v18以上）。

## 先に確認するスペック・料金

この環境を構築する前に、APIコストとハードウェアについて整理しておきます。
Claude CodeはAnthropicのAPIを直接叩くため、月額サブスクリプションのCursorとは別で費用が発生します。
実務で毎日ガッツリ使う場合、Claude 3.5 SonnetのAPI消費量だけで月に$50〜$100程度は見ておくべきです。

APIの利用には「Tier 2（累計$50以上の入金）」以上が推奨されます。
Tier 1でも動きますが、レートリミット（1分あたりのリクエスト制限）が厳しく、Claude Codeが途中で止まるストレスに耐えられなくなるはずです。
私は仕事で使うため、常にTier 4まで上げてバースト耐性を確保しています。

PCスペックについては、Claude Code自体はクラウドで動作するため高負荷ではありません。
しかし、Cursorとブラウザ、Dockerなどを同時に立ち上げるため、メモリは最低でも32GB、できれば64GBあると快適です。
私は自宅のRTX 4090搭載マシンでローカルLLMを動かしつつ、このクラウド環境を併用していますが、APIのレスポンス速度を考えるとM2/M3 MaxのMacBook Proも非常に相性が良いです。

## なぜこの方法を選ぶのか

巷には「Cursorだけで十分」「ClineがあればClaude Codeはいらない」という声もありますが、私は併用がベストだと断言します。
Cursorは「ファイル全体を見渡しながらのUI構築」に優れており、コードの視覚的な把握に向いています。
一方で、新しく登場したClaude Codeは「ターミナル操作の権限」が桁違いに強く、テストの実行、エラーログの解析、git操作の完結力でCursorを圧倒しています。

Cursorで大きな設計図を書き、Claude Codeという「最強の実行役」に泥臭いデバッグやテストを任せる。
この役割分担が、2025年現在のAIコーディングにおける最適解です。
一見二度手間に見えますが、Claude Codeに`pytestを実行して、落ちた箇所を全部直せ`と命じる快感を知ると、もうIDEのチャットには戻れません。

## Step 1: 環境を整える

まずはClaude Codeをインストールするための準備をします。
Claude CodeはNode.js環境で動作するCLIツールです。

```bash
# Node.jsがインストールされているか確認
node -v

# Claude Codeのインストール（グローバルインストール）
npm install -g @anthropic-ai/claude-code

# インストールの確認
claude --version
```

Node.jsはv18.0.0以上が必要です。
もし古いバージョンを使っている場合は、`nvm`などで最新のLTSにアップデートしてください。
次に、AnthropicのコンソールからAPIキーを取得し、環境変数に設定します。

```bash
# Mac/Linuxの場合（~/.zshrc や ~/.bashrc に追記）
export ANTHROPIC_API_KEY='your_api_key_here'

# 設定を反映
source ~/.zshrc
```

⚠️ **落とし穴:**
APIキーを設定せずに`claude`コマンドを叩くと、ブラウザ認証を求められることがあります。
しかし、プロジェクトによっては環境変数で明示的に渡さないと、スクリプト実行時の権限周りでエラーが出ることがあります。
最初から`.zshrc`等に書き込んでおくのが、結局一番トラブルが少ないです。

## Step 2: 基本の設定

今回のプロジェクト用ディレクトリを作成し、Cursorで開きます。

```bash
mkdir weather-stylist
cd weather-stylist
cursor .
```

次に、Claude Codeをプロジェクト内で初期化します。
ターミナル（Cursor内のターミナルでOK）で以下のコマンドを入力してください。

```bash
claude
```

初回起動時にいくつかの権限許可を求められます。
私はすべてのツール実行を許可する設定にしています。
「なぜか」というと、Claude Codeの真価は「ファイルを読み、書き、テストを実行し、結果を見てさらに直す」というループの自動化にあるからです。
人間が毎回「Yes」を押していては、そのメリットが半減してしまいます。

プロジェクトのルートに`.claudeconfig`を作成し、プロジェクト固有のルールを指定することも可能ですが、まずはデフォルトで進めましょう。

## Step 3: 動かしてみる

ここからが本番です。
まず、Cursorのチャット（Cmd+L）を使って、プロジェクトの骨組みとなるPythonスクリプトの「指示書」を生成させます。

**Cursorへのプロンプト例:**
> Open-Meteo APIを使って、指定した都市の現在の気温を取得する `weather_service.py` を作成して。
> 取得した気温に基づいて「半袖」「長袖」「コート」などの服装アドバイスを返すロジックも含めて。
> Pythonの `requests` ライブラリを使うこと。

Cursorがファイルを生成したら、保存します。
次に、ターミナルで動いているClaude Codeに切り替えて、以下の指示を出します。

```text
# Claude Codeのプロンプト
このプロジェクトにpytestを導入して。
weather_service.pyのロジックをテストするコードをtests/ディレクトリに作成し、実際にテストを実行して。
もしエラーが出たら、コードを修正してテストが通るまで繰り返して。
```

### 期待される出力

```text
...
[Claude] I will install pytest and create a test file.
[Claude] Running: pip install pytest
[Claude] Running: pytest tests/test_weather_service.py
[Claude] Test failed: ... (ここでエラーを検知)
[Claude] Fixing the logic in weather_service.py...
[Claude] Re-running tests...
[Claude] 2 passed in 0.05s
```

Claude Codeは、自身の書いたコードが本当に動くかどうかをターミナルで自律的に確認します。
Cursorで作った「見た目上のコード」に、Claude Codeが「動作の保証」を与える流れです。
私はこのプロセスを導入してから、実行時エラーで頭を抱える時間が激減しました。

## Step 4: 実用レベルにする

単に動くだけでなく、実務で使えるレベルにブラッシュアップします。
APIのタイムアウトやネットワークエラーへの対処、そしてCLIツールとしての使い勝手を向上させます。

具体的には、`Typer`を使ってコマンドライン引数で都市名を指定できるようにし、`Rich`で出力を美しくします。

```python
# weather_service.py の完成イメージ（Claude Codeにリファクタリングさせた結果）
import requests
from typing import Optional
import typer
from rich.console import Console

app = typer.Typer()
console = Console()

class WeatherService:
    def __init__(self):
        self.base_url = "https://api.open-meteo.com/v1/forecast"

    def get_temperature(self, lat: float, lon: float) -> Optional[float]:
        params = {
            "latitude": lat,
            "longitude": lon,
            "current_weather": True
        }
        try:
            response = requests.get(self.base_url, params=params, timeout=10)
            response.raise_for_status()
            data = response.json()
            return data["current_weather"]["temperature"]
        except requests.RequestException as e:
            console.print(f"[red]Error fetching weather: {e}[/red]")
            return None

def suggest_clothing(temp: float) -> str:
    if temp > 25:
        return "暑いです。半袖がベストです。"
    elif temp > 15:
        return "過ごしやすい気温です。長袖シャツや薄手のパーカーが良いでしょう。"
    else:
        return "寒いです。厚手のコートやジャケットが必要です。"

@app.command()
def main(city: str = "Tokyo"):
    # 本来はジオコーディングが必要だが、今回は簡易的に固定値を例示
    locations = {"Tokyo": (35.6895, 139.6917), "Osaka": (34.6937, 135.5023)}

    if city not in locations:
        console.print(f"[yellow]City {city} not supported in this demo.[/yellow]")
        return

    lat, lon = locations[city]
    service = WeatherService()
    temp = service.get_temperature(lat, lon)

    if temp is not None:
        advice = suggest_clothing(temp)
        console.print(f"[bold blue]{city}[/bold blue]の現在の気温は [bold green]{temp}°C[/bold green] です。")
        console.print(f"アドバイス: [bold]{advice}[/bold]")

if __name__ == "__main__":
    app()
```

このコードを書き換える際も、Claude Codeにこう伝えてください。
`TyperとRichを使って、weather_service.pyをプロ仕様のCLIツールにリファクタリングして。依存関係はrequirements.txtに書き出しておいて。`

自分でするのは「指示」と「最後の確認」だけ。
これがAI専門家が実践しているコーディングスタイルです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `claude: command not found` | npmのパスが通っていない | `npm bin -g`でパスを確認し、PATHに追加するか再インストールする |
| `Overloaded` (Anthropic API) | APIのレートリミット超過 | `Tier`を上げるか、少し待ってから実行。Claude Codeの`-limit`フラグを調整する |
| `Permission denied` (ファイル操作) | 実行権限の不足 | Claude Code起動時に`--dangerously-allow-all-tools`を使わず、一つずつ許可を出す（慎重派の場合） |

## 次のステップ

この記事のフローをマスターしたら、次は「MCP (Model Context Protocol)」の導入に挑戦してください。
MCPを使えば、Claude Codeが自社のデータベースやGoogleカレンダー、あるいはローカルのSlackログなどと直接連携できるようになります。

例えば、「自分のカレンダーの予定を見て、訪問先の天気を調べ、持っていくべき服をSlackでリマインドする」といったエージェントを、今回と同じフローで構築できます。
Cursorで全体のアーキテクチャを設計し、Claude Codeで各ツール（MCPサーバー）との接続テストを行う。
この一連の流れがスムーズにできるようになれば、もはや「コードを書く」という作業の定義が、キーボードを叩くことから「意図を言語化すること」に変わっていることに気づくはずです。

## よくある質問

### Q1: Cursorだけで完結させるのと何が一番違いますか？

一番の差は「ループの自律性」です。Cursorは提案をして人間が「Apply」する形式ですが、Claude Codeは「テストを回して、エラーを見て、自分で直して、またテストを回す」というサイクルを勝手に回してくれます。この「勝手に終わらせておいてくれる感」は圧倒的です。

### Q2: API代が怖いです。節約する方法はありますか？

Claude Codeを起動する際、不要な大きなファイルを`.claudeignore`に記述して、コンテキスト（読み込ませる情報量）を減らしてください。また、複雑なリファクタリング以外はCursorの小規模モデル（Claude 3.5 Haikuなど）を使い分けるのも有効です。

### Q3: 会社のプロジェクトで使うのはセキュリティ的に大丈夫ですか？

AnthropicのAPI利用規約では、API経由のデータは学習に利用されないと明記されています。ただし、Claude Codeはターミナルコマンドを勝手に実行する可能性があるため、機密情報を扱う環境では必ず実行前にコマンドを確認する設定（デフォルト設定）で運用してください。

---

### 【重要】メタデータ出力

**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">複数のAIツールとIDEを同時に爆速で動かすための最強の持ち運び環境</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252064GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2064GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [Claude CodeとCursorを併用して爆速で開発するAIコーディング環境構築ガイド](/posts/2026-12-09-claude-code-cursor-workflow-guide/)
- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-07-13-claude-code-cursor-hybrid-workflow-guide/)
- [Claude CodeとCursorを使い分けReactアプリを高速開発する方法](/posts/2026-06-25-claude-code-cursor-hybrid-workflow-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Cursorだけで完結させるのと何が一番違いますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "一番の差は「ループの自律性」です。Cursorは提案をして人間が「Apply」する形式ですが、Claude Codeは「テストを回して、エラーを見て、自分で直して、またテストを回す」というサイクルを勝手に回してくれます。この「勝手に終わらせておいてくれる感」は圧倒的です。"
      }
    },
    {
      "@type": "Question",
      "name": "API代が怖いです。節約する方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeを起動する際、不要な大きなファイルを.claudeignoreに記述して、コンテキスト（読み込ませる情報量）を減らしてください。また、複雑なリファクタリング以外はCursorの小規模モデル（Claude 3.5 Haikuなど）を使い分けるのも有効です。"
      }
    },
    {
      "@type": "Question",
      "name": "会社のプロジェクトで使うのはセキュリティ的に大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "AnthropicのAPI利用規約では、API経由のデータは学習に利用されないと明記されています。ただし、Claude Codeはターミナルコマンドを勝手に実行する可能性があるため、機密情報を扱う環境では必ず実行前にコマンドを確認する設定（デフォルト設定）で運用してください。 ---"
      }
    }
  ]
}
</script>
