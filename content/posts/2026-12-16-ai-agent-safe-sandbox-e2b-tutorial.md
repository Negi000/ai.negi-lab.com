---
title: "DockerとE2BでAIエージェントの安全なコード実行環境を作る方法"
date: 2026-12-16T00:00:00+09:00
slug: "ai-agent-safe-sandbox-e2b-tutorial"
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "E2B"
  - "AIエージェント"
  - "サンドボックス"
  - "Pythonコード実行"
  - "セキュリティ"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- AIエージェントが生成したPythonコードを、自分のPCから隔離された安全なクラウド環境（サンドボックス）で実行し、結果やグラフ画像を受け取るシステムを構築します。
- 前提知識：Pythonの基本的な読み書きができること、ターミナル（コマンドプロンプト）の操作に抵抗がないこと。
- 必要なもの：OpenAI APIキー、E2B APIキー（無料枠あり）、Python 3.9以上が動作する環境。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Dell U2723QE</strong>
<p style="color:#555;margin:8px 0;font-size:14px">AIが生成したコードと実行結果のグラフを左右に並べて確認するのに最適な4K高精細モニタ</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDell%2520U2723QE%252027%25E3%2582%25A4%25E3%2583%25B3%25E3%2583%2581%25204K%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Dell%20U2723QE%2027%E3%82%A4%E3%83%B3%E3%83%81%204K&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

AIエージェントにコードを書かせて実行させる際、最も怖いのは「自分のPCのファイルを消される」「ネットワークを勝手に操作される」というセキュリティリスクです。これを回避するために、今回は「E2B（Exclusive 2 Binary）」というクラウド型サンドボックスサービスを利用します。

PCスペックについては、コード自体はクラウドで動くため、最低限Pythonが動くスペック（メモリ8GB程度）があれば十分です。RTX 4090のようなGPUも、エージェントの思考（LLM）をローカルで動かさない限り不要です。

料金面では、E2Bには強力な無料枠があります。執筆時点では、1ヶ月あたり10ドル分の無料クレジットが付与され、個人開発や検証用途ならほぼ無料で収まります。OpenAIのAPI料金は別途かかりますが、GPT-4o miniなどの軽量モデルを使えば、1回のテストあたり数円から数十円程度で済みます。

もし完全に無料で試したい場合は、ローカルのDockerを使う手もありますが、ネットワークの隔離設定が非常に面倒です。仕事で使うなら、数秒で使い捨ての環境が手に入るE2Bの方が圧倒的にタイパが良いと断言します。

## なぜこの方法を選ぶのか

AIエージェントにコードを実行させる手段は、大きく分けて3つあります。

1. 自分のローカル環境で直接実行する
2. 自分のPC上のDockerコンテナ内で実行する
3. E2Bなどのマネージドなクラウドサンドボックスで実行する

1は論外です。LLMが「`os.remove()`」を生成したら終わりです。2は安全に見えますが、コンテナからホストへのエスケープ対策や、インターネットアクセスの制限、実行後のクリーンアップなど、本気で安全性を担保しようとするとエンジニアの工数が無限に溶けます。

私がE2Bを推す理由は、コード数行で「ネットから隔離され、実行後に完全に消滅する環境」が手に入るからです。特に「グラフ画像を出力してローカルに保存する」といった処理が、SDK経由で驚くほど簡単に実装できます。実務でAIエージェントを本番運用するなら、これ以外の選択肢は今のところ考えられません。

## Step 1: 環境を整える

まずは必要なライブラリをインストールします。今回はAIエージェントの頭脳としてOpenAIのSDKを、実行環境としてE2BのSDKを使います。

```bash
# ライブラリのインストール
pip install openai e2b_code_interpreter python-dotenv
```

`python-dotenv`は、APIキーをソースコードに直書きしないために必須です。`.env`ファイルを作成し、以下のようにキーを記述してください。

```text
OPENAI_API_KEY=sk-xxxx...
E2B_API_KEY=e2b_xxxx...
```

E2BのAPIキーは、公式サイトでGitHub連携すれば30秒で発行できます。

⚠️ **落とし穴:**
Windowsユーザーの場合、環境変数の反映にターミナルの再起動が必要なことがあります。また、Pythonのバージョンが古いとE2BのSDKが動かないため、必ず `python --version` で3.9以上であることを確認してください。

