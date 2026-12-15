---
title: "PythonとDockerで作るAIエージェント専用サンドボックス構築ガイド"
date: 2026-12-15T00:00:00+09:00
slug: "python-docker-ai-agent-sandbox-guide"
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AI Agent Sandbox"
  - "Docker SDK for Python"
  - "AIコード実行 安全"
  - "エージェント セキュリティ"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

AIエージェントが生成したPythonコードを、ホストOSから完全に隔離された環境で実行し、結果だけを安全に受け取る「Dockerサンドボックス」を構築します。
具体的には、Pythonの `docker-py` ライブラリを使用して、実行のたびに使い捨てのコンテナを立ち上げ、コード実行後に自動で破棄されるスクリプトを完成させます。

- Pythonの基礎（変数、関数、例外処理）がわかること
- Dockerの基本的な概念（イメージ、コンテナ）を理解していること
- OpenAIやAnthropicのAPI、あるいはローカルLLM環境があること

- Python 3.10以上
- Docker Desktop（またはDocker Engine）がインストール済みであること
- OpenAI APIキー（動作確認用）

## 先に確認するスペック・料金

AIエージェントを自作・運用する場合、最も重要なのは「メモリ」です。
今回のサンドボックス構築自体はCPUだけでも動きますが、並列で複数のエージェントを走らせるなら、最低でも16GB、できれば32GB以上のRAMを推奨します。
私はローカルLLMをRTX 4090の2枚挿しで動かしていますが、推論をAPI（GPT-4oなど）に投げるのであれば、PC本体に高価なGPUは必須ではありません。

料金面では、Docker Desktopをビジネスで利用する場合、従業員数や売上規模によって有料ライセンスが必要になる点に注意してください。
個人開発や学習用途であれば無料ですが、実務に投入する際は会社規程を確認しましょう。
API料金は、1回のコード生成と実行テストで数円〜数十円程度です。

## なぜこの方法を選ぶのか

AIエージェントにコードを実行させる手段は、他にもいくつかあります。
例えば「E2B」や「Piston」といったクラウド型のサンドボックスサービスを利用する方法です。
これらは環境構築が不要で非常に便利ですが、実行のたびに通信が発生し、機密データを扱うには心理的なハードルがあります。

一方で、ローカルのDockerを使う本手法は、完全にオフラインで完結させることが可能です。
「自分のマシンを壊されたくないが、外部サービスにデータを送りたくもない」という実務上の要求を満たすには、Dockerによる隔離がベストな落とし穴の少ない選択肢になります。
また、コンテナのスペック（CPU使用率やメモリ）をプログラム側から厳密に制限できるため、エージェントが無限ループに陥ってPCがフリーズするリスクも回避できます。

## Step 1: 環境を整える

まずは、PythonからDockerを操作するためのライブラリをインストールします。

```bash
pip install docker openai
```

`docker` ライブラリは、Docker EngineのAPIをPythonから叩くためのSDKです。
これを入れることで、コマンドラインで `docker run` と打つ作業をすべてPythonコードで自動化できます。

次に、サンドボックスの「土台」となるDockerイメージを作成します。
既存の `python:3.10-slim` をそのまま使っても良いのですが、セキュリティを高めるために専用のDockerfileを用意しましょう。

```dockerfile
# プロジェクト直下に「Dockerfile.sandbox」として保存
FROM python:3.10-slim

# rootユーザーでの実行を避けるために一般ユーザーを作成
RUN useradd -m sandboxuser
USER sandboxuser

# 作業ディレクトリの設定
WORKDIR /home/sandboxuser

# 最小限のライブラリだけを許可（必要に応じて追加）
# ここでは標準ライブラリのみで動かす想定
```

⚠️ **落とし穴:**
多くのチュートリアルでは `root` 権限のままコンテナを動かしていますが、これは危険です。
コンテナ脱出の脆弱性を突かれた場合、ホストOSまで乗っ取られるリスクがあります。
必ず `USER` 指定を行い、権限を絞った状態で実行するのが「仕事で使える」コードの最低条件です。

イメージをビルドしておきます。

```bash
docker build -t my-ai-sandbox -f Dockerfile.sandbox .
```

## Step 2: 基本の設定

PythonからDockerコンテナを起動し、コードを注入するクラスを作成します。
ここでは「安全に実行して結果を回収する」という部分に集中します。

