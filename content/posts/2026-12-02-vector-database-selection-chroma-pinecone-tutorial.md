---
title: "ChromaとPineconeで始めるベクトルデータベース選定と実装入門"
date: 2026-12-02T00:00:00+09:00
slug: "vector-database-selection-chroma-pinecone-tutorial"
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Pinecone 使い方"
  - "Chroma 使い方"
  - "Python RAG 実装"
  - "ベクトルデータベース 選定"
---
**所要時間:** 約40分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- ローカル環境（Chroma）とクラウド環境（Pinecone）の両方で動作する、セマンティック検索可能なPythonスクリプト
- データのベクトル化から保存、類似度検索までを一気通貫で行うプロトタイプ
- 検索精度を向上させるための「メタデータフィルタリング」を実装した実用的なコード

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">Mac mini 32GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">ベクトル演算を多用するAI開発ではメモリ32GB以上が必須。MLX検証にも最適。</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520mini%252032GB%2520Apple%2520Silicon%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FMac%2520mini%252032GB%2520Apple%2520Silicon%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=Mac%20mini%2032GB%20Apple%20Silicon&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

前提知識として、Pythonの基本的な文法と、OpenAIなどのAPIを叩いた経験があることを想定しています。

## 先に確認するスペック・料金

ベクトルデータベースの選定において、最も重要なのは「データの所在地」と「コスト」のバランスです。
今回使用するChromaはオープンソースであり、ローカルPCのメモリとディスクを消費するだけなので、検証段階では0円で運用できます。
一方で、本番環境を見据えたPineconeはクラウドサービスですが、5GBまでのデータ保存と標準的なクエリは「Serverless Freeプラン」で無料枠が用意されています。

ハードウェアについては、APIベースで処理を行うため、GPUは必須ではありません。
ただし、ローカルで数万件規模のデータをembedding（ベクトル化）する場合は、CPU性能よりもメモリ容量がボトルネックになります。
最低でもメモリ16GB、できれば32GB以上の環境を推奨します。
Macユーザーであれば、Apple Silicon（M1/M2/M3）搭載モデルなら、メモリ共有アーキテクチャのおかげで大規模な行列演算も比較的スムーズにこなせます。

## なぜこの方法を選ぶのか

現在、ベクトルDBはQdrant、Weaviate、Milvus、pgvectorなど選択肢が乱立しています。
その中で私が「Chroma」と「Pinecone」を推すのは、学習コストの低さとエコシステムの広さが圧倒的だからです。
Chromaは`pip install`した瞬間に使え、Dockerすら不要でSQLiteのように手軽に扱えます。

一方で、実務で数百万件のデータをミリ秒単位で検索し、24時間稼働させるなら自前運用は避けるべきです。
私は以前、自前でベクトルDBをホスティングしてメモリリークに苦しんだ経験がありますが、Pineconeに移行してからは運用負荷がほぼゼロになりました。
「開発はChromaでサクッと、デプロイはPineconeで堅牢に」という使い分けが、現代のAIエンジニアにとって最も効率的な最適解だと断言します。

## Step 1: 環境を整える

まずは必要なライブラリをインストールします。
Python 3.9以上がインストールされていることを確認してください。

```bash
# ベクトルDB操作用と、テキストをベクトル化するためのライブラリをインストール
pip install chromadb pinecone-client openai python-dotenv
```

`chromadb`はローカル用、`pinecone-client`はクラウド用です。
`openai`は、テキストを意味のある数値の羅列（ベクトル）に変換するために使用します。
`python-dotenv`は、APIキーをソースコードに直書きしないという「実務上の鉄則」を守るために必須です。

落とし穴: `chromadb`のインストール時に、一部のWindows環境ではC++のビルドツールが足りないとエラーが出ることがあります。
その場合は、Visual Studio Installerから「C++によるデスクトップ開発」をインストールするか、おとなしくWSL2（Ubuntu）を利用してください。

## Step 2: 基本の設定

まずは、OpenAIのAPIキーと、PineconeのAPIキーを取得してください。
プロジェクトのルートディレクトリに `.env` ファイルを作成し、以下のように記述します。

```text
OPENAI_API_KEY=sk-xxxx
PINECONE_API_KEY=pcsk-xxxx
```

次に、これらを読み込んで初期化するベースコードを書きます。

