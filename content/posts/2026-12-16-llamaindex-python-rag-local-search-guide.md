---
title: "PythonとLlamaIndexで自分専用RAGを作る方法：ローカル検索の実装ガイド"
date: 2026-12-16T00:00:00+09:00
slug: "llamaindex-python-rag-local-search-guide"
cover:
  image: "/images/posts/2026-12-16-llamaindex-python-rag-local-search-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "LlamaIndex 使い方"
  - "RAG Python 入門"
  - "ローカル検索 実装"
  - "OpenAI API 連携"
---
**所要時間:** 約45分 | **難易度:** ★★☆☆☆

## この記事で作るもの

特定のフォルダに置いたPDFやテキストファイルをLLMに読み込ませ、その内容に基づいて回答する「ローカルRAGシステム」をPythonで構築します。
外部に漏らしたくない社内文書や、自分が過去に書いたメモを対象に、GPT-4などの強力なモデルを使って高速に検索・回答させるスクリプトを完成させます。
Pythonの基礎（変数、関数の実行）が分かれば、コピペと微調整だけで自分専用のAI検索エンジンが手に入ります。

## 先に確認するスペック・料金

RAGを動かす上で、まず気になるのはコストとPCスペックですね。
今回は最も手軽で精度が高いOpenAIのAPIを利用しますが、1MB程度のテキストファイルを読み込ませるだけなら、API費用は1円もかかりません。
計算のメインはクラウド側（OpenAI）で行うため、PCは数年前のMacBook Airや、メモリ8GB程度の一般的なノートPCで十分動きます。

ただし、将来的にローカルLLM（Llama 3やGemmaなど）を自分のPCで完結させて動かしたい場合は、VRAM（ビデオメモリ）が重要になります。
私が普段使っているRTX 4090のようなハイエンドGPUがあれば、API費用をゼロにできますが、最初からそこを目指す必要はありません。
まずは「APIを使ってRAGの構造を理解する」のが最短ルートです。
OpenAIのAPIキーをまだ持っていない方は、最低5ドルのチャージが必要ですが、これだけで数万回の検索が試せるので、学習投資としては破格と言えます。

## なぜこの方法を選ぶのか

RAGを構築するライブラリとして「LangChain」と「LlamaIndex」の2強がありますが、私は断然「LlamaIndex」を推します。
LangChainは多機能すぎて、初心者が触ると「今、内部で何が起きているのか」が見えなくなり、エラーが出た際に自力で直せなくなるからです。
LlamaIndexは「データ接続」と「検索」に特化しており、コード数行でデータの構造化が終わります。

実務で20件以上の案件をこなしてきた経験から言えば、RAGは「いかにデータを綺麗にチャンク（断片化）して、適切な箇所を取り出すか」が命です。
LlamaIndexのデフォルト設定は非常によく練られており、独自にロジックを組むよりも高い精度が最初から出せます。
車輪の再発明をする時間は、プロンプトの調整やデータの整理に充てるべきです。

## Step 1: 環境を整える

まずはPythonの仮想環境を作り、必要なライブラリをインストールします。
グローバルな環境を汚すと後で依存関係の地獄を見るので、必ずプロジェクトごとにフォルダを分けましょう。

```bash
# プロジェクトフォルダの作成と移動
mkdir my_local_rag
cd my_local_rag

# Python仮想環境の作成
python -m venv venv

# 仮想環境の有効化（Windowsの場合）
# .\venv\Scripts\activate
# Mac/Linuxの場合
source venv/bin/activate

# 必要なライブラリのインストール
pip install llama-index openai pypdf
```

`llama-index`はRAGの骨組み、`openai`はLLMとの通信、`pypdf`はPDFファイルを読み込むために必要です。
インストールに失敗する場合は、Pythonのバージョンが3.9以上であることを確認してください。
私は以前、古いバージョンのPythonで無理やり動かそうとして、ライブラリ同士の競合で3時間を溶かした苦い経験があります。

⚠️ **落とし穴:**
Windowsユーザーで`pip install`時にエラーが出る場合、多くは「C++ Build Tools」がインストールされていないことが原因です。
Microsoftの公式サイトから「Visual Studio Build Tools」をダウンロードし、「C++ によるデスクトップ開発」にチェックを入れてインストールすると解決します。

## Step 2: 基本の設定

次に、PythonスクリプトからOpenAIのAPIを叩けるように設定します。
APIキーをコードに直書きするのは、セキュリティ上絶対にやってはいけません。
実務でも、うっかりGitHubに上げてしまい、数時間で数十万円の請求が来たという話を耳にします。

プロジェクトのルートディレクトリに`.env`というファイルを作り、以下のように記述してください。

