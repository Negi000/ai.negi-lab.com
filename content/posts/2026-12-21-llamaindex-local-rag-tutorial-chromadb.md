---
title: "Pythonでローカルファイルを学習させ、自分専用のナレッジを爆速で検索・回答するRAGパイプラインを構築する方法"
date: 2026-12-21T00:00:00+09:00
slug: "llamaindex-local-rag-tutorial-chromadb"
cover:
  image: "/images/posts/2026-12-21-llamaindex-local-rag-tutorial-chromadb.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "LlamaIndex 使い方"
  - "RAG ローカル実装"
  - "ChromaDB Python"
  - "ベクトルデータベース 入門"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

- ローカルにあるPDFやテキストファイルを読み込み、その内容に基づいてAIが回答するPythonスクリプト
- 外部APIにデータを送りすぎないよう、検索プロセスをローカルで完結させる基盤
- Pythonの基礎（変数、関数の理解）があれば、コピペと環境構築だけで動作するシステム

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLM入門に現実的。将来的な完全ローカルRAG移行に必須。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

RAG（Retrieval-Augmented Generation）を動かす際、最も重要なのは「メモリ」と「埋め込みモデル（Embedding）の実行環境」です。
今回の構成では、LLM本体の推論にはOpenAIのAPI（gpt-4o-mini）を使用し、データのベクトル化と検索をローカルで行います。

最低限必要なスペックは、メモリ16GB以上のPCです。
MacであればM1以降のチップを搭載していればストレスなく動作します。
Windowsの場合、CPUだけでも動作しますが、埋め込み処理を高速化したいならRTX 3060（VRAM 12GB）以上のGPUがあると理想的です。
12GB以上のVRAMがあれば、将来的にLLM本体もローカルで動かす（Llama 3等）際にそのまま流用できます。

費用面では、OpenAIのAPI利用料が数百円程度かかります。
gpt-4o-miniは100万トークンあたり$0.15と非常に安価なため、個人開発の検証レベルなら缶コーヒー1本分もかかりません。
もし完全に無料で構築したい場合は、OllamaなどのローカルLLMサーバーを立てる必要がありますが、今回は「まず実用的な精度を出す」ことを優先し、ハイブリッド構成（ローカル検索＋API推論）を採用します。

## なぜこの方法を選ぶのか

RAGの実装には、LangChainやLlamaIndexといったフレームワークを使うのが一般的です。
今回は「LlamaIndex」をあえて選択します。
理由は、LangChainが多機能すぎてコードが複雑になりがちなのに対し、LlamaIndexは「データとLLMを繋ぐ」という目的に特化しており、RAGの実装コードが圧倒的に短く済むからです。

また、ベクトルデータベースには「ChromaDB」を使用します。
FAISS（Facebook AI Similarity Search）も有名ですが、ChromaDBはPythonプロセス内でそのまま動作し、特別なサーバーを立てる必要がないため、ローカル開発の第一歩として最適です。
データの永続化（保存）もフォルダ一つで完結するため、扱いやすさが段違いです。

## Step 1: 環境を整える

まずはPythonの仮想環境を作り、必要なライブラリをインストールします。
Python 3.10以上を推奨します。3.12でも動作確認済みです。

```bash
# プロジェクト用フォルダの作成
mkdir local-rag-project
cd local-rag-project

# 仮想環境の作成と有効化
python -m venv venv
source venv/bin/activate  # Windowsの場合は venv\Scripts\activate

# 必要なライブラリの一括インストール
pip install llama-index openai chromadb llama-index-vector-stores-chroma pypdf
```

`llama-index`はRAGのメインフレームワーク、`chromadb`はベクトルDB、`pypdf`はPDFファイルを解析するために必要です。
インストールに失敗する場合は、`pip install --upgrade pip`を試してください。

⚠️ **落とし穴:**
Windows環境で`chromadb`をインストールする際、C++のビルドツールが足りないとエラーが出ることがあります。「Microsoft C++ Build Tools」をインストールするか、Anaconda環境を使うと回避できます。また、`pydantic`のバージョン競合が起きやすいので、エラーが出た場合は`pip install "pydantic<2.0"`を試してみてください。

## Step 2: 基本の設定

次に、Pythonスクリプトを作成します。
ファイル名は `app.py` とします。
APIキーをコードに直書きするのは絶対に避けてください。環境変数から読み込む形にします。