```python
import os
from dotenv import load_dotenv
from openai import OpenAI
import chromadb
from pinecone import Pinecone, ServerlessSpec

# 環境変数の読み込み
load_dotenv()

# OpenAIクライアントの初期化（ベクトル化に使用）
client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])

# Chroma（ローカルDB）の初期化
# persist_directoryを指定することで、メモリ内ではなくディスクにデータを保存します
chroma_client = chromadb.PersistentClient(path="./chroma_db")

# Pinecone（クラウドDB）の初期化
pc = Pinecone(api_key=os.environ["PINECONE_API_KEY"])

# インデックス名（テーブル名のようなもの）を定義
INDEX_NAME = "vector-guide-index"

# 既存のインデックスがなければ作成する（Pinecone用）
if INDEX_NAME not in pc.list_indexes().names():
    pc.create_index(
        name=INDEX_NAME,
        dimension=1536, # text-embedding-3-smallの次元数
        metric="cosine", # 類似度計算の手法。通常はcosineでOK
        spec=ServerlessSpec(cloud="aws", region="us-east-1")
    )

pinecone_index = pc.Index(INDEX_NAME)
```

ここで重要なのが `dimension=1536` という数字です。
これはOpenAIのモデル `text-embedding-3-small` が出力するベクトルの長さです。
この数字が1つでもズレると、DBへの保存時に「次元が合いません」というエラーで確実に止まります。
「なぜこの値にするのか」を意識せずにコピペすると、モデルを変えた時に必ずハマります。

## Step 3: 動かしてみる

実際にテキストをベクトル化して、Chroma（ローカル）に保存し、検索してみましょう。
最小限のコードで動作を確認します。

```python
def get_embedding(text):
    """テキストをベクトルに変換する関数"""
    # 以前のモデル(ada-002)より安くて高性能なtext-embedding-3-smallを使用
    response = client.embeddings.create(
        input=[text],
        model="text-embedding-3-small"
    )
    return response.data[0].embedding

# テストデータの準備
test_text = "AIブロガーのねぎは、RTX 4090を2枚使っています。"
vector = get_embedding(test_text)

# Chromaに保存
collection = chroma_client.get_or_create_collection(name="test_collection")
collection.add(
    embeddings=[vector],
    documents=[test_text],
    ids=["id1"]
)

# 検索の実行
query_text = "ねぎさんのPCスペックは？"
query_vector = get_embedding(query_text)

results = collection.query(
    query_embeddings=[query_vector],
    n_results=1
)

print(f"検索結果: {results['documents'][0][0]}")
```

### 期待される出力

```
検索結果: AIブロガーのねぎは、RTX 4090を2枚使っています。
```

結果を見ると、質問の「PCスペック」という単語がデータに含まれていなくても、意味が近い文章を正しく抽出できていることがわかります。
これがキーワード検索（Elasticsearchなど）との決定的な違いです。

## Step 4: 実用レベルにする

実務では、ただテキストを検索するだけでは不十分です。
「2023年以降の記事だけを検索したい」「ユーザーIDがAの人だけのデータから探したい」といったフィルタリングが必要になります。
メタデータを活用して、実用的なラッパークラスを作ってみましょう。

```python
class VectorSearchEngine:
    def __init__(self, index_type="chroma"):
        self.index_type = index_type

    def upsert_data(self, doc_id, text, category):
        vector = get_embedding(text)
        metadata = {"category": category}

        if self.index_type == "chroma":
            collection.add(
                embeddings=[vector],
                documents=[text],
                metadatas=[metadata],
                ids=[doc_id]
            )
        else:
            # Pineconeへの保存（upsert）
            pinecone_index.upsert(
                vectors=[{
                    "id": doc_id,
                    "values": vector,
                    "metadata": {"text": text, "category": category}
                }]
            )

    def search(self, query, category_filter=None):
        query_vector = get_embedding(query)

        if self.index_type == "chroma":
            # Chromaでのフィルタリング
            where_clause = {"category": category_filter} if category_filter else None
            return collection.query(
                query_embeddings=[query_vector],
                n_results=2,
                where=where_clause
            )
        else:
            # Pineconeでのフィルタリング
            filter_dict = {"category": {"$eq": category_filter}} if category_filter else None
            return pinecone_index.query(
                vector=query_vector,
                top_k=2,
                include_metadata=True,
                filter=filter_dict
            )

# 実用例
engine = VectorSearchEngine(index_type="pinecone")
engine.upsert_data("news_01", "最新のGPUが発表されました", "hardware")
engine.upsert_data("news_02", "新しいLLMがリリースされました", "software")

# カテゴリを指定して検索
res = engine.search("次世代のチップについて", category_filter="hardware")
print(res)
```

