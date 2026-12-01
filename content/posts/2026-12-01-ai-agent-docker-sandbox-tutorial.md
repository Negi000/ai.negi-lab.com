---
title: "AIエージェントの安全な実行環境をDockerサンドボックスで構築する方法"
date: 2026-12-01T00:00:00+09:00
slug: "ai-agent-docker-sandbox-tutorial"
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "AI Sandbox"
  - "Docker Python"
  - "AIエージェント 安全性"
  - "コードインタープリター 自作"
---
**所要時間:** 約30分 | **難易度:** ★★★☆☆

## この記事で作るもの

AIが生成したPythonコードを、ホストOSから完全に隔離されたDockerコンテナ内で安全に実行し、実行結果や生成ファイルを回収するシステムを作ります。

- AIエージェントに任意のコードを実行させるための安全な土台
- Pythonの`docker`ライブラリを使用したコンテナ制御スクリプト
- 生成されたグラフ画像などのファイルをコンテナから取り出す仕組み

前提知識として、Pythonの基本的な文法と、Dockerの概念（イメージとコンテナの違い）を理解している必要があります。

## 先に確認するスペック・料金

この構築にはDockerが動く環境が必須です。WindowsならDocker Desktop、MacならDocker DesktopかOrbStack、LinuxならDocker Engineを用意してください。

AIモデルにはOpenAIのGPT-4o（あるいはClaude 3.5 Sonnet）を使用します。1回の実行あたり、トークン料金として$0.01〜$0.05（約1.5円〜7円）程度かかりますが、検証レベルなら数百円のデポジットがあれば十分です。

ハードウェアについては、コードの「実行」だけであれば、ノートPCの標準的なスペック（CPU 4コア、メモリ8GB以上）で動きます。ただし、AIに重いデータ分析をさせるなら、メモリは16GB以上あると安心です。私の環境ではRTX 4090搭載のUbuntuサーバー上で、推論はAPI、実行はローカルDockerという構成で運用していますが、レスポンスの快適さが段違いです。

## なぜこの方法を選ぶのか

AIエージェントにコード実行権限を与える際、最も避けるべきは「ホストOSでの直接実行」です。AIが「ファイルをすべて削除する」コードを生成する可能性はゼロではありませんし、悪意のあるプロンプト・インジェクションによって、機密情報が外部に送信されるリスクもあります。

E2Bのようなクラウド型のサンドボックスサービスもありますが、あえて自前のDocker環境を作る理由は「コスト」と「プライバシー」です。自前であれば実行回数による課金を気にせず、1日中エージェントを回し続けられます。また、機密性の高いデータを扱う場合、外部のサンドボックスにデータを渡したくないという実務上の要求にも応えられます。

## Step 1: 環境を整える

まずは、PythonからDockerを操作するためのライブラリをインストールします。

```bash
pip install docker openai python-dotenv
```

`docker`はPythonからコンテナの起動・停止を行うための公式ライブラリです。`python-dotenv`はAPIキーを安全に管理するために使います。

次に、実行環境となるDockerイメージを作成します。AIが自由にライブラリを使えるよう、データ分析でよく使うパッケージをあらかじめ含めた専用イメージを作っておくのがコツです。

プロジェクトのルートディレクトリに `Dockerfile` を作成してください。

```dockerfile
# 軽量なPythonイメージをベースにする
FROM python:3.11-slim

# 実行に必要な最小限のライブラリをインストール
# ここにないものはAIがその場でインストールできるようにするのもアリ
RUN pip install --no-cache-dir pandas matplotlib numpy seaborn

# 作業ディレクトリの設定
WORKDIR /workspace
```

このイメージをビルドします。

```bash
docker build -t ai-sandbox:latest .
```

⚠️ **落とし穴:**
WindowsやMacでDocker Desktopを使っている場合、Docker Engineが起動していないとPython側で「ConnectionError」が出ます。必ずダッシュボードを開いてクジラが泳いでいる（起動している）ことを確認してください。

## Step 2: 基本の設定

次に、PythonスクリプトからDockerを呼び出し、AIにコードを書かせる準備をします。`.env`ファイルを作成し、OpenAIのAPIキーを記述しておいてください。

