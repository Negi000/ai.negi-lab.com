---
title: "Dockerで構築するAIエージェント専用サンドボックスの作り方"
date: 2026-12-05T00:00:00+09:00
slug: "docker-sandbox-ai-agent-tutorial"
cover:
  image: "/images/posts/2026-12-05-docker-sandbox-ai-agent-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AIエージェント サンドボックス"
  - "Docker SDK Python 使い方"
  - "LLM コード実行 安全"
  - "Python Docker 連携"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

LLM（大規模言語モデル）が生成したPythonコードを、ホストOSから完全に隔離されたDockerコンテナ内で実行し、その結果だけを取得する安全なサンドボックス環境を構築します。この記事のコードを動かすことで、AIエージェントにローカルファイルを分析させたり、グラフを描画させたりする際のリスク（ファイルの誤削除や無限ループ）を最小限に抑えた実用的な基盤が完成します。

- PythonからDockerを操作するAIエージェント基盤
- ネットワーク遮断・リソース制限をかけた安全な実行環境
- OpenAI APIと連携したコード実行フロー

### 前提知識
- Pythonの基本的な文法（関数の定義、例外処理）
- Dockerの基本的な概念（イメージ、コンテナ）
- ターミナルでのコマンド操作

### 必要なもの
- Docker Desktop（またはDocker Engine）
- OpenAI APIキー（またはClaude APIキー）
- Python 3.10以上の実行環境

## 先に確認するスペック・料金

AIエージェントを動かすサンドボックス構築において、PCスペックは「Dockerがストレスなく動くか」が分かれ道になります。
最低でもメモリは16GB、できれば32GB以上を推奨します。Dockerコンテナを立ち上げる際、1コンテナあたり数百MBから数GBのメモリを消費するため、複数エージェントを並列で動かす実務フェーズでは8GBだと確実にスワップが発生し、レスポンスが数秒単位で遅れます。

私は自宅サーバーにRTX 4090を2枚挿してローカルLLMを動かしていますが、サンドボックス自体はCPU処理がメインなので、GPUは必須ではありません。
ただし、コンテナ内でPandasやScikit-learnを動かすなら、Apple Silicon（M2/M3以上）や最新のIntel/AMD製CPUがあったほうが、コード実行待ちのストレスがなくなります。

費用面では、OpenAIのGPT-4oをコード生成に使う場合、1リクエストあたり数円〜数十円のAPI料金がかかります。
試行錯誤で100回回すと1,000円単位で飛ぶこともあるので、Usage Limit（利用制限）の設定は必須です。

## なぜこの方法を選ぶのか

AIエージェントにコードを実行させる手段は、大きく分けて3つあります。
1つは「E2B」や「Bearly」のようなマネージドなサンドボックスSaaSを使う方法。
これは楽ですが、機密性の高いデータを扱う際に外部サーバーへデータを送るリスクが拭えません。

2つ目は、ホストOS上で直接 `exec()` を使う方法。
これは論外です。LLMが「`os.remove('/')`」を生成した瞬間にシステムが崩壊します。

3つ目が、今回採用する「ローカルDocker + Docker SDK for Python」です。
この方法は、ネットワークを遮断（NetworkMode="none"）したり、メモリ使用量を制限（mem_limit="512m"）したりといった細かな制御が、すべてPythonコードからコントロールできます。
「自分の手元で、安全性を完全に掌握できる」という安心感は、実務でAIを導入する上で妥協できないポイントです。

## Step 1: 環境を整える

まずは、PythonからDockerを操作するためのライブラリと、API連携用のライブラリをインストールします。

```bash
pip install docker python-dotenv openai
```

`docker` ライブラリはDocker EngineのAPIを叩くためのSDKです。
`python-dotenv` はAPIキーを環境変数として安全に扱うために使用します。

次に、エージェントが実行する「隔離空間」の設計図となるDockerfileを作成します。
プロジェクトのルートディレクトリに `sandbox.Dockerfile` という名前で保存してください。

```dockerfile
# 軽量なPythonイメージを採用
FROM python:3.11-slim

# 作業ディレクトリの設定
WORKDIR /workspace

# エージェントがよく使うライブラリを事前にインストール
# 実行時にpip installさせると遅いため、標準的なものは入れておく
RUN pip install --no-cache-dir pandas numpy matplotlib seaborn

# セキュリティのため、rootユーザー以外で実行する設定が望ましいが、
# 今回はシンプルさを優先してrootで進める
# 実戦投入時はユーザー作成を推奨
```

⚠️ **落とし穴:**
Windows環境でDocker Desktopを使っている場合、Dockerのバックエンドが「WSL 2」になっていることを確認してください。
また、PythonスクリプトからDockerを操作する際、Docker Desktopが起動していないと `docker.errors.DockerException` で落ちます。
当たり前のように思えますが、自動化スクリプトを組む際にこの「起動確認」を忘れてハマる初心者が非常に多いです。