このコードのポイントは、DBの差異をクラス内で吸収している点です。
実務では、開発環境（Chroma）と本番環境（Pinecone）を環境変数ひとつで切り替えられるように設計しておくのが定石です。
また、Pineconeではメタデータ自体に元のテキストを含める（`"metadata": {"text": text}`）のが一般的です。
これは、Pinecone自体が元のテキストを保持する仕組みを持っていないため、検索結果から元の文章を復元するために必要だからです。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Dimension mismatch` | モデルの出力次元数とDBの設定が異なる | OpenAIなら1536、別モデルならその次元数を確認して設定 |
| `API Key not found` | `.env`ファイルが読み込めていない | `load_dotenv()`を呼ぶ場所がAPI使用より後になっていないか確認 |
| `Pinecone 401 Unauthorized` | APIキーが古いかリージョン設定がミス | Pineconeダッシュボードで最新のキーを発行し、リージョン名を確認 |

## 次のステップ

ここまでで、ベクトルデータベースの基本的な操作と選定基準はマスターしました。
次に挑戦すべきは「ハイブリッド検索」の実装です。
ベクトル検索は「意味」を捉えるのは得意ですが、固有名詞や製品型番（例：「RTX 4090」）の完全一致検索には意外と弱いです。

これを補うために、従来のキーワード検索（BM25）とベクトル検索を組み合わせる手法が、現在のRAG（検索拡張生成）の主流です。
Pineconeはこのハイブリッド検索をサポートしています。
また、LangChainやLlamaIndexといったフレームワークを使い、この記事で書いた低レイヤーな処理をどう抽象化できるかを試してみてください。
自分で一度「生」のクライアントを叩いた経験があれば、フレームワークの中で何が起きているか手に取るようにわかるはずです。

## よくある質問

### Q1: Chromaで保存したデータが、スクリプトを終了すると消えてしまいます。

`chromadb.Client()`を使っていませんか？これはインメモリ動作なので終了時に消えます。本文のコードのように`PersistentClient(path="./path")`を使うことで、指定したディレクトリにデータが永続化されます。

### Q2: 検索精度が思ったより上がりません。どうすればいいですか？

原因の多くはDBではなく、データの「区切り方（チャンキング）」にあります。1つのデータが長すぎると意味が分散してしまいます。1つのベクトルには、1つの意味のまとまり（300〜500文字程度）を込めるように分割してみてください。

### Q3: Pineconeは無料枠で十分ですか？それとも課金すべきですか？

個人開発や小規模な社内ツールなら無料枠（Serverless）で十分です。ただし、インデックスを複数作りたい、あるいは100万件を超えるような商用サービスを構築する場合は、月額$20〜のStandardプランを検討してください。

---

## あわせて読みたい

- [PineconeとPythonで作る実用的なベクトル検索基盤の構築手順](/posts/2026-10-22-pinecone-vector-db-python-guide/)
- [Pythonで自社文書を即座に検索できるRAGパイプラインをローカル実装する方法](/posts/2026-10-13-python-rag-local-chromadb-tutorial/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Chromaで保存したデータが、スクリプトを終了すると消えてしまいます。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "chromadb.Client()を使っていませんか？これはインメモリ動作なので終了時に消えます。本文のコードのようにPersistentClient(path=\"./path\")を使うことで、指定したディレクトリにデータが永続化されます。"
      }
    },
    {
      "@type": "Question",
      "name": "検索精度が思ったより上がりません。どうすればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "原因の多くはDBではなく、データの「区切り方（チャンキング）」にあります。1つのデータが長すぎると意味が分散してしまいます。1つのベクトルには、1つの意味のまとまり（300〜500文字程度）を込めるように分割してみてください。"
      }
    },
    {
      "@type": "Question",
      "name": "Pineconeは無料枠で十分ですか？それとも課金すべきですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "個人開発や小規模な社内ツールなら無料枠（Serverless）で十分です。ただし、インデックスを複数作りたい、あるいは100万件を超えるような商用サービスを構築する場合は、月額$20〜のStandardプランを検討してください。 ---"
      }
    }
  ]
}
</script>
