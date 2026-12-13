---
draft: true
title: "OllamaとOpen WebUIでプライベートなローカルLLM環境を構築する方法"
date: 2026-12-13T00:00:00+09:00
slug: "ollama-open-webui-local-llm-tutorial"
cover:
  image: "/images/posts/2026-12-13-ollama-open-webui-local-llm-tutorial.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "ローカルLLM RAG"
  - "Llama 3.1 日本語"
---
**所要時間:** 約20分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- インターネット接続不要で、ChatGPTと同等の操作感を持つ自分専用のAIチャット環境
- Ollamaをバックエンド、Open WebUIをフロントエンドとした、Dockerベースの完結したシステム
- 外部にデータが漏洩しない、完全にローカルで動作するRAG（文書読み込み）対応環境

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GB搭載で、Llama 3.1等の8Bモデルを高速動作させるのに最もコスパが良い</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

ローカルLLMの快適さは、CPUではなく「GPUのVRAM（ビデオメモリ）」で決まります。
私がメイン機（RTX 4090 24GB ×2）で検証した結論として、最低でもVRAM 8GB、快適さを求めるなら12GB〜16GBは欲しいところです。

Windowsユーザーであれば、現時点での最適解はRTX 4060 Ti 16GB版です。
これならLlama 3.1 8B（80億パラメータ）が高速に動くだけでなく、少し工夫すれば70Bの量子化モデルも動かせます。
Macユーザーなら、メモリ（ユニファイドメモリ）が32GB以上のM2/M3モデルがあれば理想的です。

ハードウェアさえあれば、ソフトウェアはすべて無料です。
クラウドLLM（GPT-4等）に月額$20払うのをやめれば、1年でハードウェア代の一部が回収できる計算になります。
電気代はRTX 4090をフル稼働させても月数百円〜数千円の増加で収まります。

## なぜこの方法を選ぶのか

ローカルLLMを動かす手段は、LM StudioやJanなど他にもあります。
しかし、私は「Ollama + Open WebUI」の組み合わせが実務において最強だと判断しました。

理由は、Open WebUIが「もっともChatGPTに近いUI」を提供しており、かつ複数のユーザー管理やRAG機能（PDFの読み込み等）が標準で備わっているからです。
APIサーバーとしての機能はOllamaが完璧にこなしてくれるため、Pythonから自作スクリプトを連携させるのも容易です。
開発環境としてだけでなく、チーム内で共有する「AIサーバー」としても転用できる拡張性が、他のスタンドアロン型アプリにはない強みです。

## Step 1: Ollamaのインストール

まずは推論エンジンとなるOllamaを導入します。
これはLLMを動かすための「バックエンド」になります。

公式サイト（ollama.com）からインストーラーをダウンロードし、実行してください。

```bash
# インストール確認（ターミナルまたはコマンドプロンプトで実行）
ollama --version
```

「ollama version is 0.3.x」のように表示されれば成功です。
Ollamaはバックグラウンドで常駐し、モデルのダウンロードや実行を管理してくれます。

⚠️ **落とし穴:**
Windowsの場合、インストール後にシステムトレイ（右下のアイコン）にOllamaがいるか確認してください。
もしプロキシ環境下で作業している場合、環境変数の設定をしないとモデルのダウンロードに失敗します。
その場合は「環境変数の編集」から `HTTPS_PROXY` を設定した上で、Ollamaを再起動する必要があります。

## Step 2: Docker環境の準備

Open WebUIを動かすにはDockerが必要です。
なぜ直接インストールせずDockerを使うのか。それは依存関係の衝突を避け、ボタン一つで環境を破棄・再現できるようにするためです。

Windowsなら「Docker Desktop」、Macなら「OrbStack」か「Docker Desktop」をインストールしてください。

```bash
# Dockerが動いているか確認
docker info
```

⚠️ **落とし穴:**
Windowsユーザーは、Dockerの設定（Settings > General）で「Use the WSL 2 based engine」にチェックが入っていることを必ず確認してください。
これが入っていないとGPUが認識されず、生成速度が極端に遅くなります。

## Step 3: Open WebUIを起動する

いよいよフロントエンドを立ち上げます。
Ollamaと通信できるように設定したDockerコマンドを実行します。

```bash
docker run -d -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

各設定の意味を解説します：
- `-p 3000:8080`: PCのブラウザから `localhost:3000` でアクセスできるようにします。
- `--add-host=...`: Dockerコンテナの中から、ホストPCで動いているOllamaを見つけるための設定です。
- `-v open-webui:/app/backend/data`: チャット履歴や設定を保存する「倉庫」を作ります。これがないと、Dockerを再起動するたびに履歴が消えます。

コマンド実行後、ブラウザで `http://localhost:3000` を開きます。
最初のユーザー登録はオフラインで行われるため、適当な名前とメールアドレスでアカウントを作成してください。
このデータは自分のPC内にのみ保存されます。

## Step 4: モデルのダウンロードと実用設定

ログインしたら、左下のユーザー名をクリックし、「設定 > モデル」から使いたいモデルをダウンロードします。

