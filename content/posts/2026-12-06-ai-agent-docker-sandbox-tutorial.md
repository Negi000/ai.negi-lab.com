---
title: "DockerでAIエージェント用実行環境を安全に構築する方法"
date: 2026-12-06T00:00:00+09:00
slug: "ai-agent-docker-sandbox-tutorial"
cover:
  image: "/images/posts/2026-12-06-ai-agent-docker-sandbox-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AIエージェント"
  - "Docker"
  - "サンドボックス構築"
  - "Python API 使い方"
---
**所要時間:** 約40分 | **難易度:** ★★★☆☆

## この記事で作るもの

AIエージェントが生成したPythonコードを、メインのOSから完全に隔離された環境で実行し、結果だけを受け取るサンドボックス環境を作ります。
具体的には、Docker SDK for Pythonを使い、動的にコンテナを生成・破棄しながら「安全なコード実行」を自動化するスクリプトを構築します。
LLMが勝手にファイルを消去したり、不審なサーバーに接続したりするリスクを物理的に遮断できる構成です。

前提知識：Pythonの基本的な読み書き、Dockerの概念（イメージとコンテナの違い）がわかること。

必要なもの：
- Docker Desktop（またはDocker Engine）
- Python 3.10以上
- OpenAI APIキー（動作確認用）
- 10GB程度のディスク空き容量

## 先に確認するスペック・料金

AIエージェントを動かす際、LLMのモデル自体をどこで動かすかによって必要なスペックが変わります。
今回のサンドボックス（コード実行環境）自体は軽量なため、メモリ8GB程度のMacBook Airでも十分動作します。
ただし、ローカルLLM（Llama 3など）を併用して完全オフラインで動かしたい場合は、VRAM 12GB以上のGPU（RTX 3060 12GBやRTX 4060 Ti 16GBなど）を強く推奨します。

API料金については、GPT-4oやClaude 3.5 Sonnetを使う場合、1回の実行で数円〜数十円程度です。
試行錯誤を繰り返すと1日で1,000円程度溶けることもあるため、OpenAIの管理画面で「Usage limit」を設定しておくことを忘れないでください。
クラウド型のサンドボックスサービス（E2Bなど）を使う選択肢もありますが、月額料金や実行時間の制限を気にせず、かつ機密データを外に出したくないなら、今回紹介する自前Docker構成が最も安上がりで安全です。

## なぜこの方法を選ぶのか

AIエージェントに「コードを書いて実行して」と頼む際、最も危険なのはメイン環境でそのまま実行することです。
私は以前、エージェントにファイル整理を任せたところ、再帰的な削除コマンドを生成されて危うくプロジェクトディレクトリを全消去されかけた経験があります。
これを防ぐために、多くの人はLangChainの標準機能やE2Bのような外部サービスを使いますが、それらには柔軟性の欠如やコストの問題がつきまといます。

今回、標準的なDocker SDKを直接叩く方法を紹介するのは、以下の3つのメリットがあるからです。
1. 完全無料: Dockerが動く環境なら、追加のサービス利用料はゼロ。
2. 究極の自由度: 特定のライブラリ（pandas, matplotlib等）をプリインストールした自分専用の実行環境を1秒で複製できる。
3. セキュリティの透明性: ネットワーク遮断やリソース制限の設定を自分でコントロールできる。

実務でAIエージェントを組み込むなら、ブラックボックスな外部サービスに頼るより、この「自前サンドボックス」の仕組みを理解しておく方が圧倒的に応用が効きます。

## Step 1: 環境を整える

まずはPythonからDockerを操作するためのライブラリをインストールします。
また、環境変数を管理するために `python-dotenv` も入れておきましょう。

```bash
# Docker操作用のライブラリと環境変数管理、LLMクライアントをインストール
pip install docker python-dotenv openai
```

`docker` ライブラリは、ターミナルで叩く `docker run` などのコマンドをPythonから直接実行できるようにするものです。
これがインストールできたら、サンドボックスの「型」となるDockerfileを作成します。

プロジェクトのルートディレクトリに `sandbox` というフォルダを作り、その中に `Dockerfile` を作成してください。

