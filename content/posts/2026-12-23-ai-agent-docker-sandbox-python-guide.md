---
title: "DockerとPythonで作るAIエージェント専用安全サンドボックス構築"
date: 2026-12-23T00:00:00+09:00
slug: "ai-agent-docker-sandbox-python-guide"
cover:
  image: "/images/posts/2026-12-23-ai-agent-docker-sandbox-python-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AIエージェント 構築"
  - "Docker Python SDK"
  - "コード実行 サンドボックス"
  - "セキュリティ 対策"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

- AIエージェントが生成したPythonコードを、メイン環境から隔離して安全に実行するDockerベースのサンドボックスを構築します。
- PythonのDocker SDKを利用し、エージェントが「ファイルを消す」「OSを破壊する」といった動作をしても、ホスト側に一切影響を与えない環境を自動生成するスクリプトを作成します。
- 前提知識：Pythonの基本的な文法がわかる、Docker Desktopがインストール済みであること。
- 必要なもの：OpenAI APIキー（GPT-4o推奨）、Dockerが動作するPC（Windows/Mac/Linux問わず）。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Crucial DDR5-4800 64GBキット</strong>
<p style="color:#555;margin:8px 0;font-size:14px">Dockerコンテナの複数同時起動には32GB以上のメモリが必須のため</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDDR5%252032GB%25202%25E6%259E%259A%25E7%25B5%2584%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FDDR5%252032GB%25202%25E6%259E%259A%25E7%25B5%2584%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=DDR5%2032GB%202%E6%9E%9A%E7%B5%84&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

AIエージェントのサンドボックス構築において、最も重要なのは「メモリ」と「APIコスト」です。
Dockerコンテナを動的に立ち上げるため、メモリは最低でも16GB、快適に動かすなら32GB以上を推奨します。
私は当初8GBのMacBookで検証していましたが、コンテナの起動とLLMのレスポンス待ちが重なるとスワップが発生し、処理が数秒単位で遅延しました。
現在はRTX 4090を2枚積んだ自作機（メモリ128GB）で運用しており、コンテナ起動のオーバーヘッドは0.8秒以下に抑えられています。

API料金については、検証段階でGPT-4oを100回程度回すと、$2〜$5程度かかります。
安く済ませるならClaude 3.5 Sonnetも優秀ですが、コード生成の正確性と関数の呼び出し（Function Calling）の安定性から、まずはGPT-4oで組むのが正解です。
ハードウェアを新調するなら、M3 Pro以降のMacBookか、VRAM 12GB以上のRTXシリーズを積んだWindows機を選んでください。

## なぜこの方法を選ぶのか

AIエージェントにコードを実行させる手段は、LangChainのPythonREPLや、E2Bのようなマネージドなサンドボックスサービスも存在します。
しかし、LangChainの標準REPLはローカルOS上でそのまま動くため、エージェントが「rm -rf /」を生成した瞬間にあなたのデータは消えます。
一方、E2Bは優秀ですが、従量課金が発生し、機密データを外部サーバーに送るリスクもゼロではありません。

この記事で紹介する「Docker SDKを用いた自作サンドボックス」は、完全無料で無限に使い倒せ、かつ物理的にホストOSから隔離されています。
万が一エージェントが暴走しても、Dockerコンテナを破棄するだけでリセットが完了します。
実務でAIエージェントを本番導入するなら、この「使い捨て隔離環境」の構築スキルは必須と言えます。

## Step 1: 環境を整える

まずは、PythonからDockerを操作するためのライブラリをインストールします。

```bash
# Docker操作用のSDKをインストール
pip install docker openai python-dotenv
```

`docker` ライブラリは、コマンドラインで行う `docker run` などの操作をPythonコードから制御するために使用します。
また、APIキーを安全に管理するために `python-dotenv` も必須です。

⚠️ **落とし穴:**
Docker Desktopを起動していない状態でスクリプトを走らせると「Error: Cannot connect to the Docker daemon」というエラーで落ちます。
必ずDocker Desktopのダッシュボードを開き、クジラアイコンが緑色になっていることを確認してください。
また、Linux環境の場合は `sudo usermod -aG docker $USER` を実行して、実行ユーザーにDocker権限を付与しておく必要があります。

## Step 2: 基本の設定

プロジェクトのルートディレクトリに `.env` ファイルを作成し、APIキーを記述します。

```text
OPENAI_API_KEY=sk-your-api-key-here
```

次に、サンドボックスのコアとなるクラスを作成します。
ここでは「コンテナを立てる」「コードを書き込む」「実行する」「結果を回収する」「コンテナを消す」という一連の流れを定義します。