```python
import os
import docker
import time
from openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

# Dockerクライアントの初期化
# デフォルトの設定でローカルのDockerデーモンに接続します
client = docker.from_env()

# OpenAIクライアントの初期化
ai_client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

def run_code_in_sandbox(code: str):
    """
    指定されたコードをDockerコンテナ内で実行し、標準出力を返す
    """
    container = None
    try:
        # コンテナの起動
        # mem_limitでメモリ消費を制限し、network_disabledで外部通信を遮断するのが安全の鉄則
        container = client.containers.run(
            image="ai-sandbox:latest",
            command=f"python -c \"{code}\"",
            detach=True,
            mem_limit="256m",
            network_disabled=True,
            stderr=True,
            stdout=True
        )

        # 実行完了を待機（タイムアウト設定は必須）
        # 無限ループするコードを生成された際、ホストのリソースを守るためです
        result = container.wait(timeout=30)

        logs = container.logs().decode("utf-8")
        return logs

    except Exception as e:
        return f"Error: {str(e)}"

    finally:
        # 実行が終わったら必ずコンテナを削除する
        # これを忘れると、実行のたびに不要なコンテナが溜まりディスクを圧迫します
        if container:
            container.remove(force=True)
```

このコードの肝は `network_disabled=True` です。これにより、AIが生成したコードが勝手に外部サーバーへデータを送信（データ漏洩）するのを物理的に防げます。

## Step 3: 動かしてみる

実際にAIにコードを書かせ、それをサンドボックスで動かしてみましょう。

```python
def ask_ai_and_run(prompt: str):
    # AIにコードだけを出力させるためのシステムプロンプト
    system_prompt = "あなたはPythonエンジニアです。回答はPythonコードのみを出力し、解説は一切不要です。コードブロック記法も使わないでください。"

    response = ai_client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": prompt}
        ]
    )

    generated_code = response.choices[0].message.content
    print(f"--- 生成されたコード ---\n{generated_code}\n------------------------")

    output = run_code_in_sandbox(generated_code)
    print(f"--- 実行結果 ---\n{output}")

# テスト実行
ask_ai_and_run("1から100までの素数を計算して表示して")
```

### 期待される出力

```
--- 生成されたコード ---
def is_prime(n):
    if n < 2: return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0: return False
    return True

print([i for i in range(1, 101) if is_prime(i)])

--- 実行結果 ---
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

正常に動きました。AIが書いたコードが、あなたのPCのメイン環境を汚すことなく、隔離されたコンテナの中だけで完結して実行されています。

## Step 4: 実用レベルにする

実務では、単に文字を出力するだけでなく「グラフ画像を作成して保存する」といったファイルのやり取りが必要になります。Dockerの「ボリュームマウント」機能を使って、コンテナ内の特定のディレクトリをホスト側と共有させます。

また、AIが「ライブラリが足りない」というエラーを出した際に、自動で修正させるループ（自己修正機能）も追加します。

```python
import tempfile
from pathlib import Path

def run_advanced_agent(instruction: str):
    # 作業用の一時ディレクトリを作成
    with tempfile.TemporaryDirectory() as tmp_dir:
        tmp_path = Path(tmp_dir)

        # 修正ループ（最大3回）
        feedback = ""
        for i in range(3):
            prompt = instruction
            if feedback:
                prompt += f"\n\n前回の実行で以下のエラーが出ました。修正してください：\n{feedback}"

            response = ai_client.chat.completions.create(
                model="gpt-4o",
                messages=[
                    {"role": "system", "content": "Pythonコードのみを出力してください。ファイルは /workspace/output/ に保存してください。"},
                    {"role": "user", "content": prompt}
                ]
            )
            code = response.choices[0].message.content

            # コンテナ実行（ディレクトリをマウント）
            try:
                container = client.containers.run(
                    image="ai-sandbox:latest",
                    command=f"python -c \"{code}\"",
                    volumes={str(tmp_path): {'bind': '/workspace/output', 'mode': 'rw'}},
                    working_dir="/workspace",
                    mem_limit="512m",
                    detach=True
                )

                status = container.wait(timeout=60)
                logs = container.logs().decode("utf-8")

                if status['StatusCode'] == 0:
                    print("実行成功！")
                    # 保存されたファイルを確認
                    files = list(tmp_path.glob("*"))
                    print(f"生成されたファイル: {[f.name for f in files]}")
                    return logs, files
                else:
                    feedback = logs
                    print(f"試行 {i+1} 失敗。修正を依頼します...")

            finally:
                if 'container' in locals():
                    container.remove(force=True)

