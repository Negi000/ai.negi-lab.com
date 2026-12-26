---
title: "Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド"
date: 2026-12-26T00:00:00+09:00
slug: "claude-code-cursor-hybrid-workflow-guide"
cover:
  image: "/images/posts/2026-12-26-claude-code-cursor-hybrid-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用"
  - "AIコーディング"
  - "Anthropic API"
  - "Python 自動化"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

- Open-Meteo APIを使用して、特定の都市の7日間の気温変化を取得し、グラフ画像を自動生成して保存するPythonツールを構築します。
- Claude Codeで「プロジェクトの雛形作成と環境構築」を行い、Cursorで「コードの微調整とUIの最適化」を行うハイブリッド開発手法をマスターできます。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIツールとCursorの同時稼働には32GB以上のメモリが快適</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%252032GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%252032GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%2032GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識：ターミナルの基本的な操作（cd, lsなど）ができること、Pythonがインストールされていること。
必要なもの：Anthropic APIキー、Cursor（Proプラン推奨）、Node.js（Claude Code用）。

## 先に確認するスペック・料金

AIコーディングを本気で行うなら、ツール選びと予算管理が最初の関門です。
Claude CodeはAnthropicのAPIを直接叩くため、従量課金制です。
今回のプロジェクト程度であれば数ドルの消費で済みますが、大規模なリファクタリングを投げると1回で数百円飛ぶこともあります。

一方、Cursorは月額$20のProプランを使うことで、Claude 3.5 Sonnetを実質使い放題（高速枠制限あり）で利用できます。
「指示出しと実行」はClaude Code、「コードの閲覧と微細な修正」はCursorという役割分担にすることで、APIコストを抑えつつ開発速度を最大化できます。
ハードウェアについては、VS CodeベースのCursorが動けば問題ありませんが、メモリは最低16GB、できれば32GB以上を推奨します。
私はMacBook Pro（M3 Max / 64GB）とRTX 4090搭載の自作PCを使い分けていますが、AIの推論自体はクラウド側で行われるため、ローカルLLMを動かさない限りGPU性能は必須ではありません。

## なぜこの方法を選ぶのか

Cursor単体でも開発は完結しますが、ターミナル操作やライブラリのインストール、テスト実行のループにおいて、どうしても「人間がコマンドをコピーして貼り付ける」という無駄が発生します。
Claude CodeはターミナルそのものがAI化したツールであり、ファイル作成、パッケージ管理、実行、デバッグまでをシームレスに行えます。

しかし、Claude Codeには「コード全体を俯瞰して微調整する」というGUI的な視認性が欠けています。
そこで、Claude Codeを「現場監督（実行役）」として使い、Cursorを「設計士（監修役）」として使うのがベストです。
この併用により、環境構築でハマる時間をゼロにしつつ、最終的なコード品質を自分の目でしっかり担保できる環境が整います。

## Step 1: 環境を整える

まずはClaude Codeをインストールします。これはNode.js環境で動作するCLIツールです。

```bash
# Claude Codeのインストール
npm install -g @anthropic-ai/claude-code

# インストールの確認
claude --version
```

`npm install -g` を使うのは、システムのどこからでも `claude` コマンドを呼び出せるようにするためです。
Node.jsはバージョン18以上が必要ですので、古い環境の方は `node -v` で確認してください。
次に、プロジェクト用のディレクトリを作成し、そこへ移動します。

```bash
mkdir weather-ai-tool
cd weather-ai-tool
```

⚠️ **落とし穴:** macOSで `npm install -g` を実行する際、権限エラー（EACCES）が出ることがあります。その場合は `sudo` をつけるのではなく、`nvm`（Node Version Manager）を使用してユーザー権限内にNodeをインストールする設定にしてください。システムディレクトリを汚すと、後のツール連携でトラブルの元になります。

## Step 2: 基本の設定

Claude Codeを起動し、初期設定を行います。

```bash
claude
```

初回起動時にAnthropicの認証を求められます。
ブラウザが開くので、ログインして認証コードを入力してください。

次に、プロジェクトのPython環境を構築させます。
Claude Codeのプロンプト（ターミナル内の入力欄）で以下のように指示します。

