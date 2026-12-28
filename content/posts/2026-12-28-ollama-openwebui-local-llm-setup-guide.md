---
title: "OllamaとOpen WebUIで自分専用のローカルLLM環境を構築する方法"
date: 2026-12-28T00:00:00+09:00
slug: "ollama-openwebui-local-llm-setup-guide"
cover:
  image: "/images/posts/2026-12-28-ollama-openwebui-local-llm-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "ローカルLLM RAG"
  - "自宅サーバー AI"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- プライバシーを完全に保護した状態で、ChatGPTと同等の操作感を持つローカルAIチャット環境を構築します。
- 自分のPC内にLlama 3やGemma 2といった最新モデルを搭載し、ネット断絶時でも動作する環境を完成させます。
- 前提知識として、基本的なコマンド操作（ターミナルやコマンドプロンプト）とDockerの概念を知っている必要があります。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GB搭載で、中規模モデルも余裕を持って動かせるローカルLLM入門の最適解</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

ローカルLLMを動かす上で、CPUよりも圧倒的に重要なのがGPUのVRAM（ビデオメモリ）容量です。
結論から言うと、快適に動かしたいなら最低でもVRAM 8GB、本格的に使うなら12GB〜16GB以上を推奨します。
VRAMが足りないとメインメモリ（RAM）にスワップされますが、生成速度が1/10以下に落ちてしまい、実用には耐えません。

WindowsユーザーならRTX 3060 12GB版が、コストパフォーマンスの面で最も賢い選択肢になります。
Macユーザーの場合、Apple Silicon（M1/M2/M3）のユニファイドメモリがVRAMとして機能するため、メモリ16GB以上のモデルであれば非常に高速に動作します。
料金については、一度ハードウェアを揃えてしまえば、API利用料のような従量課金は一切発生せず、かかるのは電気代のみです。
私のRTX 4090 2枚挿し環境では、フル稼働させると電子レンジを使っているような電力を消費しますが、小規模なモデルなら月数百円程度の電気代増で収まります。

## なぜこの方法を選ぶのか

ローカルLLMを動かす手段には「LM Studio」や「GPT4All」といったデスクトップアプリも存在します。
しかし、あえて「Ollama + Open WebUI」という構成を選ぶ理由は、拡張性と本物感にあります。
Open WebUIは、その名の通りChatGPTに限りなく近いUIを提供しており、複数のユーザー管理や、PDFを読み込ませるRAG（検索拡張生成）機能が標準で備わっています。

また、Ollamaはバックエンドとして非常に優秀で、APIサーバーとして機能するため、後から自作のPythonスクリプトやCursorなどのエディタと連携させるのが容易です。
単なる「アプリでお試し」で終わらせず、業務システムの一部としてLLMを組み込むための第一歩として、この組み合わせがベストな選択肢だと断言します。

## Step 1: 環境を整える

まずはバックエンドとなるOllamaをインストールします。
OllamaはLLMの実行エンジンであり、これ単体でも動作しますが、基本はコマンドライン操作になります。

公式ページ（ollama.com）からインストーラーをダウンロードして実行してください。
Linuxの場合は、以下のコマンドひとつで完了します。

```bash
# Ollamaのインストールコマンド
curl -fsSL https://ollama.com/install.sh | sh
```

インストール後、正しくGPUを認識しているか確認するために、軽量なモデルを一つ動かしてみます。

```bash
# Llama 3 (8B) モデルをダウンロードして起動
ollama run llama3
```

ここで文字を入力して返答が来れば成功です。
終了するには `/bye` と入力します。

落とし穴: Windows環境でWSL2を使っている場合、GPUを認識させるために「NVIDIA Container Toolkit」の設定が必要になることがあります。インストーラー版のOllamaを使えばこの問題は回避しやすいですが、Docker経由で動かす場合は必ずGPUドライバが最新であることを確認してください。

## Step 2: 基本の設定

次に、Webブラウザから操作するための「Open WebUI」をDockerで立ち上げます。
なぜDockerを使うかというと、Open WebUIが必要とする膨大なライブラリ群でメインOSの環境を汚さないため、そしてアップデートをコマンド一つで終わらせるためです。

以下の `docker-compose.yml` ファイルを適当なディレクトリに作成してください。

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: always
    ports:
      - "3000:8080"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    volumes:
      - open-webui:/app/backend/data
    environment:
      - 'OLLAMA_BASE_URL=http://host.docker.internal:11434'

volumes:
  open-webui:
```

ここで重要なのが `extra_hosts` と `OLLAMA_BASE_URL` の設定です。
Dockerコンテナの中から、ホストマシン側で動いているOllama（ポート11434）を参照できるようにするためにこの設定を入れています。
これを行わないと、コンテナが「Ollamaがどこにいるかわからない」という状態になり、接続エラーが発生します。

設定ファイルを保存したら、以下のコマンドで起動します。

```bash
docker compose up -d
```

## Step 3: 動かしてみる

ブラウザを開き、 `http://localhost:3000` にアクセスしてください。
最初のアクセスではアカウント作成を求められます。
「ローカルなのにアカウント？」と思うかもしれませんが、これは複数のユーザーで環境を共有する場合の管理用です。
データはすべて自分のPC内に保存されるので、適当な名前とメールアドレスで登録してログインしてください。

ログイン後、画面上部のモデル選択メニューをクリックします。
もしモデルが表示されていなければ、設定（歯車アイコン）→「Models」から、モデル名（例: `llama3` や `gemma2:9b`）を入力してダウンロードボタンを押します。