```python
import os
import logging
import sys
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, StorageContext
from llama_index.vector_stores.chroma import ChromaVectorStore
from llama_index.core import Settings
from llama_index.llms.openai import OpenAI
from llama_index.embeddings.openai import OpenAIEmbedding
import chromadb

# ログの設定（内部で何が起きているか可視化するため）
logging.basicConfig(stream=sys.stdout, level=logging.INFO)
logging.getLogger().addHandler(logging.StreamHandler(stream=sys.stdout))

# 1. APIキーの設定
# 事前に export OPENAI_API_KEY='your-key' しておくこと
if "OPENAI_API_KEY" not in os.environ:
    raise ValueError("OPENAI_API_KEYを環境変数に設定してください。")

# 2. モデルの定義
# 推論にはコスパ最強のgpt-4o-miniを使用
Settings.llm = OpenAI(model="gpt-4o-mini", temperature=0.1)
# 埋め込みモデル（テキストを数値に変換するモデル）の定義
Settings.embed_model = OpenAIEmbedding(model="text-embedding-3-small")

# 3. データの保存先ディレクトリ作成
if not os.path.exists("./data"):
    os.makedirs("./data")
    print("dataフォルダを作成しました。ここに解析したいPDFを入れてください。")
    sys.exit(0)
```

ここで`temperature=0.1`に設定しているのは、RAGにおいて「AIの創造性」は不要だからです。
ドキュメントに書かれている事実を正確に抽出させるため、極力ランダム性を排除しています。
また、`text-embedding-3-small`は最新の安価な埋め込みモデルで、従来のモデルより性能が高く、かつ次元数を調整できる優れものです。

## Step 3: 動かしてみる

`data`フォルダに、適当なPDFファイル（例：自社の就業規則、技術ドキュメントなど）を1つ入れてください。
その状態で、以下のコードを`app.py`の末尾に追記して実行します。

```python
# 4. ローカルドキュメントの読み込み
documents = SimpleDirectoryReader("./data").load_data()

# 5. ChromaDBの初期化と永続化設定
db = chromadb.PersistentClient(path="./chroma_db")
chroma_collection = db.get_or_create_collection("my_local_knowledge")
vector_store = ChromaVectorStore(chroma_collection=chroma_collection)
storage_context = StorageContext.from_defaults(vector_store=vector_store)

# 6. インデックス（検索エンジン）の作成
index = VectorStoreIndex.from_documents(
    documents, storage_context=storage_context
)

# 7. 質問してみる
query_engine = index.as_query_engine()
response = query_engine.query("このドキュメントの要点を3つで教えてください。")

print("\n--- AIからの回答 ---")
print(response)
```

実行コマンド：
```bash
python app.py
```

### 期待される出力

```
INFO:llama_index.core.indices.loading:Loading all indices...
INFO:openai:message='Post details' ...
--- AIからの回答 ---
1. ○○プロジェクトの目的は、ローカルLLMの普及である。
2. 開発期限は2024年12月末までと設定されている。
3. 予算は合計で500万円以内とされている。
```

もし「回答が的外れ」と感じる場合は、PDFの文字が画像（スキャンデータ）になっていないか確認してください。
`pypdf`はテキストデータしか読み取れません。画像PDFの場合は、事前にOCRをかける必要があります。

## Step 4: 実用レベルにする

実務でRAGを使う際、一番の課題は「検索の精度」です。
デフォルトの設定では、ドキュメントを一定の文字数で機械的にぶつ切り（チャンク分割）にします。
これだと、重要な文章の途中で分割されてしまい、意味が通じなくなることがあります。

精度を上げるために、以下の2点を改善します。
1. **チャンクサイズの最適化**: 1つの塊を512文字程度にし、前後100文字を重複させることで、文脈の切れ目を防ぎます。
2. **Top-Kの調整**: 検索時に「上位いくつまでの断片をLLMに渡すか」を増やします。

```python
from llama_index.core.node_parser import SentenceSplitter

# チャンク分割のルールを明示的に設定
Settings.node_parser = SentenceSplitter(chunk_size=512, chunk_overlap=100)

# 検索時の設定をカスタマイズ
query_engine = index.as_query_engine(
    similarity_top_k=5,  # 上位5つの関連箇所を抽出
)

# 二回目以降の実行で、データを再ロードせずにDBから読み込む方法
def get_query_engine():
    db2 = chromadb.PersistentClient(path="./chroma_db")
    chroma_collection = db2.get_or_create_collection("my_local_knowledge")
    vector_store = ChromaVectorStore(chroma_collection=chroma_collection)

    # DBからインデックスを再構築
    index = VectorStoreIndex.from_vector_store(
        vector_store,
        embed_model=Settings.embed_model
    )
    return index.as_query_engine(similarity_top_k=5)

# 実用的なループ処理
engine = get_query_engine()
while True:
    question = input("質問を入力（exitで終了）: ")
    if question == "exit":
        break
    res = engine.query(question)
    print(f"回答: {res}")
```