まずは「Llama3.1:8b」か、日本語に強い「Gemma-2-9b-it」を入力してダウンロードしてください。

### 動作確認用のPythonスクリプト

UIだけでなく、プログラムからこのローカル環境を叩けるようにしておくと、業務自動化に役立ちます。

```python
import requests
import json

def chat_with_local_llm(prompt):
    # Ollamaの標準APIエンドポイント
    url = "http://localhost:11434/api/generate"

    data = {
        "model": "llama3.1:8b",
        "prompt": prompt,
        "stream": False # 結論をまとめて受け取る
    }

    try:
        response = requests.post(url, json=data)
        response.raise_for_status()
        return response.json()['response']
    except Exception as e:
        return f"エラーが発生しました: {e}"

# 実行
if __name__ == "__main__":
    result = chat_with_local_llm("ローカルLLMを導入する最大のメリットを3点教えて。")
    print(result)
```

### 期待される出力

```
1. セキュリティ：データが外部サーバーに送信されないため、機密情報を扱える。
2. コスト：API利用料が発生せず、ハードウェアの電気代のみで無制限に利用できる。
3. カスタマイズ性：プロンプトやモデルのパラメータを制限なく調整できる。
```

## 実用レベルにするための調整

Open WebUIには「RAG（検索拡張生成）」機能が標準搭載されています。
チャット欄にPDFやテキストファイルをドラッグ＆ドロップし、プロンプトで `#` を入力してファイルを選択してください。
これで、社内規定や技術ドキュメントに基づいた回答をローカルで生成できます。

また、設定から「Web Search」を有効にすれば、ローカルLLMでありながら最新の情報をネットから拾ってきて要約させることも可能です（この場合はインターネット接続が必要になります）。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Connection refused` | Ollamaが起動していない | タスクバーを確認し、Ollamaを起動する |
| 生成速度が1文字/秒以下 | GPUが使われていない | DockerのGPUパススルー設定またはWSL2の設定を見直す |
| モデルがダウンロードできない | プロキシまたはディスク不足 | `HTTPS_PROXY`の設定を確認するか、空き容量を確保 |

## 次のステップ

この環境が整ったら、次は「プロンプトエンジニアリング」よりも「モデルの使い分け」を意識してみてください。
論理的な思考が必要なときは Llama 3.1、日本語の自然な文章が欲しいときは Gemma 2、コード生成なら DeepSeek-Coder など、用途に合わせてモデルを切り替えるのがローカル運用の醍醐味です。

さらに、Open WebUIの「Functions」機能を使えば、特定のキーワードに反応してPythonスクリプトを実行させるような「エージェント機能」も実装できます。
ここまで来れば、商用のAIサービスに依存せず、独自のAI基盤を構築したと言えるでしょう。

## よくある質問

### Q1: グラボがないノートPCでも動きますか？

動きますが、速度は期待できません。CPUのみの場合、8Bクラスのモデルで1秒間に1〜2文字程度の生成速度になります。実用性を求めるなら、外付けGPUかApple Silicon搭載Macへの移行を推奨します。

### Q2: 会社で使ってもセキュリティ的に大丈夫ですか？

はい、今回構築した環境はモデルのダウンロード時以外、外部と通信しません。Open WebUIの設定でテレメトリをオフにすれば、入力したプロンプトが外部に送信されることは一切ありません。

### Q3: モデルを削除するにはどうすればいいですか？

ターミナルから `ollama rm モデル名` を実行するか、Open WebUIの設定画面から削除できます。ローカルLLMはディスク容量を食う（1モデル4GB〜50GB）ので、こまめな管理が必要です。

---

## あわせて読みたい

- [OllamaとOpen WebUIで自分専用のローカルLLM環境を作る方法](/posts/2026-09-02-ollama-open-webui-local-llm-setup-guide/)
- [OllamaとOpen WebUIで自分専用のローカルLLM環境を作る方法](/posts/2026-06-16-ollama-open-webui-local-llm-guide/)
- [OllamaとOpen WebUIで手元のPDFを検索する：ローカルRAG入門](/posts/2026-09-17-ollama-openwebui-rag-tutorial-local-ai/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "グラボがないノートPCでも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きますが、速度は期待できません。CPUのみの場合、8Bクラスのモデルで1秒間に1〜2文字程度の生成速度になります。実用性を求めるなら、外付けGPUかApple Silicon搭載Macへの移行を推奨します。"
      }
    },
    {
      "@type": "Question",
      "name": "会社で使ってもセキュリティ的に大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、今回構築した環境はモデルのダウンロード時以外、外部と通信しません。Open WebUIの設定でテレメトリをオフにすれば、入力したプロンプトが外部に送信されることは一切ありません。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルを削除するにはどうすればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "ターミナルから ollama rm モデル名 を実行するか、Open WebUIの設定画面から削除できます。ローカルLLMはディスク容量を食う（1モデル4GB〜50GB）ので、こまめな管理が必要です。 ---"
      }
    }
  ]
}
</script>