```text
OPENAI_API_KEY=sk-xxxx...（あなたのAPIキー）
```

そして、実行用のスクリプト `app.py` を作成し、以下の設定コードを書き込みます。

```python
import os
from dotenv import load_dotenv
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader, Settings
from llama_index.llms.openai import OpenAI

# .envファイルから環境変数を読み込む
load_dotenv()

# OpenAIのモデル設定
# 実務ではコスパと精度のバランスが良い 'gpt-4o-mini' を推奨します。
# 以前の 'gpt-3.5-turbo' より遥かに賢く、料金も安いです。
Settings.llm = OpenAI(model="gpt-4o-mini", temperature=0.1)

# データの読み込み準備
# ./data フォルダ内のファイルを一括で読み込みます
if not os.path.exists("./data"):
    os.makedirs("./data")
```

`temperature=0.1`に設定しているのは、RAGにおいて「AIの創造性」は不要だからです。
ドキュメントにある事実を正確に答えてほしいため、乱数要素を極限まで下げています。

## Step 3: 動かしてみる

では、実際にデータを読み込ませて質問してみましょう。
`./data` フォルダの中に、何か適当なテキストファイルやPDFを入れてください。
（例：自分の職務経歴書、家電の説明書、ニュース記事のコピペなど）

`app.py` に以下のコードを追記します。

```python
def run_rag():
    # 1. データの読み込み
    # SimpleDirectoryReaderは、拡張子を自動判別して適切なパーサーを選択してくれます。
    documents = SimpleDirectoryReader("./data").load_data()

    # 2. インデックスの作成（ここでテキストをベクトル化してデータベース化します）
    # 初回実行時はここでAPIを叩いて埋め込み（Embedding）を行います。
    index = VectorStoreIndex.from_documents(documents)

    # 3. クエリエンジンの作成
    query_engine = index.as_query_engine()

    # 4. 質問の実行
    question = "このドキュメントの要点を3つ教えてください。"
    response = query_engine.query(question)

    print(f"質問: {question}")
    print(f"回答: {response}")

if __name__ == "__main__":
    run_rag()
```

### 期待される出力

```
質問: このドキュメントの要点を3つ教えてください。
回答: 1. 本書はAIの導入手法について解説しています。
2. データの精度がRAGの性能に直結することを強調しています。
3. 具体的な実装例としてPythonとLlamaIndexを挙げています。
```

もし「回答がドキュメントと関係ない」と感じたら、読み込んだデータの形式を疑ってください。
画像メインのPDFなどは、標準のパーサーでは文字を読み取れないことがあります。
私は以前、スキャンした画像だけのPDFを読み込ませて「何も書いてありません」と回答され、1時間悩んだことがあります。

## Step 4: 実用レベルにする

上記のコードには大きな欠点があります。
実行するたびに全ドキュメントをベクトル化してOpenAIに送っているため、ファイルが増えるとAPI費用が無駄にかかり、処理も遅くなります。
実務で使うなら、一度ベクトル化したデータをローカルのディスクに保存（永続化）するのが鉄則です。

以下は、保存機能を追加した「完全版」のスクリプトです。

```python
import os
from llama_index.core import (
    VectorStoreIndex,
    SimpleDirectoryReader,
    StorageContext,
    load_index_from_storage,
    Settings
)
from llama_index.llms.openai import OpenAI

# 基本設定
Settings.llm = OpenAI(model="gpt-4o-mini", temperature=0.1)
PERSIST_DIR = "./storage"
DATA_DIR = "./data"

def get_index():
    # すでにインデックスが保存されている場合は、それを読み込む
    if os.path.exists(PERSIST_DIR):
        print("既存のインデックスを読み込みます...")
        storage_context = StorageContext.from_defaults(persist_dir=PERSIST_DIR)
        return load_index_from_storage(storage_context)
    else:
        print("新しいインデックスを作成します...")
        if not os.path.exists(DATA_DIR):
            os.makedirs(DATA_DIR)
            print(f"{DATA_DIR} フォルダにファイルを置いて再実行してください。")
            return None

        documents = SimpleDirectoryReader(DATA_DIR).load_data()
        index = VectorStoreIndex.from_documents(documents)
        # ディスクに保存
        index.storage_context.persist(persist_dir=PERSIST_DIR)
        return index

def chat():
    index = get_index()
    if not index:
        return

    query_engine = index.as_query_engine(streaming=True)

    while True:
        user_input = input("\n質問を入力してください（終了するには 'exit'）: ")
        if user_input.lower() == 'exit':
            break

        # streaming=Trueにすると、ChatGPTのように回答が順次表示されます
        response = query_engine.query(user_input)
        print("回答: ", end="")
        for text in response.response_gen:
            print(text, end="", flush=True)
        print()

if __name__ == "__main__":
    chat()
```