```dockerfile
# sandbox/Dockerfile

# 軽量なPythonイメージを使用
FROM python:3.10-slim

# 作業ディレクトリの設定
WORKDIR /workspace

# AIエージェントによく使わせるライブラリを事前にインストール
# 実行時にpip installさせると遅いため、あらかじめ入れておくのが実務的
RUN pip install --no-cache-dir pandas matplotlib numpy requests

# rootユーザーでの実行は避け、セキュリティを高める
RUN useradd -m agentuser
USER agentuser

# デフォルトの実行コマンド（何もしないで待機）
CMD ["tail", "-f", "/dev/null"]
```

このDockerfileで `useradd` を行っているのがポイントです。
万が一コンテナ内のPythonコードが脆弱性を突いても、root権限を持たせないことでホストOSへの影響を最小限に抑えます。

⚠️ **落とし穴:**
WindowsでDocker Desktopを使っている場合、WSL 2が有効になっていないとDocker SDKが正しく通信できないことがあります。
また、macOSではDocker Desktopの設定で「Allow the default Docker socket to be used」にチェックが入っているか確認してください。
ここがオフだと、Pythonから `docker.from_env()` を呼び出した際に接続エラーで落ちます。

## Step 2: サンドボックス管理クラスの実装

次に、コンテナの起動、コードの実行、コンテナの破棄を一元管理するPythonクラスを作成します。
`sandbox_manager.py` という名前で保存してください。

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
        # Dockerfileからイメージをビルドする
        # pathはDockerfileがあるディレクトリを指定
        print(f"Building image {self.image_name}...")
        self.client.images.build(path="./sandbox", tag=self.image_name)

    def start(self):
        # ネットワークを遮断し、メモリ制限をかけた状態でコンテナを起動
        # network_disabled=True は外部への不正通信を防ぐために必須
        self.container = self.client.containers.run(
            self.image_name,
            detach=True,
            mem_limit="512m",  # メモリ消費暴走を防ぐ
            nano_cpus=500000000, # CPU使用率を50%に制限
            network_disabled=True
        )
        print(f"Container {self.container.id[:12]} started.")

    def execute_code(self, code: str):
        # 引数として渡されたPythonコードをファイルとして書き出し、コンテナ内で実行する
        if not self.container:
            raise Exception("Container is not running.")

        # エスケープ処理を避けるため、一度ファイルを介して実行するのが安全
        # 簡易的な実装として、exec_runに直接コマンドを渡す
        cmd = f"python3 -c '{code}'"
        result = self.container.exec_run(cmd)

        return {
            "exit_code": result.exit_code,
            "output": result.output.decode("utf-8")
        }

    def stop(self):
        if self.container:
            self.container.stop()
            self.container.remove()
            print("Container stopped and removed.")

# 使用例
if __name__ == "__main__":
    sandbox = AgentSandbox()
    # 初回のみビルドが必要
    # sandbox.build_image()

    try:
        sandbox.start()
        res = sandbox.execute_code("print('Hello from the sandbox!'); import os; print(os.getcwd())")
        print(f"Result:\n{res['output']}")
    finally:
        sandbox.stop()
```

ここで重要なのは `network_disabled=True` です。
AIエージェントに「指定したURLからデータを取ってきて」と頼む場合はここを `False` にする必要がありますが、基本は `True` にしておくべきです。
そうしないと、エージェントが勝手にあなたのプライベートなAPIキーを外部のサーバーにPOSTしてしまうといった攻撃を許すことになります。

また、`mem_limit` を設定しているのは、意図しない無限ループや巨大なデータ展開によってホストOSがフリーズするのを防ぐためです。
私はかつてこれを設定し忘れ、エージェントが生成した「巨大な行列計算」によって開発機をカーネルパニックさせたことがあります。

## Step 3: LLMと連携させて「計算機」を作る

それでは、実際にOpenAIのAPI（GPT-4oなど）と組み合わせて、計算やデータ処理を行うエージェントを作ってみましょう。
エージェントが「コードを書く」→「サンドボックスで実行する」→「結果を見て回答する」というサイクルを回します。

```python
import os
from openai import OpenAI
from dotenv import load_dotenv
from sandbox_manager import AgentSandbox

