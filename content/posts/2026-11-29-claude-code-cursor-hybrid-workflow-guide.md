---
title: "Claude CodeとCursorを使い分ける最強のAIコーディング環境構築"
date: 2026-11-29T00:00:00+09:00
slug: "claude-code-cursor-hybrid-workflow-guide"
draft: true
cover:
  image: "/images/posts/2026-11-29-claude-code-cursor-hybrid-workflow-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 連携"
  - "AIエージェント コーディング"
  - "Python 自動化"
---
**所要時間:** 約45分 | **難易度:** ★★★★☆

## この記事で作るもの

- 指定したディレクトリにあるCSVファイルを監視し、Claude 3.5 Sonnetを使ってデータの異常検知とビジネス示唆をまとめたMarkdownレポートを自動生成するPythonツールを作成します。
- 開発プロセスの中で、Cursorによるコード編集と、Claude Codeによるエージェント実行をどう使い分けるかの実務プラクティスを体感してもらいます。
- 前提知識として、Pythonの基本的な文法と、ターミナルでのコマンド操作（cd, pip等）ができることを想定しています。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">MacBook Pro M3 Max</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIコーディングツールを複数立ち上げても動作が極めて安定するため</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252032GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMacBook%2520Pro%2520M3%2520Max%252032GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=MacBook%20Pro%20M3%20Max%2032GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

AIコーディングを本気で行うなら、ツールへの投資は必須です。
私が現在メインで使っている環境と、最低限必要なコストを整理しました。

1. **Anthropic APIキー (Tier 2以上推奨)**
   Claude Codeを利用するにはAPIキーが必要です。
   無料枠ではすぐにレートリミットに達するため、$50以上のデポジット実績があるTier 2以上のワークスペースを推奨します。

2. **Cursor Proプラン ($20/month)**
   無料版のClaude 3.5 Sonnet利用枠は少なすぎます。
   エンジニアの時給を考えれば、月額3,000円弱の投資は数時間で回収できる計算です。

3. **PCスペック (メモリ16GB以上推奨)**
   VS CodeベースのCursorと、バックグラウンドで動くClaude Code、さらにはブラウザで複数のドキュメントを開くと、8GBではスワップが発生して思考のノイズになります。
   私はMac Studio（M2 Ultra / 128GB）と自作PC（RTX 4090 x2 / 64GB）を使い分けていますが、APIベースの開発ならMacBook Airの16GBモデルでも十分戦えます。

## なぜこの方法を選ぶのか

現在、AIコーディングツールは「Cursor一強」のように見えますが、実際に複雑なリファクタリングや環境構築を伴うタスクを行うと、CursorのComposer機能（複数ファイル編集）でも限界を感じることがあります。
特に、テストを実行してエラーが出たら修正し、再度テストを回すという「ループ処理」をAIに丸投げしたい場合、Cursorでは人間が「実行ボタン」を押す手間が残ります。

ここでClaude Codeを導入します。
Claude Codeはターミナル上で動作するエージェントであり、ファイルの読み書きだけでなく、シェルコマンドの実行権限を持ちます。
「テストが通るまで自分で考えて修正して」という指示を、文字通り自律的に完結させられるのが最大のメリットです。
Cursorを「設計とUIの微調整」に使い、Claude Codeを「泥臭いデバッグと自動テスト」に使うのが、現時点での私の結論です。

## Step 1: 環境を整える

まずはClaude Codeをインストールし、Cursorからターミナルを操作できる状態にします。

```bash
# Claude Codeのインストール（Node.js 18以上が必要です）
npm install -g @anthropic-ai/claude-code

# バージョン確認
claude -v

# 認証（ブラウザが立ち上がります）
claude auth
```

Claude Codeは現在、プレビュー版として公開されています。
従来のCLIツールと異なり、`claude`コマンド一発で対話型のエージェントが起動し、その場でカレントディレクトリの全ファイルをインデックスし始めます。

⚠️ **落とし穴:**
MacユーザーでHomebrewを使ってNode.jsをインストールしている場合、権限エラー（EACCES）が出ることがあります。その場合は`sudo`を避けるため、`nvm`（Node Version Manager）を使用してユーザーローカルにNode環境を構築し直すのが、環境を汚さないコツです。

## Step 2: 基本の設定

今回のプロジェクト用ディレクトリを作成し、必要なライブラリをインストールします。
Cursorで新しいウィンドウを開き、プロジェクトフォルダを作成してください。

```bash
mkdir ai-reporter && cd ai-reporter
python -m venv venv
source venv/bin/activate  # Windowsの場合は venv\Scripts\activate
pip install pandas anthropic python-dotenv
```

次に、APIキーを管理するための`.env`ファイルを作成します。
これはCursorのサイドバーから手動で作るのが速いです。

```text
ANTHROPIC_API_KEY=sk-ant-xxxx...（あなたのAPIキー）
```