## Step 2: 基本の設定

次に、Pythonスクリプトの土台を作ります。ここでは「エージェントがコードを出力し、それをサンドボックスに渡す」準備をします。

```python
import os
from dotenv import load_dotenv
from openai import OpenAI
from e2b_code_interpreter import Sandbox

# .envからキーを読み込む
load_dotenv()

# クライアントの初期化
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
e2b_api_key = os.getenv("E2B_API_KEY")

def execute_code_safely(code: str):
    """
    E2Bのサンドボックス内でPythonコードを実行する
    """
    # Sandbox.create() でクラウド上に使い捨てのLinux環境が立ち上がる
    with Sandbox(api_key=e2b_api_key) as sandbox:
        print("サンドボックスを起動中...")
        # コードを実行
        execution = sandbox.run_code(code)

        # 実行結果を返す
        return execution.results, execution.logs
```

ここで重要なのは `with Sandbox(...) as sandbox:` という書き方です。Pythonのコンテキストマネージャーを使うことで、処理が終わった瞬間にクラウド上のサンドボックスが自動的にシャットダウンされます。これにより、リソースの消し忘れによる課金を防げます。

## Step 3: 動かしてみる

実際に、LLMにコードを生成させて、それをサンドボックスで動かしてみましょう。ここでは「現在のディレクトリのファイル一覧を取得するコードを書いて」と頼んでみます。

```python
def ask_ai_and_run(prompt: str):
    # LLMに「Pythonコードだけ」を出力させる
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": "あなたは優秀なPythonプログラマーです。解説は一切不要です。実行可能なPythonコードのみを出力してください。"},
            {"role": "user", "content": prompt}
        ]
    )

    raw_code = response.choices[0].message.content
    # Markdownの装飾（```python ... ```）を剥ぎ取る処理
    clean_code = raw_code.replace("```python", "").replace("```", "").strip()

    print(f"--- 生成されたコード ---\n{clean_code}\n-----------------------")

    results, logs = execute_code_safely(clean_code)

    print("--- 実行結果 ---")
    for res in results:
        print(res)

    print("--- ログ ---")
    print(logs.stdout)
    print(logs.stderr)

# テスト実行
ask_ai_and_run("1から100までの素数を計算して表示して")
```

### 期待される出力

```
--- 生成されたコード ---
def get_primes(n):
    ...（中略）...
print(get_primes(100))
-----------------------
サンドボックスを起動中...
--- 実行結果 ---
--- ログ ---
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

このように、自分のPC上ではなく、クラウド上の安全な環境で計算が行われ、その結果だけが手元に戻ってきます。

## Step 4: 実用レベルにする（グラフの生成と保存）

実務では、データ分析の結果をグラフ（PNG画像）として受け取りたいケースが多いはずです。E2Bの強力な点は、サンドボックス内で生成された「図」をバイナリデータとして簡単に取得できることです。

```python
def run_analysis_agent(prompt: str):
    with Sandbox(api_key=e2b_api_key) as sandbox:
        # LLMにグラフ描画コードを依頼
        response = client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {"role": "system", "content": "matplotlibを使ってグラフを描画するPythonコードを書いてください。最後に必ず plt.show() を呼び出してください。"},
                {"role": "user", "content": prompt}
            ]
        )

        code = response.choices[0].message.content.replace("```python", "").replace("```", "").strip()

        # サンドボックスで実行
        execution = sandbox.run_code(code)

        # グラフ（画像）が含まれているか確認
        if execution.results:
            for i, result in enumerate(execution.results):
                # png画像データがある場合
                if result.png:
                    file_name = f"chart_{i}.png"
                    # バイナリをデコードして保存
                    import base64
                    with open(file_name, "wb") as f:
                        f.write(base64.b64decode(result.png))
                    print(f"画像を保存しました: {file_name}")