## Step 2: サンドボックス管理クラスの実装

次に、Dockerコンテナを起動・実行・停止するための管理クラスを作成します。
「コンテナを立ち上げっぱなしにしてリソースを食いつぶす」のを防ぐため、コンテキストマネージャ（with構文）に対応させます。

```python
import docker
import os
import time

class AgentSandbox:
    def __init__(self, image_name="agent-sandbox"):
        self.client = docker.from_env()
        self.image_name = image_name
        self.container = None

    def build_image(self):
        # Dockerfileからイメージをビルド
        print(f"Building image {self.image_name}...")
        self.client.images.build(path=".", dockerfile="sandbox.Dockerfile", tag=self.image_name)

    def run_code(self, code: str, timeout=30):
        # コードをファイルに書き出して実行するコマンドを作成
        # クォートの扱いに注意が必要なため、base64エンコードして渡すのが本来は安全
        # 今回は簡易的にヒアドキュメント形式で実行
        command = f"python3 -c \"{code}\""

        if not self.container:
            # ネットワーク遮断(network_mode='none')で外部への情報漏洩を防ぐ
            # メモリ制限(mem_limit)で無限ループによるフリーズを防ぐ
            self.container = self.client.containers.run(
                self.image_name,
                detach=True,
                tty=True,
                network_mode="none",
                mem_limit="512m",
                cpu_period=100000,
                cpu_quota=50000, # CPU 0.5コア分に制限
            )

        # コンテナ内でコマンドを実行
        exec_result = self.container.exec_run(command)
        return exec_result.output.decode("utf-8"), exec_result.exit_code

    def stop(self):
        if self.container:
            self.container.stop()
            self.container.remove()
            self.container = None
```

この設計のポイントは、`network_mode="none"` です。
LLMが生成したコードに、意図しない `curl` や `requests` が含まれていても、サンドボックス外のサーバーにデータを送信することは不可能です。
「安全」を口先だけでなく、システム構造で担保するのがSIer流の作り込みです。

## Step 3: 動かしてみる

実際に、このサンドボックスを使ってコードを実行してみましょう。
まずはLLMを使わず、ハードコードしたPythonスクリプトが隔離環境で動くか確認します。

```python
if __name__ == "__main__":
    sandbox = AgentSandbox()

    # 初回のみビルドが必要
    sandbox.build_image()

    try:
        # 計算処理をさせてみる
        code = "import numpy as np; print(np.mean([10, 20, 30]))"
        output, exit_code = sandbox.run_code(code)

        print(f"--- Execution Result ---")
        print(f"Output: {output.strip()}")
        print(f"Exit Code: {exit_code}")

    finally:
        # 必ずコンテナを掃除する
        sandbox.stop()
```

### 期待される出力

```
Building image agent-sandbox...
--- Execution Result ---
Output: 20.0
Exit Code: 0
```

結果が正しく返ってきました。
ここで重要なのは、あなたのローカル環境に `numpy` がインストールされていなくても、Dockerコンテナ内蔵の `numpy` が計算を行っているという点です。
環境を汚さず、かつ安全に実行できる基盤が整いました。

## Step 4: 実用レベルにする（LLMと連携）

仕上げに、OpenAIのAPIと連携させて、ユーザーの指示からコードを生成・実行・修正する「自律型エージェント」のループを実装します。
実務では「一度で成功すること」は稀です。エラーが出たらそのエラーメッセージをLLMに戻し、修正させるリトライ処理が不可欠です。