⚠️ **落とし穴:**
`.gitignore`に`.env`を追加するのを忘れないでください。
Claude Codeに「gitの初期化をして」と頼むと、気を利かせてコミットまでしてくれますが、`.env`が含まれているとAPIキーが流出します。
私は一度、テスト用のリポジトリでこれをやらかし、数分で$50溶かしたことがあります。

## Step 3: 動かしてみる

まずは最小限のスクリプトをCursorで書きます。
`main.py`を作成し、以下のコードを貼り付けてください。
ここでは「CSVを読み込んでプロンプトに流す」という骨組みだけを作ります。

```python
import os
import pandas as pd
from anthropic import Anthropic
from dotenv import load_dotenv

# 環境変数の読み込み
load_dotenv()

def analyze_csv(file_path):
    client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))

    # CSVの読み込み（サンプルとして先頭5行のみ）
    df = pd.read_csv(file_path)
    csv_data = df.head(10).to_csv(index=False)

    prompt = f"以下のCSVデータを分析し、重要なトピックを3つ挙げてください。\n\n{csv_data}"

    # Claude 3.5 Sonnetを呼び出し
    response = client.messages.create(
        model="claude-3-5-sonnet-20241022",
        max_tokens=1000,
        messages=[
            {"role": "user", "content": prompt}
        ]
    )

    return response.content[0].text

if __name__ == "__main__":
    # テスト用のダミーデータ作成
    test_data = "date,sales,product\n2023-10-01,100,Apple\n2023-10-01,150,Banana"
    with open("test.csv", "w") as f:
        f.write(test_data)

    print(analyze_csv("test.csv"))
```

### 期待される出力

```
1. 売上の概要：2023-10-01における合計売上は250です。
2. 商品構成：AppleとBananaの2種類が販売されています。
3. パフォーマンス：Bananaの売上がAppleを上回っています。
```

この段階ではまだ、単なるAPI呼び出しコードです。
ここからがClaude Codeの真骨頂です。

## Step 4: 実用レベルにする

今のコードには「エラーハンドリングがない」「大きなCSVに対応できない」「レポートの保存機能がない」という欠点があります。
これらをClaude Codeを使って一気に解決します。
ターミナルで`claude`と入力してエージェントを起動してください。

```bash
claude
```

起動したら、エージェントに対して次のように指示を出します。

「今あるmain.pyを改良して。機能要件は3つ。
1. CSVが巨大な場合を考慮して、統計情報（平均、最大、欠損値など）を計算してからClaudeに渡すようにして。
2. 結果を `reports/report_日付.md` という形式で保存して。
3. 実行ログを `logs/app.log` に出力するようにして。
作業が終わったら、実際に `test.csv` を作成して動作確認まで行い、エラーが出たら修正して。」

**ここで私の体験談:**
CursorのComposerだと、一度にこれだけの指示を出すと、時々ファイルの書き換えが止まったり、インポート文が消えたりすることがあります。
しかし、Claude Codeは「自律的にコマンドを実行する」モードがあるため、自分でディレクトリを作り、ファイルを修正し、実際に`python main.py`を叩いてエラーが出ればそのスタックトレースを読んで再修正します。
この「試行錯誤の自動化」が、実務において圧倒的な時短になります。

### 実用的なコード例（Claude Codeが生成する完成イメージ）

```python
import os
import logging
from datetime import datetime
import pandas as pd
from anthropic import Anthropic
from dotenv import load_dotenv

# ディレクトリ作成
os.makedirs("reports", exist_ok=True)
os.makedirs("logs", exist_ok=True)

# ロギング設定
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler("logs/app.log"),
        logging.StreamHandler()
    ]
)

load_dotenv()

class AIAnalyst:
    def __init__(self):
        self.client = Anthropic(api_key=os.environ.get("ANTHROPIC_API_KEY"))
        self.model = "claude-3-5-sonnet-20241022"

    def process_data(self, file_path):
        try:
            logging.info(f"Processing file: {file_path}")
            df = pd.read_csv(file_path)

            # 統計情報の抽出（ここが実務のポイント）
            # 生データを渡すのではなく、AIが理解しやすい形に要約する
            stats = {
                "columns": df.columns.tolist(),
                "summary": df.describe(include='all').to_dict(),
                "missing_values": df.isnull().sum().to_dict(),
                "sample_data": df.head(5).to_dict()
            }

            report_content = self.generate_ai_report(stats)
            self.save_report(report_content)

        except Exception as e:
            logging.error(f"Error processing {file_path}: {str(e)}")
            raise

    def generate_ai_report(self, stats):
        prompt = f"""
        あなたはシニアデータアナリストです。以下のデータ統計を分析し、
        経営層向けのレポートをMarkdown形式で作成してください。

        データ概要: {stats}

        レポートには以下の項目を含めてください：
        1. データ品質の評価（欠損値など）
        2. 特筆すべき傾向や異常値
        3. 次にとるべきアクションの提案
        """

        response = self.client.messages.create(
            model=self.model,
            max_tokens=2000,
            messages=[{"role": "user", "content": prompt}]
        )
        return response.content[0].text

    def save_report(self, content):
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        file_name = f"reports/report_{timestamp}.md"
        with open(file_name, "w", encoding="utf-8") as f:
            f.write(content)
        logging.info(f"Report saved to {file_name}")

if __name__ == "__main__":
    analyst = AIAnalyst()
    # テスト実行用のダミー
    if not os.path.exists("test.csv"):
        df_test = pd.DataFrame({
            'date': pd.date_range(start='2023-01-01', periods=100),
            'sales': [i * 10 for i in range(100)],
            'category': ['A', 'B'] * 50
        })
        df_test.to_csv("test.csv", index=False)

    analyst.process_data("test.csv")
```

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `RateLimitError` | APIの利用制限に達した | Anthropicの管理画面でクレジットをチャージし、Tierを上げる |
| `FileNotFoundError` | パス指定のミス | Claude Codeに `pwd` コマンドを打たせて現在地を確認させる |
| `module 'anthropic' has no attribute 'Anthropic'` | 旧バージョンのライブラリ | `pip install --upgrade anthropic` で最新版に更新 |