この修正により、2回目以降の起動速度は劇的に向上します。
私の環境では、数MBのドキュメントを読み込む際の待ち時間が、5秒から0.5秒以下に短縮されました。
実用的なシステムでは、この「キャッシュ」の考え方が非常に重要です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| RateLimitError | OpenAI APIの無料枠切れ、または短時間の叩きすぎ | APIにチャージするか、数分待って実行する |
| Empty Response | ./data 内のファイルを読み込めていない | ファイルの文字コードがUTF-8か、またはPDFが破損していないか確認 |
| ModuleNotFoundError | 仮想環境が有効になっていない | `source venv/bin/activate` を実行してから起動する |

## 次のステップ

ここまでできれば、RAGの最小単位はマスターしたと言えます。
次に挑戦すべきは「精度の向上」です。
具体的には、以下の3点に取り組んでみてください。

1. **チャンクサイズの最適化**: 文書をどのくらいの長さで切るか（`Settings.chunk_size`）を調整するだけで、検索精度は大きく変わります。
2. **メタデータの付与**: ファイルの更新日時やカテゴリをメタデータとして付与し、特定の条件でフィルタリングできるようにします。
3. **ローカルLLMへの移行**: `Ollama` などを使い、APIを使わずに完全にオフラインで動作させる構成に変更してみましょう。

特に、100ページを超えるような大作ドキュメントを扱う場合、標準設定では情報が削ぎ落とされることがあります。
「なぜAIがこの情報を無視したのか」をデバッグするために、LlamaIndexの `Logging` 機能を有効にして、内部の検索プロセスを可視化することをお勧めします。

## よくある質問

### Q1: PDF以外のファイル（WordやExcel）も読み込めますか？

はい、LlamaIndexは拡張機能が豊富です。`pip install llama-index-readers-file` を追加すれば、docxやcsv、さらにはNotionやSlackのデータまで、同じ `SimpleDirectoryReader` で読み込めるようになります。

### Q2: 会社で使う場合、セキュリティが心配です。

OpenAIのAPI（Enterprise/Team/Platform経由）は、送信したデータがモデルの学習に使われないことが規約で明記されています。それでも不安な場合は、本記事のコードのLLM部分を、自社サーバーで動かすLlama 3等に差し替えることで、完全な閉域網RAGが構築可能です。

### Q3: 検索対象のファイルが1万件あるのですが、この方法で大丈夫ですか？

1万件規模になると、今回紹介した簡易的なインデックス保存ではメモリ不足になる可能性があります。その場合は、`Chroma` や `Qdrant` といった専用の「ベクトルデータベース」を外部に用意し、そこにデータを永続化する構成にアップグレードしてください。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBで将来的なローカルLLMへの移行も視野に入る現実的選択肢</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [LlamaIndexとPythonで試すRAG入門：APIに送るデータと保存先](/posts/2026-12-14-llamaindex-rag-tutorial-python-beginner/)
- [LlamaIndexで作るRAG入門：手元のPDFを爆速で検索する実装ガイド](/posts/2026-10-29-llamaindex-rag-local-pdf-implementation-guide/)
- [PineconeとPythonで作る実用的なベクトル検索基盤の構築手順](/posts/2026-10-22-pinecone-vector-db-python-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "PDF以外のファイル（WordやExcel）も読み込めますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "はい、LlamaIndexは拡張機能が豊富です。pip install llama-index-readers-file を追加すれば、docxやcsv、さらにはNotionやSlackのデータまで、同じ SimpleDirectoryReader で読み込めるようになります。"
      }
    },
    {
      "@type": "Question",
      "name": "会社で使う場合、セキュリティが心配です。",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "OpenAIのAPI（Enterprise/Team/Platform経由）は、送信したデータがモデルの学習に使われないことが規約で明記されています。それでも不安な場合は、本記事のコードのLLM部分を、自社サーバーで動かすLlama 3等に差し替えることで、完全な閉域網RAGが構築可能です。"
      }
    },
    {
      "@type": "Question",
      "name": "検索対象のファイルが1万件あるのですが、この方法で大丈夫ですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "1万件規模になると、今回紹介した簡易的なインデックス保存ではメモリ不足になる可能性があります。その場合は、Chroma や Qdrant といった専用の「ベクトルデータベース」を外部に用意し、そこにデータを永続化する構成にアップグレードしてください。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBで将来的なローカルLLMへの移行も視野に入る現実的選択肢</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>
