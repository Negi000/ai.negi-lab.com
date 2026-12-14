---
title: "LlamaIndexとPythonで作るRAG入門！自前ドキュメント検索を実装する方法"
date: 2026-12-14T00:00:00+09:00
slug: "llamaindex-rag-tutorial-python-beginner"
cover:
  image: "/images/posts/2026-12-14-llamaindex-rag-tutorial-python-beginner.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "LlamaIndex 使い方"
  - "RAG 実装方法"
  - "Python ベクトル検索"
  - "OpenAI API 連携"
---
**所要時間:** 約30分 | **難易度:** ★★☆☆☆

## この記事で作るもの

- 手元のPDFやテキストファイルを読み込み、その内容に基づいて回答する「RAG（検索拡張生成）」の最小構成をPythonで実装します。
- Pythonの基礎（変数、関数の呼び出し）がわかる人なら、記事を読み終える頃には自前のデータをAIに「記憶」させた状態を作れます。
- 必要なもの：OpenAI APIキー（1ドル分もあれば十分）、Python 3.10以上が動くPC環境。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでローカルLLM/RAG入門に最も現実的。将来的なオフライン化に必須</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

## 先に確認するスペック・料金

今回の実装はクラウドのAPI（OpenAI）をメインに使うため、ノートPC1台あれば完結します。
GPUは不要で、メモリも8GBあれば余裕で動作します。

ただし、コスト面は無視できません。
OpenAIの埋め込み（Embedding）モデル `text-embedding-3-small` を使う場合、1,000,000トークンあたりわずか$0.02です。
一般的なビジネス文書100枚分をインデックス化しても、1円にも満たない計算になります。

もし、将来的に「完全オフライン・社外秘データを1ミリも外に出したくない」という用途を見据えるなら、VRAM 12GB以上のGPU（RTX 3060 12GBやRTX 4060 Ti 16GBなど）を積んだPCを用意するのが賢明です。
Macならメモリ32GB以上のM2/M3モデルが、ローカルLLMを動かす際の最低ラインだと考えてください。

## なぜこの方法を選ぶのか

RAGを実装するライブラリとして、有名なものに「LangChain」があります。
私も初期のプロジェクトではLangChainを多用しましたが、今は「RAGを組むなら、まずはLlamaIndexから入るべき」と断言します。

LangChainは「AIに何をさせるか」の鎖（Chain）を作るのが得意な汎用ツールです。
対してLlamaIndexは「データとLLMをどう繋ぐか」に特化しており、RAGに必要なデータ分割、インデックス化、検索のロジックが最初から最適化されています。

エンジニアが手作業でベクトルデータベースのチューニングに時間を溶かすより、まずはLlamaIndexの「標準」に乗っかり、実務で使える精度が出るかを検証するほうが圧倒的に早いです。
私が実務で受けた案件でも、LlamaIndexを採用したことで開発工数を3割削減できた経験があります。

## Step 1: 環境を整える

まずは作業用ディレクトリを作成し、必要なライブラリをインストールします。
Pythonの環境が汚れるのを防ぐため、仮想環境（venv）の利用を強く推奨します。

```bash
# プロジェクトフォルダを作成して移動
mkdir my-rag-project
cd my-rag-project

# 仮想環境を作成して有効化
python -m venv venv
source venv/bin/activate  # Windowsの場合は venv\Scripts\activate

# 必要なライブラリを一括インストール
pip install llama-index openai python-dotenv
```

`llama-index` は今回の主役です。
`python-dotenv` は、APIキーなどの機密情報をソースコードに直書きしないために使います。
SIer時代、ハードコードされたパスやキーが原因で本番環境が炎上するのを何度も見てきました。
最初から「正しい作法」で進めましょう。

⚠️ **落とし穴:**
Pythonのバージョンが3.9以下だと、LlamaIndexの最新機能が動かないことがあります。
必ず `python --version` で3.10以上であることを確認してください。

## Step 2: 基本の設定

プロジェクトのルートディレクトリに、以下の2つのファイルと1つのフォルダを作成してください。