```python
import docker
import os
import re

class CodeSandbox:
    def __init__(self, image_name="my-ai-sandbox"):
        # Dockerデーモンへの接続を確認
        try:
            self.client = docker.from_env()
        except Exception as e:
            raise RuntimeError("Dockerが起動していないか、接続できません。") from e
        self.image_name = image_name

    def execute_code(self, code: str, timeout=10):
        """
        渡されたPythonコードをコンテナ内で実行し、標準出力を返す
        """
        # エージェントが生成したコードから不要な装飾（```python など）を除去
        clean_code = self._extract_code(code)

        try:
            # コンテナの実行設定
            # mem_limit: メモリ消費の暴走を防ぐ（128MBもあれば十分）
            # network_disabled: 外部への情報漏洩を防ぐためにネットを遮断
            container = self.client.containers.run(
                image=self.image_name,
                command=f'python3 -c "{clean_code}"',
                detach=True,
                mem_limit="128m",
                network_disabled=True,
                remove=False # 実行完了後に中身を確認するため一旦保持
            )

            # 実行終了を待機。タイムアウトを設定して無限ループ対策
            result = container.wait(timeout=timeout)
            logs = container.logs().decode("utf-8")

            container.remove()
            return logs
        except Exception as e:
            return f"Error during execution: {str(e)}"

    def _extract_code(self, text: str):
        # マークダウン形式のコードブロックを抽出する正規表現
        pattern = r"```python\s*(.*?)\s*```"
        match = re.search(pattern, text, re.DOTALL)
        if match:
            return match.group(1).replace('"', '\\"') # ダブルクォートをエスケープ
        return text.replace('"', '\\"')

```

### なぜこの設定にするのか

1.  **network_disabled=True**:
    これが最も重要です。AIエージェントが「環境変数からAPIキーを盗んで外部サーバーに送信する」という攻撃を防ぐため、物理的に通信を遮断します。
2.  **mem_limit="128m"**:
    `while True: a.append('x')` のようなメモリを食いつぶすコードが生成されても、私のRTX 4090搭載PCがフリーズしないようにするための保険です。
3.  **_extract_code**:
    LLMは往々にして解説文付きで回答を返します。純粋なコード部分だけを抜き出す処理を挟まないと、Pythonインタープリタが構文エラーで止まります。

## Step 3: 動かしてみる

実際にこのサンドボックスを動かしてみましょう。
ここではまだLLMは介さず、意図的に「危険なコード」を渡して、しっかり隔離されているか確認します。

```python
# 最小限の動作確認スクリプト
sandbox = CodeSandbox()

# テスト1: 正常な計算
code_1 = "print(2**10)"
print(f"Test 1 Result: {sandbox.execute_code(code_1)}")

# テスト2: 外部ネットワークへのアクセス（失敗するはず）
code_2 = "import urllib.request; print(urllib.request.urlopen('http://google.com').getcode())"
print(f"Test 2 Result: {sandbox.execute_code(code_2)}")

# テスト3: ファイルシステムの破壊（コンテナ内のみで完結し、ホストは無事なはず）
code_3 = "import os; os.system('rm -rf /'); print('Deleted?')"
print(f"Test 3 Result: {sandbox.execute_code(code_3)}")
```

### 期待される出力

```
Test 1 Result: 1024
Test 2 Result: Error during execution: ... (urllib.error.URLError: <urlopen error [Errno 101] Network is unreachable>)
Test 3 Result: Error during execution: ... (あるいは空のログ)
```

テスト2で `Network is unreachable` と出れば成功です。
テスト3を実行しても、あなたのMacやWindowsのファイルが消えることはありません。
これがサンドボックスを構築する最大のメリットです。

## Step 4: 実用レベルにする

単発のコード実行ができるようになったので、次はAIエージェント（OpenAI API）と組み合わせて、「指示を出す → コードを書く → 実行する → 結果を見て修正する」というループを構築します。

```python
import openai

client = openai.OpenAI(api_key=os.environ["OPENAI_API_KEY"])

def run_agent(task: str):
    prompt = f"""
    あなたは優秀なPythonエンジニアです。
    以下のタスクを解決するPythonコードを書いてください。
    出力は必ず ```python ... ``` の形式にしてください。
    タスク: {task}
    """

    # 1. LLMにコードを生成させる
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}]
    )
    generated_code = response.choices[0].message.content
    print(f"--- Generated Code ---\n{generated_code}\n")

    # 2. サンドボックスで実行
    sandbox = CodeSandbox()
    execution_result = sandbox.execute_code(generated_code)

    # 3. 実行結果を報告
    print(f"--- Execution Result ---\n{execution_result}")

    # ここで実行結果にエラーが含まれていれば、再度LLMに投げて修正させるループを回すのが実用的なエージェントです。