### 期待される出力

チャット画面で「こんにちは、自己紹介してください」と入力すると、以下のような反応が返ってきます。

```
こんにちは！私はLlama 3という大規模言語モデルです。
Metaによってトレーニングされました。
あなたのPC上で、プライバシーを保ったまま動作しています。
何かお手伝いできることはありますか？
```

レスポンス速度に注目してください。
1秒間に10トークン以上出ていれば、実務でストレスなく使えるレベルです。
もし1文字ずつゆっくりしか出てこない場合は、GPUではなくCPUで動いてしまっている可能性が高いです。

## Step 4: 実用レベルにする

単にチャットするだけならChatGPTで十分です。
ローカル環境ならではの強みを活かすために、RAG（Documents機能）を活用しましょう。

Open WebUIの画面左下にある「Documents」メニューから、手持ちのPDFやテキストファイルをアップロードしてください。
その後、チャット画面で `#`（ハッシュ）を入力すると、アップロードしたドキュメントを選択できます。

```text
#社内規定.pdf について教えて。副業は禁止されていますか？
```

このように入力すると、AIがドキュメント内を検索し、その内容に基づいて回答を生成します。
機密性の高い社内文書や個人情報を、外部サーバーに一切送信することなくAIに解析させることができる。
これが、SIerの現場でもローカルLLM環境が強く求められる最大の理由です。

さらに実務で使うなら、特定の役割（プロンプト）を固定した「Modelfiles」を作成するのも手です。
例えば、「Pythonコードのレビューに特化したエンジニア」や「英文をビジネスメールに直す翻訳機」などをUI上で自作し、保存しておくことができます。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Connection Error | DockerからOllamaが見えていない | `OLLAMA_BASE_URL` が正しく設定されているか確認 |
| 生成速度が異常に遅い | GPUではなくCPUで動作している | Ollamaの設定でGPUが認識されているか、VRAM容量が足りているか確認 |
| モデルがダウンロードできない | プロキシやファイアウォールの制限 | `ollama serve` を実行している端末のネット接続を確認 |

## 次のステップ

環境が整ったら、次は「どのモデルが自分の用途に合うか」を試すフェーズです。
日本語能力を重視するなら、CyberAgentが公開しているモデルや、GoogleのGemma 2を試してみてください。
特にGemma 2 9Bは、私の検証ではLlama 3 8Bよりも日本語のニュアンスを正確に捉える傾向があります。

また、Open WebUIの「Functions」機能を使えば、AIに特定のPythonスクリプトを実行させることも可能です。
例えば「現在の株価を取得してグラフにする」といった、ChatGPTのAdvanced Data Analysisのような機能をローカルで再現できます。
このあたりを触り始めると、もはや高額なサブスクリプションを払ってクラウドAIを使うのが馬鹿らしくなってくるはずです。

## よくある質問

### Q1: メモリ8GBのMacBook Airでも動きますか？

動きますが、かなり厳しいです。OSが消費するメモリを引くと、LLMが使える領域はわずかです。4bit量子化された3.5GB程度のモデル（Llama 3 8Bなど）なら動きますが、ブラウザを同時に開くと動作が極端に重くなります。

### Q2: 家族やチームメンバーにこの環境を公開できますか？

はい、可能です。Dockerを動かしているPCのローカルIPアドレス（例: 192.168.1.10:3000）を共有すれば、同じWi-Fi内の他のデバイスからアクセスできます。Open WebUIにはユーザー管理機能があるので、誰がどのモデルを使ったかも把握できます。

### Q3: モデルの「量子化（Quantization）」とは何ですか？

巨大なモデルの数値を間引いて軽量化する技術です。例えば、FP16（16ビット）をQ4_K_M（4ビット）に落とすと、精度をわずかに犠牲にする代わりにサイズを1/4に抑えられます。個人のGPUで動かす場合、この4bitから6bit程度の量子化モデルを使うのが一般的です。

---

## あわせて読みたい

- [OllamaとOpen WebUIで自分専用のChatGPTを構築する方法](/posts/2026-06-22-ollama-open-webui-local-llm-guide/)
- [OllamaとOpen WebUIで自分専用のローカルChatGPT環境を構築する方法](/posts/2026-09-26-ollama-openwebui-local-llm-tutorial/)
- [OllamaとOpen WebUIで最強のローカルLLM環境を構築する方法](/posts/2026-08-29-ollama-open-webui-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "メモリ8GBのMacBook Airでも動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "動きますが、かなり厳しいです。OSが消費するメモリを引くと、LLMが使える領域はわずかです。4bit量子化された3.5GB程度のモデル（Llama 3 8Bなど）なら動きますが、ブラウザを同時に開くと動作が極端に重くなります。"
      }
    },
    {
      "@type": "Question",
      "name": "家族やチームメンバーにこの環境を公開できますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、可能です。Dockerを動かしているPCのローカルIPアドレス（例: 192.168.1.10:3000）を共有すれば、同じWi-Fi内の他のデバイスからアクセスできます。Open WebUIにはユーザー管理機能があるので、誰がどのモデルを使ったかも把握できます。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルの「量子化（Quantization）」とは何ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "巨大なモデルの数値を間引いて軽量化する技術です。例えば、FP16（16ビット）をQ4KM（4ビット）に落とすと、精度をわずかに犠牲にする代わりにサイズを1/4に抑えられます。個人のGPUで動かす場合、この4bitから6bit程度の量子化モデルを使うのが一般的です。 ---"
      }
    }
  ]
}
</script>
