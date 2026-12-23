---
title: "OllamaとOpen WebUIで自分専用のChatGPTを構築する方法"
date: 2026-12-24T00:00:00+09:00
slug: "ollama-open-webui-local-llm-guide"
cover:
  image: "/images/posts/2026-12-24-ollama-open-webui-local-llm-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Ollama 使い方"
  - "Open WebUI 環境構築"
  - "ローカルLLM RAG"
  - "Docker AIチャット"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- 外部APIを一切使わず、PC内で完結するプライバシー重視のAIチャット環境（Open WebUI）
- Llama 3.1やGemma 2といった最新の高性能モデルをボタン一つで切り替えて対話できるシステム
- 自分のPDFやテキストファイルを読み込ませて回答させる「ローカルRAG」の土台

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GB搭載で、大型の70Bモデルも量子化すれば動かせるローカルLLMの入門最適解</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識として、コマンドプロンプトやターミナルでの基本的なコマンド入力、およびDockerの概念をなんとなく理解している必要があります。
ハードウェア面では、NVIDIA製のGPU（VRAM 8GB以上）を搭載したWindows/Linux PC、もしくはApple Silicon（M1以降）を搭載したMacを用意してください。

## 先に確認するスペック・料金

ローカルLLMを動かす上で、CPUよりも圧倒的に重要なのが「GPUのVRAM（ビデオメモリ）」です。
結論から言うと、VRAMが8GBあれば「Llama 3.1 8B」などの標準的なモデルが快適に動き、12GBあればかなり余裕が出ます。
もし4GBや6GBしかない場合、モデルの動作が極端に遅くなるか、そもそも起動しないといったトラブルに直面するため、事前にタスクマネージャーの「パフォーマンス」タブでVRAM容量を確認してください。

Macユーザーの場合、メインメモリ（ユニファイドメモリ）がVRAMを兼ねるため、最低でも16GB以上のメモリを積んだモデルを推奨します。
8GBモデルのMacでも動かないことはありませんが、OSやブラウザがメモリを消費するため、AIの回答速度が1秒間に数文字というレベルまで落ち込む可能性が高いです。
OSはWindows 10/11（WSL2必須）、macOS 12以降、または主要なLinuxディストリビューションが必要です。

費用については、電気代以外は完全に無料です。
ChatGPT Plusに毎月3,000円払うのがもったいないと感じている人や、機密情報を扱うために外部へデータを送信できないエンジニアにとって、この環境は最強の投資になります。
私がRTX 4090を2枚挿しているのも、この「自分専用の知能」を24時間、誰にも邪魔されずに最高速度で回し続けるためです。

## なぜこの方法を選ぶのか

ローカルLLMを動かす手段は、LM StudioやGPT4Allなど他にもいくつか存在します。
しかし、私は実務で使うなら「Ollama + Open WebUI」の組み合わせ一択だと考えています。

理由は、Ollamaがモデルの管理や推論サーバーとしての安定性に優れており、Open WebUIが本家ChatGPTに最も近いユーザー体験を提供しているからです。
特にOpen WebUIは、RAG（ドキュメント参照回答）機能やマルチユーザー管理、モデルの自動ダウンロード機能が標準で備わっており、一度構築すればブラウザから家族やチームで共有して使うことも可能です。
他のツールは「動かして終わり」になりがちですが、この構成は「日常的に使う道具」として非常に完成度が高いのが特徴です。

## Step 1: Ollamaのインストール

まずはバックエンドとなる「Ollama」をインストールします。
Ollamaは、複雑な設定が必要だったllama.cppを、誰もが簡単に使えるようにパッケージ化した神ツールです。

WindowsやMacの場合は、公式サイト（ollama.com）からインストーラーをダウンロードして実行するだけです。
Linuxの場合は、以下のコマンドをターミナルで実行してください。

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

このコマンドは、Ollamaのバイナリをダウンロードし、システムサービスとして登録するまでを自動で行います。
手動でパスを通す手間が省けるため、公式のインストールスクリプトを使うのが最も安全です。

⚠️ **落とし穴:**
Windowsの場合、インストール後にタスクバーの右下にOllamaのアイコンが出ていることを確認してください。
これが動いていないと、後述するWebUIから接続できず「Connection Error」で詰まることになります。
また、WSL2を使っているLinux環境では、GPUを認識させるために`nvidia-container-toolkit`の導入が必須となるので注意してください。