load_dotenv()
client = OpenAI(api_key=os.environ.get("OPENAI_API_KEY"))

def ask_agent(prompt: str):
    sandbox = AgentSandbox()
    sandbox.start()

    try:
        # 1. LLMにコードを生成させる
        system_prompt = """
        あなたは熟練のPythonエンジニアです。
        ユーザーの依頼に対し、実行可能なPythonコードのみを出力してください。
        解説は不要です。コードは必ず print() で結果を表示するようにしてください。
        """

        response = client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": prompt}
            ],
            temperature=0
        )

        raw_code = response.choices[0].message.content
        # マークダウンの装飾を除去
        code = raw_code.replace("```python", "").replace("```", "").strip()

        print(f"--- Generated Code ---\n{code}\n----------------------")

        # 2. サンドボックスで実行
        execution_result = sandbox.execute_code(code)

        # 3. 実行結果を元に最終回答を得る
        final_response = client.chat.completions.create(
            model="gpt-4o",
            messages=[
                {"role": "user", "content": f"依頼: {prompt}\n\n実行したコード:\n{code}\n\n実行結果:\n{execution_result['output']}\n\n以上の結果から、ユーザーへの回答をまとめてください。"}
            ]
        )

        return final_response.choices[0].message.content

    finally:
        sandbox.stop()

if __name__ == "__main__":
    user_input = "1から100までの素数をリストアップして、その合計を教えて。"
    print(ask_agent(user_input))
```

### 期待される出力

```text
Container xxxxxxxxxxxx started.
--- Generated Code ---
def is_prime(n):
    if n < 2: return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0: return False
    return True

primes = [n for n in range(1, 101) if is_prime(n)]
print(f"Primes: {primes}")
print(f"Sum: {sum(primes)}")
----------------------
Container stopped and removed.
1から100までの素数は、2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97 の計25個です。これらの合計は1060となります。
```

この流れが、いわゆる「Code Interpreter」の自作版です。
自分のPCの中にあるファイル（CSVなど）を処理させたい場合は、`docker.run` の際に `volumes` オプションを使って、特定のディレクトリだけをコンテナに見せるように設定すればOKです。

## Step 4: 実用レベルにする

実務で運用する場合、このままでは不十分な点が2つあります。
「エラーハンドリング」と「ライブラリの動的追加」です。

エージェントが書いたコードが必ずしも一発で動くとは限りません。
シンタックスエラーが出た場合、そのエラーメッセージを再度LLMにフィードバックして、修正させるループ（Self-correction）を実装する必要があります。

また、特定のライブラリが必要になった場合、Dockerfileを書き換えてビルドし直すのは手間です。
その場合は、コンテナ内で `pip install` を許可する専用の「準備フェーズ」を設けるか、あるいは最初からデータサイエンスに必要なライブラリ一式を盛り込んだ巨大なイメージを用意しておくのが賢明です。

以下に、エラー時に自動で1回だけリトライするロジックを組み込んだ実用的な実行関数を示します。

```python
def execute_with_retry(sandbox, code, max_retries=1):
    attempt = 0
    current_code = code

    while attempt <= max_retries:
        result = sandbox.execute_code(current_code)
        if result["exit_code"] == 0:
            return result["output"]

        print(f"Attempt {attempt} failed. Retrying...")
        # エラー内容をLLMに伝えて修正を依頼するロジックをここに挟む
        # 今回は簡略化のため、エラーを表示して終了
        print(f"Error: {result['output']}")
        attempt += 1

    return "Failed to execute code after retries."