# 実行：グラフを作成させる
run_advanced_agent("サイン波のグラフを描画して、sin_wave.pngとして保存してください。")
```

このコードでは `volumes` 設定により、コンテナ内の `/workspace/output` に保存されたファイルが、ホスト側の一時ディレクトリに自動的に現れます。これで、AIにデータ分析を丸投げして、結果の画像だけを受け取る準備が整いました。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Permission denied (Docker) | 実行ユーザーにDocker操作権限がない | `sudo usermod -aG docker $USER` を実行して再ログイン |
| ModuleNotFoundError | コンテナ内に必要なライブラリがない | Dockerfileに `pip install` を追加して再ビルドする |
| Container timeout | 処理が重すぎるか無限ループ | `timeout` 秒数を増やすか、AIに効率的なコードを書くよう指示する |

## 次のステップ

サンドボックスが動くようになったら、次は「ツール利用（Tool Use / Function Calling）」と組み合わせてみてください。たとえば、AIが「ここは計算が必要だ」と判断した時だけこのサンドボックスを呼び出すように設計すると、AIエージェントの実用性が一気に跳ね上がります。

私は現在、この仕組みをさらに拡張して、複数のコンテナを連携させる「マルチエージェント・デバッグ環境」を構築しています。1つのAIがコードを書き、別のAIがサンドボックスの結果を見てテストコードを書く。これを回すだけで、バグのないスクリプトが自動生成される光景は、エンジニアとして少し恐ろしくもあり、最高に刺激的です。

ぜひ、今回作った環境で「自分専用のデータ分析官」を育ててみてください。

## よくある質問

### Q1: Docker Desktopを有料版にする必要はありますか？

個人利用や小規模な企業（従業員250人未満かつ年間売上1,000万ドル未満）であれば、Docker Desktopの無料版（Personal）で問題ありません。それ以上の規模であれば、有料プランか、オープンソースの代替手段（Rancher Desktopなど）を検討してください。

### Q2: GPUをコンテナ内から使うことはできますか？

可能です。NVIDIA Container Toolkitをインストールし、Python側で `device_requests` オプションを指定すれば、コンテナ内のAIにローカルGPUを叩かせることもできます。画像処理の高速化などに有効です。

### Q3: セキュリティはこれで完璧ですか？

Dockerは強力な隔離手段ですが、100%ではありません。コンテナ・エスケープという脆弱性が稀に発見されます。極めて機密性の高い環境では、gVisorやKata Containersといった、より隔離強度の高いランタイムをDockerと組み合わせて使うことをおすすめします。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLMとDockerを同時に動かす入門用に最適</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [PythonとDockerで作るAIエージェント用安全実行サンドボックス構築ガイド](/posts/2026-11-01-python-docker-ai-agent-sandbox-guide/)
- [AIエージェント専用サンドボックスE2Bの使い方入門](/posts/2026-09-11-e2b-ai-agent-sandbox-tutorial-python/)
- [InstaVM レビュー：AIエージェントに「安全な肉体」を与える高速サンドボックス環境](/posts/2026-05-22-instavm-review-ai-agent-sandbox/)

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
        "text": "個人利用や小規模な企業（従業員250人未満かつ年間売上1,000万ドル未満）であれば、Docker Desktopの無料版（Personal）で問題ありません。それ以上の規模であれば、有料プランか、オープンソースの代替手段（Rancher Desktopなど）を検討してください。"
      }
    },
    {
      "@type": "Question",
      "name": "GPUをコンテナ内から使うことはできますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。NVIDIA Container Toolkitをインストールし、Python側で devicerequests オプションを指定すれば、コンテナ内のAIにローカルGPUを叩かせることもできます。画像処理の高速化などに有効です。"
      }
    },
    {
      "@type": "Question",
      "name": "セキュリティはこれで完璧ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Dockerは強力な隔離手段ですが、100%ではありません。コンテナ・エスケープという脆弱性が稀に発見されます。極めて機密性の高い環境では、gVisorやKata Containersといった、より隔離強度の高いランタイムをDockerと組み合わせて使うことをおすすめします。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBでローカルLLMとDockerを同時に動かす入門用に最適</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>