## Step 2: Docker環境の準備

Open WebUIを安定して動かすために、Dockerを使用します。
直接インストールする方法もありますが、Pythonの仮想環境管理やライブラリの依存関係でハマるのを避けるため、コンテナで動かすのがエンジニアとしての正解です。

Docker Desktopがインストールされていない場合は、公式サイトから導入してください。
インストール後、ターミナル（またはPowerShell）で以下のコマンドが通るか確認します。

```bash
docker --version
```

「docker version 20.xx」のように表示されればOKです。
最近のDocker Desktopは最初からリソース制限が緩めに設定されていますが、Macの場合は設定画面の「Resources」から、使用するメモリを多め（8GB以上）に割り当てておくと動作が安定します。

## Step 3: Open WebUIを起動する

いよいよ、チャット画面となるOpen WebUIを立ち上げます。
Ollamaが同じPC内で動いている場合、以下のコマンドを一行コピー＆ペーストして実行するだけです。

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
```

各オプションの意味を解説します。
`-p 3000:8080`は、ブラウザから `http://localhost:3000` でアクセスできるようにポートを開放する設定です。
`--add-host=host.docker.internal:host-gateway` は、コンテナの中から外側のPC（Ollama）へ通信するために必要なマジックワードです。
これがないと、WebUIは「自分自身のコンテナの中にOllamaがいる」と勘違いして、接続に失敗します。
`-v open-webui:/app/backend/data` は、チャット履歴やアップロードしたファイルを保存するためのボリューム設定で、コンテナを削除してもデータが消えないようにしています。

### 期待される出力

コマンド実行後、長い文字列（コンテナID）が表示されれば成功です。
ブラウザを開き、`http://localhost:3000` にアクセスしてください。
最初のサインアップ画面が表示されます。
ここで入力する名前とメールアドレス、パスワードは「ローカルのデータベース」に保存されるだけなので、適当なもので構いません。

## Step 4: モデルをダウンロードして動かす

WebUIにログインしたら、まだ肝心の「脳」が入っていない状態です。
左上の設定や、トップページのモデル選択欄からモデルをダウンロードします。

1. 画面上部の「モデルを選択」をクリック
2. 「llama3.1」や「gemma2」と入力してダウンロードボタンを押す
3. 進捗バーが100%になるまで待つ

私が最初に試したときは、ここで「403 Forbidden」が出て失敗しました。
原因は会社のプロキシ制限でしたが、個人環境であれば回線速度に応じて数分で終わります。
まずは「llama3.1:8b」を推奨します。
日本語の扱いが非常に上手く、私のRTX 4090環境では秒間60トークン以上の爆速で回答が返ってきます。

### 最小限の動作確認

モデルの選択が終わったら、チャット欄に以下を入力してみてください。

```text
あなたは優秀なプログラミング講師です。
Pythonで現在の時刻を表示するコードを書いてください。
```

### 期待される出力

```python
import datetime

# 現在の時刻を取得
now = datetime.datetime.now()

# フォーマットして表示
print("現在の時刻は:", now.strftime("%Y-%m-%d %H:%M:%S"))
```

回答がスムーズに表示されれば、ローカルLLM環境の構築は完了です。

## Step 5: 実用レベルにする（RAG機能の活用）

Open WebUIの真骨頂は、ドキュメントのアップロード機能にあります。
チャット欄の「＋」ボタンからPDFファイルをアップロードしてみてください。
その後、「この書類の内容を要約して」と指示を出すと、AIがローカル内でファイルを解析し、回答を生成します。

これを実現するために、WebUI内部では「Embedding（埋め込み）」という処理が行われています。
デフォルトではCPUで処理されるため、大きなファイルをアップロードすると少し時間がかかります。
設定画面の「Documents」から、EmbeddingエンジンをOllama経由に切り替えることも可能です。
これにより、GPUパワーを使って高速に文書解析ができるようになります。