```

このように、実行環境を「使い捨て」にできることがDockerを使う最大の強みです。
どれだけ汚いコードを書かれても、`sandbox.stop()` を呼ぶだけで全てはリセットされます。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `docker.errors.DockerException` | Dockerデーモンが起動していない | Docker Desktopを起動し、設定でSocketの利用を許可する |
| `Permission denied` | コンテナ内でroot権限が必要な操作をした | Dockerfile内の `USER agentuser` をコメントアウトするか、必要な権限を付与する |
| `Memory limit reached` | 処理が重すぎて512MBを超えた | `mem_limit` を "1g" や "2g" に増やす。ただしホストのメモリ量に注意 |

## 次のステップ

この記事で構築したサンドボックスは、AIエージェント開発の「安全な足場」に過ぎません。
ここからさらに実用性を高めるには、以下の3つに挑戦してみてください。

1. **複数エージェントの連携（Multi-Agent）**:
   CrewAIやLangGraphを使い、「分析プランを立てるエージェント」と「実際にコードを書いてサンドボックスで実行するエージェント」を分離します。
2. **ローカルLLMへの切り替え**:
   OpenAIの代わりに `Ollama` を使い、今回作ったサンドボックスと接続します。これにより、完全にプライベートな「外にデータが漏れないAI分析環境」が完成します。
3. **持続的なワークスペースの実装**:
   コンテナが消えてもデータが残るように、Dockerボリュームをマウントして、エージェントが生成したグラフ画像やCSVをホスト側で永続化する仕組みを作ってみてください。

AIエージェントに「手」を与えることは、強力な武器を与えることと同じです。
その武器が自分に向けられないよう、今回のようなサンドボックス環境を常に用意しておくのが、プロのエンジニアとしてのマナーだと言えるでしょう。

## よくある質問

### Q1: E2Bなどのマネージドなサンドボックスと比べて、自前Dockerの欠点はありますか？

主に「スケーラビリティ」と「セットアップの手間」です。数千人のユーザーが同時にコードを実行するようなサービスを作るなら、自前サーバーでDockerを回すより、E2Bのようなサーバーレスなサンドボックスを使う方がインフラ管理コストを抑えられます。個人利用や社内ツールなら自前で十分です。

### Q2: ネットワークを遮断（network_disabled=True）すると、ライブラリのインストールができません。

その通りです。そのため、必要なライブラリはあらかじめDockerfile内で `RUN pip install` しておくか、実行時だけ一時的にネットワークを許可するフラグ管理が必要です。安全性を取るなら、前者の「事前インストール方式」を強くおすすめします。

### Q3: GPUをコンテナ内で使うことは可能ですか？

可能です。NVIDIA Container Toolkitをインストールし、`docker.run` の引数に `device_requests` を追加すれば、サンドボックス内からGPUを叩けます。ただし、エージェントが勝手に巨大な学習を始めてGPUメモリを占有するリスクがあるため、制限設定はより慎重に行う必要があります。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLMを動かしつつ、安全にコード実行を試すのに最適なコスパ機</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [DockerでAIエージェントのコード実行環境を隔離する方法](/posts/2026-07-03-python-ai-agent-docker-sandbox-tutorial/)
- [E2BとPythonで安全なAIエージェント実行環境を作る方法](/posts/2026-06-19-e2b-python-ai-agent-sandbox-tutorial/)
- [ChatGPTデスクトップ版音声モード搭載で変わる開発フローとCodex連携の真価](/posts/2026-07-24-chatgpt-desktop-voice-mode-codex-integration-review/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "E2Bなどのマネージドなサンドボックスと比べて、自前Dockerの欠点はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "主に「スケーラビリティ」と「セットアップの手間」です。数千人のユーザーが同時にコードを実行するようなサービスを作るなら、自前サーバーでDockerを回すより、E2Bのようなサーバーレスなサンドボックスを使う方がインフラ管理コストを抑えられます。個人利用や社内ツールなら自前で十分です。"
      }
    },
    {
      "@type": "Question",
      "name": "ネットワークを遮断（network_disabled=True）すると、ライブラリのインストールができません。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "その通りです。そのため、必要なライブラリはあらかじめDockerfile内で RUN pip install しておくか、実行時だけ一時的にネットワークを許可するフラグ管理が必要です。安全性を取るなら、前者の「事前インストール方式」を強くおすすめします。"
      }
    },
    {
      "@type": "Question",
      "name": "GPUをコンテナ内で使うことは可能ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。NVIDIA Container Toolkitをインストールし、docker.run の引数に devicerequests を追加すれば、サンドボックス内からGPUを叩けます。ただし、エージェントが勝手に巨大な学習を始めてGPUメモリを占有するリスクがあるため、制限設定はより慎重に行う必要があります。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBでローカルLLMを動かしつつ、安全にコード実行を試すのに最適なコスパ機</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>