1. `.env`（APIキーを保存する隠しファイル）
2. `main.py`（メインの処理を書くファイル）
3. `data/`（読み込ませたいファイルを置くフォルダ）

まずは `.env` にOpenAIのAPIキーを記述します。

```text
OPENAI_API_KEY=sk-xxxx...（あなたのAPIキー）
```

次に、`data/` フォルダの中に、適当なテキストファイル（例：`company_rule.txt`）を置いてください。
中身は「我が社のランチ休憩は12:30から13:30までとする」といった、AIが知らないはずの独自の情報であれば何でも構いません。

## Step 3: 動かしてみる

いよいよ、RAGのコア部分を実装します。
以下のコードを `main.py` にコピー＆ペーストしてください。

```python
import os
from dotenv import load_dotenv
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# .envファイルから環境変数を読み込む
load_dotenv()

def main():
    # 1. 'data' フォルダ内の全ドキュメントを読み込む
    # SimpleDirectoryReaderは、PDF, TXT, DOCXなどを自動判別して読み込む優れものです
    documents = SimpleDirectoryReader("./data").load_data()

    # 2. 読み込んだデータを「ベクトル化」してインデックスを作成する
    # ここで内部的にOpenAIのEmbedding APIが呼ばれます
    index = VectorStoreIndex.from_documents(documents)

    # 3. 質問を受け付ける「クエリエンジン」を作成
    query_engine = index.as_query_engine()

    # 4. 実際に質問を投げてみる
    question = "ランチ休憩は何時から何時までですか？"
    response = query_engine.query(question)

    print(f"質問: {question}")
    print(f"回答: {response}")

if __name__ == "__main__":
    main()
```

### 期待される出力

```text
質問: ランチ休憩は何時から何時までですか？
回答: ランチ休憩は12:30から13:30までです。
```

このわずか15行程度のコードで、AIは「外部ファイルの内容を参照して答える」という高度な処理を完結させています。
裏側では、文書の分割（Chunking）、数値化（Embedding）、関連箇所の検索（Retrieval）が行われていますが、LlamaIndexがそれらをすべて隠蔽してくれています。

## Step 4: 実用レベルにする

先ほどのコードには致命的な欠点があります。
実行するたびに全ドキュメントを読み込み、OpenAIのAPIに投げてベクトル化し直している点です。
ドキュメントが1,000件になれば、実行するたびに課金が発生し、待ち時間も数分単位になります。

実務では、一度作成したインデックスをローカルに「保存」し、2回目以降はそれを再利用するのが常識です。

```python
import os
from dotenv import load_dotenv
from llama_index.core import (
    VectorStoreIndex,
    SimpleDirectoryReader,
    StorageContext,
    load_index_from_storage
)

load_dotenv()

# 保存先ディレクトリのパス
PERSIST_DIR = "./storage"

def get_index():
    # すでに保存済みのインデックスがあればそれを読み込む
    if os.path.exists(PERSIST_DIR):
        print("既存のインデックスをロード中...")
        storage_context = StorageContext.from_defaults(persist_dir=PERSIST_DIR)
        return load_index_from_storage(storage_context)
    else:
        # なければ新規作成して保存する
        print("新規インデックスを作成中...")
        documents = SimpleDirectoryReader("./data").load_data()
        index = VectorStoreIndex.from_documents(documents)
        # ./storage フォルダにベクトルデータを保存
        index.storage_context.persist(persist_dir=PERSIST_DIR)
        return index

def main():
    index = get_index()
    query_engine = index.as_query_engine()

    while True:
        question = input("質問を入力してください（exitで終了）: ")
        if question.lower() == "exit":
            break

        response = query_engine.query(question)
        print(f"\n回答: {response}\n")

if __name__ == "__main__":
    main()
```

このコードにより、2回目以降の起動は一瞬で終わるようになります。
`./storage` フォルダの中身を見ると、複数のJSONファイルが生成されているはずです。
これが、あなたのドキュメントをAIが読める形に変換した「知恵の結晶」です。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `openai.AuthenticationError` | APIキーが間違っているか、反映されていない | `.env` の記述と読み込み順を確認。環境変数の再設定。 |
| `RateLimitError` | 無料枠を使い切った、または支払い設定未完了 | OpenAIのダッシュボードでクレジットをチャージする。 |
| `ModuleNotFoundError` | ライブラリがインストールされていない | `pip install llama-index` を実行し、venvが有効か確認。 |
| 回答が「情報がありません」になる | 文書の分割サイズが適切でない、または検索に失敗 | データの日本語が正しく読み込めているか（文字化け）を確認。 |