# 実行例
run_analysis_agent("サイン波のグラフを描画して、画像として出力してください。")
```

なぜこのコードで画像が保存できるのか。E2Bの `run_code` は、コード内で `plt.show()` が呼ばれると、それをインターセプトして画像をPNG形式でラップし、`execution.results` に格納してくれます。

これにより、私たちはサンドボックス内のファイルシステムを意識することなく、あたかも手元のスクリプトで描画したかのように画像を扱うことができます。これが私が「仕事で使える」と判断した最大のポイントです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `E2B_API_KEY not found` | `.env`ファイルが読み込めていないか、変数名ミス。 | `os.getenv`の前に必ず`load_dotenv()`を呼んでいるか確認。 |
| `ModuleNotFoundError` (in Sandbox) | サンドボックス内にライブラリがない。 | `sandbox.install_pip_package("pandas")` 等で実行前にインストールする。 |
| `TimeoutError` | コードの実行時間が長すぎる。 | `sandbox.run_code(code, timeout=60)` のようにタイムアウト値を指定する。 |

## 次のステップ

ここまでで、安全なAIエージェントの「実行環境」は手に入りました。しかし、今のままでは単発の実行に過ぎません。

次に挑戦すべきは、**「自律的なリトライループ」**の実装です。
1. LLMがコードを書く
2. サンドボックスで実行する
3. エラーが出たら、そのエラーログを再度LLMに渡して修正させる
4. 成功するまで繰り返す

このループを組むだけで、コード生成の成功率は劇的に上がります。また、E2Bにはファイルのアップロード機能もあるため、自分の持っているExcelファイルをサンドボックスに送り込み、AIに分析させてグラフだけを受け取る「自分専用データサイエンティスト」を作ることも可能です。

APIドキュメントを読み込むのは大変ですが、まずは今回のスクリプトをベースに、自分の業務で面倒な「データの集計・可視化」をAIに丸投げしてみてください。

## よくある質問

### Q1: E2Bを使わずに、完全にオフライン（ローカル）で同様のことは可能ですか？

可能です。ただし、DockerのPython SDKを使い、ネットワークを `none` に設定し、ファイルシステムを読み取り専用でマウントするなどの高度な設定が必要です。セキュリティの担保を自分で行う責任が生じるため、まずはE2Bで「正解の挙動」を体験することをお勧めします。

### Q2: 実行できる言語はPythonだけですか？

いいえ、E2BはJavaScript/TypeScript、Java、C++など複数の言語に対応しています。ただし、AIエージェントとの相性が最も良く、ライブラリが充実しているのはPythonです。データ分析や自動化が目的なら、Python一択で良いでしょう。

### Q3: サンドボックス内でインターネットに接続してスクレイピングはできますか？

デフォルトでは可能です。しかし、セキュリティポリシーによっては制限したい場合もあるでしょう。E2Bの有料プランではネットワークアクセスの細かい制御が可能ですが、個人利用の範囲であれば、標準設定のまま「使い捨て環境」として割り切って使うのが最も手軽です。

---

## あわせて読みたい

- [AIエージェントを安全に実行するサンドボックス環境の構築方法](/posts/2026-06-24-ai-agent-safe-sandbox-e2b-guide/)
- [AnthropicがAIエージェントの暴走を制御しきれず、内部評価環境をネットから遮断した事実は、自律型AIの「社会実装」がまだ時期尚早であることを示しています。](/posts/2026-10-10-anthropic-ai-agent-internet-cutoff-analysis/)
- [AIエージェントを安全に動かすE2Bサンドボックス構築ガイド](/posts/2026-10-03-ai-agent-safe-sandbox-e2b-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "E2Bを使わずに、完全にオフライン（ローカル）で同様のことは可能ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。ただし、DockerのPython SDKを使い、ネットワークを none に設定し、ファイルシステムを読み取り専用でマウントするなどの高度な設定が必要です。セキュリティの担保を自分で行う責任が生じるため、まずはE2Bで「正解の挙動」を体験することをお勧めします。"
      }
    },
    {
      "@type": "Question",
      "name": "実行できる言語はPythonだけですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ、E2BはJavaScript/TypeScript、Java、C++など複数の言語に対応しています。ただし、AIエージェントとの相性が最も良く、ライブラリが充実しているのはPythonです。データ分析や自動化が目的なら、Python一択で良いでしょう。"
      }
    },
    {
      "@type": "Question",
      "name": "サンドボックス内でインターネットに接続してスクレイピングはできますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "デフォルトでは可能です。しかし、セキュリティポリシーによっては制限したい場合もあるでしょう。E2Bの有料プランではネットワークアクセスの細かい制御が可能ですが、個人利用の範囲であれば、標準設定のまま「使い捨て環境」として割り切って使うのが最も手軽です。 ---"
      }
    }
  ]
}
</script>