「Pythonの仮想環境を作成し、requests, pandas, matplotlibをインストールしてください。また、プロジェクトの構成を管理するためのrequirements.txtも作成してください。」

Claude Codeは自動的に `python -m venv .venv` を実行し、ライブラリをインストールします。
自分ですることは、Claude Codeが提示したコマンドの実行を許可（yキーを押す）するだけです。

なぜ仮想環境を作るのか。それは、グローバルなPython環境にライブラリを詰め込むと、将来別のプロジェクトを作った際、依存関係の衝突（バージョンの不整合）で頭を抱えることになるからです。
実務経験上、この「環境の切り分け」を怠るエンジニアは必ずどこかで詰まります。

## Step 3: 動かしてみる

骨組みとなるコードをClaude Codeに生成させます。

```text
# Claude Codeへのプロンプト例
Open-Meteo APIを使って、東京の今後7日間の最高気温を取得し、
その推移を折れ線グラフ（PNG形式）として保存するPythonスクリプト `main.py` を作成してください。
APIキーは不要なエンドポイントを使用してください。
```

### 期待される出力

Claude Codeはファイルの作成、コードの書き込みを自動で行います。
以下のような `main.py` が生成されるはずです。

```python
import requests
import pandas as pd
import matplotlib.pyplot as plt
from datetime import datetime

def get_weather_data():
    # 東京の緯度・経度
    url = "https://api.open-meteo.com/v1/forecast?latitude=35.6895&longitude=139.6917&daily=temperature_2m_max&timezone=Asia%2FTokyo"
    response = requests.get(url)
    data = response.json()

    dates = data['daily']['time']
    temps = data['daily']['temperature_2m_max']

    return pd.DataFrame({'date': dates, 'temp_max': temps})

def save_plot(df):
    plt.figure(figsize=(10, 5))
    plt.plot(df['date'], df['temp_max'], marker='o', linestyle='-', color='b')
    plt.title('7-Day Temperature Forecast for Tokyo')
    plt.xlabel('Date')
    plt.ylabel('Max Temperature (°C)')
    plt.grid(True)
    plt.xticks(rotation=45)
    plt.tight_layout()
    plt.savefig('weather_forecast.png')
    print("Graph saved as weather_forecast.png")

if __name__ == "__main__":
    df = get_weather_data()
    print(df)
    save_plot(df)
```

この時点で、Claude Code内で `python main.py` を実行するように指示してください。
ファイルが正しく生成され、カレントディレクトリに `weather_forecast.png` が出現すれば成功です。

## Step 4: 実用レベルにする

ここからがCursorの出番です。
ターミナルを一度終了（exit）し、作成したディレクトリをCursorで開きます。

```bash
code . # Cursorをコマンドラインから開く設定にしている場合
```

なぜここでCursorに切り替えるのか。
それは、グラフの見た目やコードのリファクタリングは、実際にコード全体を見渡しながら行う方が直感的だからです。
Cursorの「Composer（Cmd+I）」を開き、以下の修正を依頼します。

「グラフの日本語対応をしてください。また、エラーハンドリング（API取得失敗時のリトライ等）を追加し、ログ出力を標準ライブラリのloggingを使って詳細に出すようにリファクタリングしてください。」

このとき、Cursorはファイル全体を読み取り、差分（Diff）を表示してくれます。
Claude Codeは「破壊的な変更」も一気に行いますが、Cursorは「どこが変わるのか」を視覚的に確認してから適用（Accept）できるため、意図しないバグの混入を防げます。

実務レベルのコードにするためのポイントは以下の3点です。
1. **日本語化**: `matplotlib` はデフォルトで日本語が化けます。`japanize-matplotlib` などのライブラリを追加するよう指示します。
2. **ログ出力**: `print` ではなく `logging.info` や `logging.error` を使うことで、本番運用時のデバッグが容易になります。
3. **設定の分離**: 都市の緯度経度をハードコードせず、設定ファイル（config.yaml）や環境変数から読み込むように変更します。