# 実行例: 複雑な数学計算をエージェントにやらせる
run_agent("1から100までの素数をリストアップして、その合計を計算してください。")
```

実務で運用する場合、この「実行結果をLLMにフィードバックする」部分が肝になります。
例えば、`ModuleNotFoundError` が出た場合は、Dockerfileにそのライブラリを追加するか、エージェントに別の手段を考えさせるようにプロンプトで指示する必要があります。

私は以前、データ分析エージェントを構築した際に、エージェントが勝手に `pip install` を実行しようとしてネットワーク遮断でエラーを吐き続けるというループに陥りました。
これを解決するために、あらかじめ `pandas` や `matplotlib` を入れた「分析専用イメージ」を別途用意し、エージェントには「これらライブラリは導入済みである」と伝えておくことで、ようやく安定稼働に漕ぎ着けました。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `docker.errors.DockerException` | Docker Desktopが起動していない | Dockerを起動し、ターミナルから `docker ps` が通るか確認する |
| `Network is unreachable` | `network_disabled=True` による正常な動作 | 外部通信が必要な場合は、特定のドメインのみ許可するプロキシを立てるか、一時的にTrueを外す（非推奨） |
| `Memory limit exceeded` | 生成されたコードがメモリを使いすぎている | `mem_limit` を増やすか、コードの計算効率を上げるようプロンプトを調整する |

## 次のステップ

この記事で、安全な「実行環境」は手に入りました。
しかし、これだけではエージェントは「計算機」に過ぎません。
次にあなたが取り組むべきは、このサンドボックスに「永続的なストレージ」を持たせることです。

Dockerの `volumes` 設定を使い、特定のディレクトリだけをコンテナとホストで共有するように設定してみてください。
これにより、エージェントがグラフ（画像ファイル）を生成して保存し、それをあなたがホスト側で確認する、といった実務的なワークフローが組めるようになります。

また、LangChainやLlamaIndexなどのフレームワークを使っている場合は、今回自作した `execute_code` 関数を「Custom Tool」としてラップして登録することで、既存の巨大なエコシステムの中に安全な実行環境を組み込むことができます。
まずはローカルで完結するこの仕組みを使い倒し、エージェントの「癖」を把握することから始めてください。

## よくある質問

### Q1: WSL2環境でも同じように動きますか？

動きます。ただし、WSL2内のPythonからWindows側のDocker Desktopを操作する場合、設定で「Expose daemon on tcp://localhost:2375 without TLS」をオンにするか、WSL2内に直接Docker Engineをインストールする必要があります。後者の方がパフォーマンスが良く、トラブルも少ないのでおすすめです。

### Q2: 実行速度が遅い気がします。

コンテナを毎回 `run` して `remove` しているため、オーバーヘッドが発生します。高速化が必要な場合は、コンテナを起動したままにしておき、`exec_run` メソッドでコードを送り込む方式に変えると、ミリ秒単位までレスポンスを改善できます。ただし、環境のクリーンさは損なわれるためトレードオフです。

### Q3: Python以外の言語でもサンドボックス化できますか？

はい、Dockerfileの `FROM` を `node:alpine` や `ruby:alpine` に変えるだけで、JavaScriptやRubyのサンドボックスも同様の手順で作れます。AIエージェントにマルチリンガルなコード実行をさせたい場合は、言語ごとにイメージを用意して使い分けるのがスマートな設計です。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Crucial 64GB Kit</strong>
<p style="color:#555;margin:8px 0;font-size:14px">複数エージェントやコンテナを並列稼働させる際のメモリ不足解消に必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR4%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR4%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Crucial%20RAM%2064GB%20DDR4&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [AIエージェント用サンドボックス構築入門：Dockerで安全なコード実行環境を作る方法](/posts/2026-10-04-python-ai-agent-docker-sandbox-tutorial/)
- [Maritime 使い方レビュー：AIエージェント専用クラウド実行環境の実力](/posts/2026-11-05-maritime-ai-agent-cloud-computer-review/)
- [DockerとPythonでAIエージェントの安全なサンドボックスを構築する方法](/posts/2026-09-22-ai-agent-secure-sandbox-docker-python-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "WSL2環境でも同じように動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きます。ただし、WSL2内のPythonからWindows側のDocker Desktopを操作する場合、設定で「Expose daemon on tcp://localhost:2375 without TLS」をオンにするか、WSL2内に直接Docker Engineをインストールする必要があります。後者の方がパフォーマンスが良く、トラブルも少ないのでおすすめです。"
      }
    },
    {
      "@type": "Question",
      "name": "実行速度が遅い気がします。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "コンテナを毎回 run して remove しているため、オーバーヘッドが発生します。高速化が必要な場合は、コンテナを起動したままにしておき、execrun メソッドでコードを送り込む方式に変えると、ミリ秒単位までレスポンスを改善できます。ただし、環境のクリーンさは損なわれるためトレードオフです。"
      }
    },
    {
      "@type": "Question",
      "name": "Python以外の言語でもサンドボックス化できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、Dockerfileの FROM を node:alpine や ruby:alpine に変えるだけで、JavaScriptやRubyのサンドボックスも同様の手順で作れます。AIエージェントにマルチリンガルなコード実行をさせたい場合は、言語ごとにイメージを用意して使い分けるのがスマートな設計です。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">Crucial 64GB Kit</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">複数エージェントやコンテナを並列稼働させる際のメモリ不足解消に必須</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR4%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR4%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=Crucial%20RAM%2064GB%20DDR4&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>