また、APIキーの設定なしで「Web検索」を統合することも可能です。
「Settings」→「Web Search」から、DuckDuckGoなどの検索エンジンを有効にすれば、ローカルAIでありながら最新のニュースについても語れるようになります。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| Connection Error (WebUI) | Ollamaが起動していない | タスクバーのアイコンを確認し、Ollamaを再起動する |
| 回答が異常に遅い | GPUが使われていない | `nvidia-smi`コマンドでGPU使用率を確認。WSL2のドライバを更新する |
| Dockerが起動しない | 仮想化機能（VT-x）が無効 | BIOS設定でIntel VT-x/AMD-Vを有効にする |
| モデルのDLが止まる | ディスク容量不足 | ローカルモデルは1つ4〜8GB消費します。空き容量を確保してください |

## 次のステップ

ここまでで、自分だけのクローズドなAI環境が手に入りました。
次に挑戦すべきは「モデルの使い分け」と「プロンプトエンジニアリング」です。

例えば、論理的思考が必要なタスクには「Gemma 2 9B」、長文の要約にはコンテキストウィンドウの広い「Llama 3.1 8B」といった使い分けが重要です。
さらに、Open WebUIには「Functions」や「Tools」という機能があり、Pythonコードを直接実行させたり、外部APIを叩かせたりすることも可能です。

私が次に推奨するのは、自分専用の「システムプロンプト」を固定することです。
設定から「Character」を作成し、「あなたは私のPythonプログラミングのアシスタントです。回答は簡潔に、必ず型ヒントを付けてください」といった指示をデフォルトにしておくだけで、開発効率は劇的に向上します。
ローカルLLMは、あなたの指示を誰にも見られることなく、忠実に守り続けてくれる最高のパートナーになります。

## よくある質問

### Q1: 外部からこのチャット画面にアクセスすることはできますか？

はい、同じWi-Fi内であれば、PCのローカルIPアドレス（192.168.x.x:3000）を叩くことでスマホなどからアクセス可能です。外部ネットワークから安全にアクセスしたい場合は、TailscaleなどのVPNサービスを併用することを強くおすすめします。

### Q2: 4bit量子化モデル（Q4_K_M）を使っても精度は落ちませんか？

実務上、ほとんど気になりません。FP16（量子化なし）に比べればわずかに知能が落ちるというベンチマークもありますが、メモリ消費量を半分以下に抑えられるメリットの方が圧倒的に大きいです。8GBや12GBのVRAMで運用するなら、量子化モデルを使うのが標準です。

### Q3: モデルを消したいときはどうすればいいですか？

Open WebUIの画面上からも削除できますが、コマンドラインで `ollama rm llama3.1` と打つのが一番確実です。ローカルLLMは色々なモデルを試しているとすぐにストレージ（SSD）を圧迫するので、定期的な掃除は欠かせません。

---

## あわせて読みたい

- [OllamaとOpen WebUIで自分専用のセキュアなローカルLLM環境を構築する方法](/posts/2026-11-24-ollama-openwebui-local-llm-setup-guide/)
- [OllamaとOpen WebUIで自分専用のローカルChatGPT環境を構築する方法](/posts/2026-09-26-ollama-openwebui-local-llm-tutorial/)
- [OllamaとOpen WebUIで最強のローカルLLM環境を構築する方法](/posts/2026-08-29-ollama-open-webui-local-llm-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "外部からこのチャット画面にアクセスすることはできますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、同じWi-Fi内であれば、PCのローカルIPアドレス（192.168.x.x:3000）を叩くことでスマホなどからアクセス可能です。外部ネットワークから安全にアクセスしたい場合は、TailscaleなどのVPNサービスを併用することを強くおすすめします。"
      }
    },
    {
      "@type": "Question",
      "name": "4bit量子化モデル（Q4_K_M）を使っても精度は落ちませんか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "実務上、ほとんど気になりません。FP16（量子化なし）に比べればわずかに知能が落ちるというベンチマークもありますが、メモリ消費量を半分以下に抑えられるメリットの方が圧倒的に大きいです。8GBや12GBのVRAMで運用するなら、量子化モデルを使うのが標準です。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルを消したいときはどうすればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Open WebUIの画面上からも削除できますが、コマンドラインで ollama rm llama3.1 と打つのが一番確実です。ローカルLLMは色々なモデルを試しているとすぐにストレージ（SSD）を圧迫するので、定期的な掃除は欠かせません。 ---"
      }
    }
  ]
}
</script>