これらをCursor上で対話しながら修正していくことで、単なる「動くスクリプト」から「仕事で使えるツール」に昇華させることができます。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `claude: command not found` | Node.jsのパスが通っていない | `npm bin -g` でパスを確認し、`.zshrc`等に追加する |
| API Error 401 | AnthropicのAPIキーが無効 | `claude config` でキーを再設定する。残高不足も確認 |
| グラフの文字化け | 日本語フォントが未設定 | `pip install japanize-matplotlib` を実行し、コード内でimportする |
| 依存関係の競合 | 仮想環境外でinstallした | `.venv` がアクティブであることを確認し、`pip install` をやり直す |

## 次のステップ

この環境が構築できたら、次は「定時実行」と「通知機能」を追加してみてください。
例えば、毎朝7時にこのスクリプトを自動実行し、生成されたグラフをSlackやLINEに送信する機能です。

具体的な拡張案：
1. **GitHub Actionsとの連携**: サーバーレスで定期実行させる。
2. **Slack Bot化**: Slackから都市名を入力すると、その場所のグラフを返す。
3. **データの蓄積**: SQLiteにデータを保存し、過去1ヶ月の推移を見られるようにする。

これらの拡張を行う際も、「Claude Codeで新しいライブラリ（slack_sdkなど）の導入と初期実装を行い、Cursorで複雑なロジックを磨き上げる」という流れを意識してください。
この使い分けができるようになると、AIなしの時代には3日かかっていた開発が、わずか1時間で終わるようになります。
「AIに使われる」のではなく、AIを「適材適所で使い分ける」のが、これからのエンジニアの生存戦略です。

## よくある質問

### Q1: Claude CodeはVS Codeの拡張機能（ClineやAider）と何が違うのですか？

Claude CodeはAnthropic公式のツールであり、ターミナル操作に特化しています。公式ならではの「Context管理」の精度が高く、シェルコマンドの実行許可プロセスが非常にスムーズです。VS Code拡張機能よりも、よりOSに近いレイヤーでの操作に長けています。

### Q2: API代が怖いです。節約する方法はありますか？

Claude Codeでは `/compact` コマンドを使って定期的にコンテキストを整理してください。また、コードの書き換えを何度も行わせるのではなく、一度Cursorで自分でコードを確認し、明らかなミスは手動で直してから、次の指示を出すのが最も安上がりです。

### Q3: Python以外の言語でもこの手法は使えますか？

もちろんです。TypeScriptやGoなど、コンパイルが必要な言語こそClaude Codeの真価が発揮されます。ビルドエラーの内容をAIがそのまま読み取り、即座に修正コマンドを発行してくれるからです。Cursorとの役割分担はどの言語でも共通して有効です。

---

## あわせて読みたい

- [Claude CodeとCursorを併用した最強AIコーディング環境構築ガイド](/posts/2026-10-30-claude-code-cursor-setup-guide-2025/)
- [Claude CodeとCursorの旧稿（重複下書き）](/posts/2026-11-09-claude-code-cursor-ai-coding-setup-guide/)
- [Claude CodeとCursorを併用して開発効率を最大化するAIコーディング環境構築ガイド](/posts/2026-07-04-claude-code-cursor-hybrid-workflow-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Claude CodeはVS Codeの拡張機能（ClineやAider）と何が違うのですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude CodeはAnthropic公式のツールであり、ターミナル操作に特化しています。公式ならではの「Context管理」の精度が高く、シェルコマンドの実行許可プロセスが非常にスムーズです。VS Code拡張機能よりも、よりOSに近いレイヤーでの操作に長けています。"
      }
    },
    {
      "@type": "Question",
      "name": "API代が怖いです。節約する方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Claude Codeでは /compact コマンドを使って定期的にコンテキストを整理してください。また、コードの書き換えを何度も行わせるのではなく、一度Cursorで自分でコードを確認し、明らかなミスは手動で直してから、次の指示を出すのが最も安上がりです。"
      }
    },
    {
      "@type": "Question",
      "name": "Python以外の言語でもこの手法は使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "もちろんです。TypeScriptやGoなど、コンパイルが必要な言語こそClaude Codeの真価が発揮されます。ビルドエラーの内容をAIがそのまま読み取り、即座に修正コマンドを発行してくれるからです。Cursorとの役割分担はどの言語でも共通して有効です。 ---"
      }
    }
  ]
}
</script>