## 次のステップ

この環境を構築できたあなたは、すでに「AIに指示を出す人」から「AIと並走するエンジニア」へ一歩踏み出しています。
次に挑戦すべきは、このスクリプトをGitHub Actionsで定期実行させること、あるいはStreamlitを使って解析結果を可視化するWebダッシュボードを作ることです。

特に、Claude Codeに「このプロジェクトにStreamlitを追加して、レポートをブラウザで見れるようにして」と指示してみてください。
Cursorでコードを眺めながら、ターミナルでClaude Codeが勝手にライブラリを入れ、サーバーを立ち上げる様子を見るのは、少し前までの開発体験とは別次元のものです。
この「手触り感」こそが、AI時代の開発の醍醐味だと言えます。

## よくある質問

### Q1: Cursorだけで十分ではないですか？

UIを伴う編集や、コードの全体像を俯瞰しながらの作業はCursorが圧倒的に使いやすいです。
一方で、Claude Codeは「テストを回す」「依存ライブラリを解決する」といった、ターミナル作業が絡む自律的なタスクに特化しています。
両者を併用することで、人間は「何を作るか」という設計思想に集中できるようになります。

### Q2: Claude CodeのAPI消費が激しいと聞きましたが？

確かに、エージェントが自律的に動くため、1回の指示で数十円から数百円かかることもあります。
コツは、最初にCursorで骨組みを書き、Claude Codeには「デバッグ」や「リファクタリング」といった目的の明確な作業を短く切り出して依頼することです。
丸投げしすぎないのが、財布に優しい運用のコツです。

### Q3: Python以外の言語でも使えますか？

もちろんです。Claude Codeは特定の言語に依存しません。
私はTypeScriptのプロジェクトで、複雑な環境変数のセットアップや、Jestによるテストコードの自動生成に活用しています。
シェルが叩ける環境であれば、RustでもGoでも、どんなスタックでも「相棒」になってくれます。

---

## あわせて読みたい

- [Claude CodeとCursorを併用したAIコーディング環境構築と実践ガイド](/posts/2026-08-28-claude-code-cursor-ai-coding-guide/)
- [Claude CodeとCursorを使い分け爆速でWebAPIを開発する方法](/posts/2026-09-03-claude-code-cursor-ai-coding-tutorial/)
- [Claude CodeとCursorを併用する最強のAIコーディング環境構築ガイド](/posts/2026-07-13-claude-code-cursor-hybrid-workflow-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Cursorだけで十分ではないですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "UIを伴う編集や、コードの全体像を俯瞰しながらの作業はCursorが圧倒的に使いやすいです。 一方で、Claude Codeは「テストを回す」「依存ライブラリを解決する」といった、ターミナル作業が絡む自律的なタスクに特化しています。 両者を併用することで、人間は「何を作るか」という設計思想に集中できるようになります。"
      }
    },
    {
      "@type": "Question",
      "name": "Claude CodeのAPI消費が激しいと聞きましたが？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "確かに、エージェントが自律的に動くため、1回の指示で数十円から数百円かかることもあります。 コツは、最初にCursorで骨組みを書き、Claude Codeには「デバッグ」や「リファクタリング」といった目的の明確な作業を短く切り出して依頼することです。 丸投げしすぎないのが、財布に優しい運用のコツです。"
      }
    },
    {
      "@type": "Question",
      "name": "Python以外の言語でも使えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "もちろんです。Claude Codeは特定の言語に依存しません。 私はTypeScriptのプロジェクトで、複雑な環境変数のセットアップや、Jestによるテストコードの自動生成に活用しています。 シェルが叩ける環境であれば、RustでもGoでも、どんなスタックでも「相棒」になってくれます。 ---"
      }
    }
  ]
}
</script>