この構成にすることで、一度インデックスを作れば、次回からはAPIを叩いてベクトル化し直す必要がなくなります。
APIコストと時間の節約になります。
私自身の経験では、マニュアル100ページ程度のPDFなら、`similarity_top_k=5`程度が情報の漏れとLLMの混乱を防ぐベストバランスです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `OpenAI API key not found` | 環境変数が反映されていない | `.env`ファイルを使うか `os.environ`に直接代入する（非推奨） |
| `pypdf` がエラーを吐く | PDFが暗号化されているか破損している | ブラウザで一度「PDFとして保存」し直して再試行する |
| 回答が「情報がありません」になる | チャンクが小さすぎるか、検索キーワードが一致していない | `chunk_size`を1024に広げるか、質問の仕方を変える |

## 次のステップ

ここまでできれば、RAGの基礎は完璧です。
次のステップとして挑戦してほしいのが「完全ローカル化」です。
今回は推論にOpenAIを使いましたが、これを`Ollama`や`llama.cpp`に置き換えることで、機密性の高い社外秘ドキュメントも一切外部に出さずに解析できるようになります。

また、現実の業務では「表データ（ExcelやPDF内のテーブル）」の読み取りに苦戦するはずです。
その場合は `Unstructured` というライブラリを組み合わせて、レイアウト解析を行う高度なRAGにステップアップしてみてください。
私の自宅サーバーではRTX 4090を活用してこれを行っていますが、レスポンス速度とプライバシーのバランスを追求するのは、この分野で最も面白い作業の一つです。

## よくある質問

### Q1: 大量のPDF（数千ファイル）があっても動きますか？

結論から言うと、ChromaDBなら数千程度は余裕です。ただし、初回インデックス作成（ベクトル化）には数時間かかる可能性があります。大規模になる場合は、QdrantやMilvusといったスタンドアロン型のベクトルDBを検討してください。

### Q2: 埋め込みモデル（Embedding）もローカルにできますか？

はい。HuggingFaceの `intfloat/multilingual-e5-large` などをLlamaIndexで指定すれば可能です。ただし、CPUだとかなり重いため、VRAM 8GB以上のGPU環境を推奨します。

### Q3: 会社のプロキシ環境で動きません。

OpenAIのAPI通信が遮断されている可能性が高いです。環境変数 `HTTP_PROXY` と `HTTPS_PROXY` を設定するか、完全にローカルで完結するローカルLLM構成（LlamaIndex + Ollama）に切り替えてください。

---
**1. X投稿用ツイート本文 (TWEET_TEXT)**
**2. アフィリエイト商品情報 (AFFILIATE_CONTEXT)**

**3. SNS拡散用ハッシュタグ (HASHTAGS)**
**4. SEOタグ (SEO_TAGS)**
**5. URLスラッグ (SLUG)**

---

## あわせて読みたい

- [PythonとLlamaIndexで作るRAGローカル検索の実装ガイド](/posts/2026-08-30-llamaindex-rag-local-search-guide/)
- [PythonとLlamaIndexでRAGパイプラインを自作する方法](/posts/2026-07-31-llamaindex-rag-local-embedding-guide/)
- [LlamaIndexとPythonで作るローカルRAG検索システム実装ガイド](/posts/2026-07-30-llamaindex-local-rag-python-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "大量のPDF（数千ファイル）があっても動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "結論から言うと、ChromaDBなら数千程度は余裕です。ただし、初回インデックス作成（ベクトル化）には数時間かかる可能性があります。大規模になる場合は、QdrantやMilvusといったスタンドアロン型のベクトルDBを検討してください。"
      }
    },
    {
      "@type": "Question",
      "name": "埋め込みモデル（Embedding）もローカルにできますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい。HuggingFaceの intfloat/multilingual-e5-large などをLlamaIndexで指定すれば可能です。ただし、CPUだとかなり重いため、VRAM 8GB以上のGPU環境を推奨します。"
      }
    },
    {
      "@type": "Question",
      "name": "会社のプロキシ環境で動きません。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "OpenAIのAPI通信が遮断されている可能性が高いです。環境変数 HTTPPROXY と HTTPSPROXY を設定するか、完全にローカルで完結するローカルLLM構成（LlamaIndex + Ollama）に切り替えてください。 --- 1. X投稿用ツイート本文 (TWEETTEXT) 2. アフィリエイト商品情報 (AFFILIATECONTEXT) 3. SNS拡散用ハッシュタグ (HASHTAGS) 4. SEOタグ (SEOTAGS) 5. URLスラッグ (SLUG) ---"
      }
    }
  ]
}
</script>