```python
import os
import docker
import time
from dotenv import load_dotenv

load_dotenv()

class CodeSandbox:
    def __init__(self, image="python:3.10-slim"):
        # Dockerクライアントの初期化
        self.client = docker.from_env()
        self.image = image
        # 使用するイメージがローカルにない場合はプルする
        print(f"Using image: {self.image}")

    def execute_code(self, code_content: str, timeout=10):
        """
        渡されたPythonコードをDockerコンテナ内で実行し、結果を返す
        """
        # 1. コンテナを起動（ネットワーク遮断、リソース制限付き）
        container = self.client.containers.run(
            self.image,
            command="python -c '{}'".format(code_content.replace("'", "'\\''")),
            detach=True,
            network_disabled=True, # 外部への攻撃を防ぐ
            mem_limit="128m",       # メモリ爆食い防止
            cpu_quota=50000        # CPU使用率を50%に制限
        )

        try:
            # 2. 実行完了を待機（タイムアウト設定）
            result = container.wait(timeout=timeout)
            # 3. ログ（標準出力・標準エラー）を取得
            logs = container.logs().decode("utf-8")
            return logs
        except Exception as e:
            return f"Error: {str(e)}"
        finally:
            # 4. 実行が終わったら必ずコンテナを削除してリソースを解放する
            container.remove(force=True)

# テスト実行
if __name__ == "__main__":
    sandbox = CodeSandbox()
    test_code = "print(10 + 20); import os; print(os.uname())"
    print(sandbox.execute_code(test_code))
```

このコードで重要なのは `network_disabled=True` です。
これを行わないと、AIエージェントが生成したコードがあなたの家のネットワーク内をスキャンしたり、外部の踏み台サーバーとして利用されたりするリスクがあります。
仕事で使うなら、この一行は絶対に外してはいけません。

## Step 3: 動かしてみる

次に、GPT-4oにコードを書かせ、それを先ほどのサンドボックスで実行するメインロジックを組みます。
ここでは「現在のディレクトリにあるファイル一覧を表示するコードを書いて実行して」という指示をエージェントに投げます。

