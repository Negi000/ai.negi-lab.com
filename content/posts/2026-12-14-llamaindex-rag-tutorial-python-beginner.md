---
title: "LlamaIndexとPythonで試すRAG入門：APIに送るデータと保存先"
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

RAGは、質問に関連する文書を検索し、見つかった部分を回答モデルに渡す方法です。ここでは **架空の文書1件だけ**を作り、OpenAI APIを使う最小構成を試します。社内資料、顧客情報や公開してはいけない内容は、文書にも質問にも使わないでください。

## 何が外部APIに送られるか

- **登録時：** 文書の断片を埋め込みモデルへ送り、検索用のベクトルを作ります。
- **検索時：** 質問も埋め込みモデルへ送ります。
- **回答時：** 質問と取得した文書の断片を回答モデルへ渡します。

## 架空の文書を1件検索する

仮想環境を作り、[LlamaIndexのOpenAI版公式チュートリアル](https://developers.llamaindex.ai/python/framework/getting_started/starter_example/)に沿って `llama-index` をインストールします。自分のAPIキーは開発環境の秘密情報管理に設定し、サンプルやGitには書かないでください。APIの利用料金・上限は実行前に確認してください。

```python
from llama_index.core import Document, VectorStoreIndex

demo = Document(text="架空の青空文庫では、閲覧室の目印は青い浮き輪です。")
index = VectorStoreIndex.from_documents([demo])
engine = index.as_query_engine()
print(engine.query("架空の青空文庫で、閲覧室の目印は何ですか？"))
```

「青い浮き輪」に言及するかを確認します。回答の文章は毎回同じとは限らないため、検証では回答だけでなく検索結果に該当する断片が含まれるかも確認します。このコードはフォルダを一括で読み込まず、インデックスをディスクに保存しません。

## オフライン化と保存は別の話

`Settings.llm` をOllamaなどに変更しただけでは、埋め込み処理はそのままです。ローカルで完結させるには `Settings.embed_model` もローカルモデルにし、文書の読み込み・検索先・補助機能も外部へ送信しない構成か確かめます。手順は[ローカル版の公式チュートリアル](https://developers.llamaindex.ai/python/framework/getting_started/starter_example_local/)を参照してください。モデルの初回取得と、取得後の実行時通信は別です。

保存済みインデックスにはベクトルだけでなく、[検索に使う文書の断片](https://developers.llamaindex.ai/python/framework/module_guides/storing/docstores/)が含まれる場合があります。保存したインデックスを読み直すだけでは、元ファイルの修正や削除は反映されません。練習なら取り込む文書を確認して新しく作り直し、不要な旧インデックスも管理対象にしてください。業務で使う場合は[文書更新と削除の仕様](https://developers.llamaindex.ai/python/framework/module_guides/indexing/document_management/)を確認し、検索結果と保存データを別々に検証します。

## よくある質問

### このサンプルに本物の社内資料を入れてよいですか？

いいえ。この例は外部APIを使います。公開してよい架空データと質問だけを使ってください。

### Ollamaに回答を任せれば、検索もローカルになりますか？

いいえ。回答モデルと埋め込みモデルは別設定です。文書・質問の埋め込み、保存先や関連サービスも個別に確認してください。

### 元の文書を消せば保存済みインデックスからも消えますか？

自動では消えません。保存済みインデックスを読み込むだけでは元のフォルダは再走査されず、保存領域に元文書の断片が残る場合があります。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "このサンプルに本物の社内資料を入れてよいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。この例は外部APIを使います。公開してよい架空データと質問だけを使ってください。"
      }
    },
    {
      "@type": "Question",
      "name": "Ollamaに回答を任せれば、検索もローカルになりますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "いいえ。回答モデルと埋め込みモデルは別設定です。文書・質問の埋め込み、保存先や関連サービスも個別に確認してください。"
      }
    },
    {
      "@type": "Question",
      "name": "元の文書を消せば保存済みインデックスからも消えますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "自動では消えません。保存済みインデックスを読み込むだけでは元のフォルダは再走査されず、保存領域に元文書の断片が残る場合があります。"
      }
    }
  ]
}
</script>