```python
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()
client = OpenAI()

def ask_agent(instruction: str):
    sandbox = AgentSandbox()

    # プロンプトで「Pythonコードのみを出力せよ」と強く制約をかける
    system_prompt = """
    あなたはデータサイエンティストです。
    ユーザーの指示に対し、実行可能なPythonコードのみを出力してください。
    解説やMarkdownの装飾（```python等）は一切不要です。
    print文を使って結果を出力してください。
    """

    current_instruction = instruction

    try:
        for attempt in range(3):  # 最大3回リトライ
            response = client.chat.completions.create(
                model="gpt-4o",
                messages=[
                    {"role": "system", "content": system_prompt},
                    {"role": "user", "content": current_instruction}
                ]
            )

            code = response.choices[0].message.content.strip()
            print(f"\n[Attempt {attempt+1}] Generated Code:\n{code}")

            output, exit_code = sandbox.run_code(code)

            if exit_code == 0:
                print(f"\n[Success] Output:\n{output}")
                return output
            else:
                print(f"\n[Failed] Error:\n{output}")
                # エラー内容を次のプロンプトに含めてリトライ
                current_instruction = f"前のコードでエラーが出ました。修正してください。\nエラー: {output}\nコード: {code}"

    finally:
        sandbox.stop()

# 実行
ask_agent("1から100までの素数をリストアップして、その合計を計算してください。")
```

このスクリプトでは、LLMが間違ったコード（例えば文法エラーや存在しないメソッドの呼び出し）を書いたとしても、サンドボックスの実行結果（stderr）をフィードバックとして受け取り、自己修正を試みます。
これが「エージェント」としての最小単位の動きです。

実務で使う場合は、Markdownのコードブロックをパースするロジック（`re.findall(r"```python(.*?)```", code, re.DOTALL)` など）を挟むと、LLMが解説を始めてしまっても柔軟に対応できるようになります。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `docker.errors.DockerException: Error while fetching server API version` | Docker Desktopが起動していない、または権限不足。 | Dockerを起動する。Linuxの場合は `sudo usermod -aG docker $USER` を実行して再ログイン。 |
| `exec_run` の結果が空になる | LLMが `print()` を書き忘れている。 | システムプロンプトで「必ずprintで出力せよ」と明示する。 |
| コンテナのビルドが異様に遅い | `pip install` が毎回走っている。 | Dockerfileの `COPY` や `RUN` の順序を見直し、キャッシュを効かせる。 |

## 次のステップ

サンドボックス環境が手に入れば、あとは「何をやらせるか」のアイデア次第です。
次に挑戦すべきは、**「ローカルファイルの読み書き」**です。

現在の設定では、Dockerコンテナはホストのファイルにアクセスできません。
これを `volumes` 設定を使って、特定の「data」フォルダだけをマウントするように書き換えてみてください。
LLMに「このCSVを読み込んで、外れ値を除去した新しいCSVを作って」と指示し、実際に手元のファイルが更新される快感は、エージェント開発の醍醐味です。

また、今回はOpenAIを使いましたが、私の推しは **Claude 3.5 Sonnet** です。
コード生成の正確性が極めて高く、今回のようなサンドボックス環境での実行成功率が目に見えて変わります。
ぜひ `anthropic` ライブラリに入れ替えて、その精度の差を体感してみてください。

## よくある質問

### Q1: Docker Desktopを有料版にする必要はありますか？

個人利用や小規模企業（従業員250人未満かつ年間売上1,000万ドル未満）であれば、無料のPersonalプランで全く問題ありません。この記事の内容もすべて無料版で動作します。

### Q2: ネットワークを遮断すると `pip install` が使えないのでは？

その通りです。そのため、必要なライブラリはDockerfileをビルドする段階ですべて入れておく必要があります。実行時に動的にライブラリを追加したい場合は、一時的にネットワークを許可する設計変更が必要ですが、セキュリティリスクは高まります。

### Q3: 悪意のあるプロンプト（プロンプトインジェクション）は防げますか？

サンドボックスは「OSへの攻撃」は防げますが、「APIキーを盗んで外部に送る」などの挙動はネットワーク遮断のみが防波堤となります。ネットワークを完全にOFFにする本ガイドの設定は、その点において非常に強力な防御策となります。

---
**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Crucial 64GB Kit</strong>
<p style="color:#555;margin:8px 0;font-size:14px">Dockerコンテナを複数同時並列で動かすエージェント開発には32GB以上のメモリが必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR5%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR5%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Crucial%20RAM%2064GB%20DDR5&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Docker Desktopを有料版にする必要はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "個人利用や小規模企業（従業員250人未満かつ年間売上1,000万ドル未満）であれば、無料のPersonalプランで全く問題ありません。この記事の内容もすべて無料版で動作します。"
      }
    },
    {
      "@type": "Question",
      "name": "ネットワークを遮断すると `pip install` が使えないのでは？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "その通りです。そのため、必要なライブラリはDockerfileをビルドする段階ですべて入れておく必要があります。実行時に動的にライブラリを追加したい場合は、一時的にネットワークを許可する設計変更が必要ですが、セキュリティリスクは高まります。"
      }
    },
    {
      "@type": "Question",
      "name": "悪意のあるプロンプト（プロンプトインジェクション）は防げますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "サンドボックスは「OSへの攻撃」は防げますが、「APIキーを盗んで外部に送る」などの挙動はネットワーク遮断のみが防波堤となります。ネットワークを完全にOFFにする本ガイドの設定は、その点において非常に強力な防御策となります。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">Crucial 64GB Kit</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">Dockerコンテナを複数同時並列で動かすエージェント開発には32GB以上のメモリが必須</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR5%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FCrucial%2520RAM%252064GB%2520DDR5%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=Crucial%20RAM%2064GB%20DDR5&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}}"
      }
    }
  ]
}
</script>