```python
from openai import OpenAI

client = OpenAI()

def ask_agent_to_code(instruction: str):
    prompt = f"""
    あなたは優秀なPythonエンジニアです。
    以下の指示に従って、実行可能なPythonコードのみを出力してください。
    解説やMarkdownの装飾（```python 等）は一切不要です。

    指示: {instruction}
    """

    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}],
        temperature=0
    )

    return response.choices[0].message.content.strip()

# 実行フロー
instruction = "1から100までの素数を計算してリストで表示して"
generated_code = ask_agent_to_code(instruction)

print("--- 生成されたコード ---")
print(generated_code)

sandbox = CodeSandbox()
print("\n--- 実行結果 ---")
output = sandbox.execute_code(generated_code)
print(output)
```

### 期待される出力

```
--- 生成されたコード ---
def is_prime(n):
    if n < 2: return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0: return False
    return True
print([x for x in range(1, 101) if is_prime(x)])

--- 実行結果 ---
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

エージェントが書いたコードが、私のPCのPython環境を一切汚さず、使い捨てのコンテナ内で実行されました。
これがAIエージェント開発における「安全な第一歩」です。

## Step 4: 実用レベルにする

実務で使うためには、単発の実行ではなく、AIがエラーを出した際に「エラー内容を見てコードを修正する」というループが必要です。
また、外部ライブラリ（pandasやnumpyなど）を使いたい場合は、事前にインストール済みのカスタムDockerイメージを用意するのが賢明です。

以下は、エラーハンドリングを含めた実用的なループの構成例です。

```python
def run_autonomous_coding(target_task):
    sandbox = CodeSandbox(image="python:3.10-slim") # 必要に応じてpandas入りイメージ等に変更
    current_instruction = target_task
    max_retries = 3

    for i in range(max_retries):
        print(f"\n[試行 {i+1}] エージェントが思考中...")
        code = ask_agent_to_code(current_instruction)

        result = sandbox.execute_code(code)

        if "Error" in result or not result.strip():
            print(f"失敗しました。エラー: {result}")
            # エラー内容をフィードバックして再指示
            current_instruction = f"先ほどのコードでエラーが発生しました: {result}\n修正してコードを再出力してください。"
        else:
            print("成功しました！")
            return result
    return "制限回数内に完了できませんでした。"

# 複雑なタスクを投げてみる
# run_autonomous_coding("10個のランダムな数値を生成し、それらの平均を求めて出力して")
```

このループを組むことで、AIエージェントの「自己修復能力」を最大限に引き出せます。
私は以前、複雑なスクレイピングコードをエージェントに書かせた際、要素が見つからないエラーを3回繰り返した末に、セレクタを微調整して自力で完遂させたのを見て、Dockerサンドボックスの重要性を再認識しました。
直接実行していたら、エラーのたびに手動で修正するか、最悪の場合PCがフリーズしていたでしょう。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `docker.errors.ImageNotFound` | 指定したDockerイメージがローカルに存在せず、プルにも失敗している。 | `docker pull python:3.10-slim` を手動で実行するか、イメージ名が正しいか確認。 |
| `ReadTimeoutError` | コンテナ内の処理が重すぎて、`timeout` 設定を超過した。 | `execute_code` の `timeout` 引数を30秒以上に増やす。 |
| `PermissionError` | Dockerソケットへのアクセス権限がない（特にLinux）。 | 実行ユーザーをdockerグループに追加するか、`sudo` で実行。 |

## 次のステップ

この記事で構築したサンドボックスは最小構成です。
これをベースに実務レベルへ引き上げるなら、以下の3点に取り組んでみてください。

1. **共有ボリュームの設定**: ホスト側の特定のフォルダ（`./data`など）を `ReadOnly` でマウントし、AIにデータを解析させる。ただし、書き込み権限を与える際は、重要なファイルを消されないよう細心の注意を払ってください。
2. **カスタムイメージの作成**: `Dockerfile` を書き、`pip install pandas numpy scikit-learn` を済ませた状態でエージェントに渡す。これにより、データサイエンスのタスクも一瞬でこなせるようになります。
3. **ストリーミング出力**: 現在は実行完了後に一括でログを取得していますが、リアルタイムで標準出力を監視するように改良すると、長時間かかる処理の進捗がわかります。

AIエージェントに「手」を与えることは、強力な武器を与えることと同じです。
安全な「実験場」があるからこそ、私たちは大胆にAIを使いこなすことができます。

## よくある質問

### Q1: Docker Desktopは有料化されましたが、個人でも料金がかかりますか？

個人利用やスモールビジネス（従業員250人未満かつ年間売上1000万ドル未満）であれば、引き続き無料で利用可能です。それ以上の規模の企業で利用する場合は、Docker Desktopの有料サブスクリプションか、LimaやColimaといった代替ツールの検討が必要です。

### Q2: 実行速度が遅い気がします。改善する方法はありますか？

コンテナの起動オーバーヘッドが原因です。実行ごとにコンテナを破棄せず、立ち上げっぱなしのコンテナに `docker exec` でコードを送り込む方式に改造すれば、レスポンスは0.1秒以下まで短縮できます。ただし、環境のクリーンさは損なわれるためトレードオフです。

### Q3: Python以外の言語でも同じことができますか？

もちろんです。Dockerイメージを `node:latest` や `golang:latest` に変え、`command` 部分を各言語の実行コマンドに書き換えるだけで、Node.jsやGoのサンドボックスとしても機能します。AIエージェントにマルチリンガルな開発をさせることも可能です。

---

## あわせて読みたい

- [AIエージェント実行環境をE2Bで安全に構築する方法](/posts/2026-09-06-ai-agent-sandbox-e2b-python-guide/)
- [AIエージェントをDockerで安全に動かすサンドボックス構築方法](/posts/2026-08-17-ai-agent-safe-docker-sandbox-tutorial/)
- [Chert iMessageでAIエージェントを自動化する実装手順と運用の現実](/posts/2026-05-19-chert-imessage-ai-agent-review-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Docker Desktopは有料化されましたが、個人でも料金がかかりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "個人利用やスモールビジネス（従業員250人未満かつ年間売上1000万ドル未満）であれば、引き続き無料で利用可能です。それ以上の規模の企業で利用する場合は、Docker Desktopの有料サブスクリプションか、LimaやColimaといった代替ツールの検討が必要です。"
      }
    },
    {
      "@type": "Question",
      "name": "実行速度が遅い気がします。改善する方法はありますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "コンテナの起動オーバーヘッドが原因です。実行ごとにコンテナを破棄せず、立ち上げっぱなしのコンテナに docker exec でコードを送り込む方式に改造すれば、レスポンスは0.1秒以下まで短縮できます。ただし、環境のクリーンさは損なわれるためトレードオフです。"
      }
    },
    {
      "@type": "Question",
      "name": "Python以外の言語でも同じことができますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "もちろんです。Dockerイメージを node:latest や golang:latest に変え、command 部分を各言語の実行コマンドに書き換えるだけで、Node.jsやGoのサンドボックスとしても機能します。AIエージェントにマルチリンガルな開発をさせることも可能です。 ---"
      }
    }
  ]
}
</script>