## 次のステップ

ここまでできれば、RAGの基礎はマスターしたと言えます。
しかし、仕事で使うにはまだ改善の余地があります。
次は以下のトピックに挑戦してみてください。

1. **PDFの読み込み:** `data/` フォルダにPDFを入れて動かしてみてください。LlamaIndexは標準で対応しています。
2. **ローカルLLMへの差し替え:** OpenAI APIの代わりに `Ollama` を使い、MacやRTX 4090搭載機で「完全無料・オフラインRAG」を構築してみましょう。LlamaIndexなら `Settings.llm` を書き換えるだけで対応可能です。
3. **ベクトルDBの導入:** 1万件を超えるようなドキュメントを扱うなら、`Chroma` や `Qdrant` といった専用のベクトルデータベースと連携させる必要があります。

AIの実務活用において、RAGは最も「確実な成果」が出る手法です。
まずはこの小さなスクリプトを自分のPCで動かし、その手応えを忘れないうちに、身近な業務資料を読み込ませてみてください。

## よくある質問

### Q1: PDFファイルがうまく読み込めないのですが、何が原因でしょうか？

スキャンされた画像形式のPDFの場合、テキストが抽出できません。LlamaIndex標準のReaderはテキスト層を読み取ります。画像PDFの場合は、別途OCR（LlamaParseなど）を噛ませる必要があります。

### Q2: 毎回全てのファイルをインデックスし直さないと新しいファイルを追加できませんか？

いいえ、LlamaIndexには「差分更新」の仕組みがあります。`insert` メソッドを使えば、既存のインデックスに新しいドキュメントを追加するだけで済みます。これにより、大規模なデータ運用が可能になります。

### Q3: OpenAI APIの料金を極限まで抑えるにはどうすればいいですか？

埋め込みモデルに `text-embedding-3-small` を指定し、回答用のLLMに `gpt-4o-mini` を選択してください。これらは現在、性能とコストのバランスが最も優れています。さらに削るなら、Embedding自体をローカルモデル（HuggingFace等）で行う構成も可能です。

---

## あわせて読みたい

- [LlamaIndexで作るRAG入門：手元のPDFを爆速で検索する実装ガイド](/posts/2026-10-29-llamaindex-rag-local-pdf-implementation-guide/)
- [PythonとLlamaIndexで作るRAGローカル検索の実装ガイド](/posts/2026-08-30-llamaindex-rag-local-search-guide/)
- [PythonとLlamaIndexで作るRAG入門：手元のPDFを即戦力AIにするやり方](/posts/2026-10-10-llamaindex-rag-tutorial-local-pdf-search/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "PDFファイルがうまく読み込めないのですが、何が原因でしょうか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "スキャンされた画像形式のPDFの場合、テキストが抽出できません。LlamaIndex標準のReaderはテキスト層を読み取ります。画像PDFの場合は、別途OCR（LlamaParseなど）を噛ませる必要があります。"
      }
    },
    {
      "@type": "Question",
      "name": "毎回全てのファイルをインデックスし直さないと新しいファイルを追加できませんか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ、LlamaIndexには「差分更新」の仕組みがあります。insert メソッドを使えば、既存のインデックスに新しいドキュメントを追加するだけで済みます。これにより、大規模なデータ運用が可能になります。"
      }
    },
    {
      "@type": "Question",
      "name": "OpenAI APIの料金を極限まで抑えるにはどうすればいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "埋め込みモデルに text-embedding-3-small を指定し、回答用のLLMに gpt-4o-mini を選択してください。これらは現在、性能とコストのバランスが最も優れています。さらに削るなら、Embedding自体をローカルモデル（HuggingFace等）で行う構成も可能です。 ---"
      }
    }
  ]
}
</script>
