---
title: "ローカルLLMを爆速で動かす llama.cpp 使い方とGGUF量子化の基本ガイド"
date: 2026-12-15T00:00:00+09:00
slug: "llamacpp-gguf-local-llm-guide-for-beginners"
draft: true
cover:
  image: "/images/og-default.png"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp 使い方"
  - "GGUF 量子化"
  - "Python ローカルLLM"
  - "RTX 4060 Ti 推論"
---
**所要時間:** 約45分 | **難易度:** ★★★☆☆

## この記事で作るもの

自分のPCリソースを最大限に活用して、Llama 3.1やGemma 2といった最新のAIモデルを高速動作させるPythonスクリプトを作成します。
クラウドAPIを一切使わず、完全にオフラインで動作し、かつ商用利用も検討できる「実務レベルの推論環境」を構築するのがゴールです。
Pythonの基本的な文法（pipでのライブラリインストールや関数の呼び出し）がわかれば、最後まで完走できます。

## 先に確認するスペック・料金

ローカルLLMを動かす上で、最も重要なのは「VRAM（ビデオメモリ）」の容量です。
結論から言うと、8GBあれば7B（70億パラメータ）クラスのモデルが快適に動きますが、実務で使うなら12GB以上のGPUを推奨します。
私はRTX 4090（24GB）を2枚挿していますが、これはあくまで検証用で、一般的にはRTX 3060 12GBやRTX 4060 Ti 16GBがコスパ最強の選択肢です。

Macユーザーであれば、M1/M2/M3チップを搭載しており、メモリ（ユニファイドメモリ）が16GB以上あれば十分に戦えます。
llama.cppはApple Siliconへの最適化が凄まじく、MacBook Airでも驚くほど高速に動作するのが特徴です。
もしメモリが8GBしかない場合は、3Bクラスの軽量モデル（Llama-3.2-3Bなど）を選択すれば動作可能です。

ソフトウェアはすべてオープンソースなので、電気代以外の追加費用は1円もかかりません。
APIの月額課金に疲れた人にとって、この環境構築は最高の投資になります。
ストレージは、1つのモデルあたり5GB〜10GB程度消費するため、空き容量は20GBほど確保しておいてください。

## なぜこの方法を選ぶのか

ローカルでLLMを動かす方法は、OllamaやLM Studioなど他にもありますが、私は「llama.cpp」を推奨します。
理由は単純で、これが最も「中身を制御できる」からです。
Ollamaは裏側でllama.cppを使っていますが、細かいパラメータ調整や、特定の量子化手法を試す際にはブラックボックスが邪魔になります。

また、llama.cppが採用している「GGUF」というファイル形式は、重みデータとメタデータが1つのファイルに完結しているため、管理が圧倒的に楽です。
以前主流だったGGML形式とは異なり、新しいアーキテクチャへの対応も早く、今ローカルLLMを触るならGGUF一択と言っても過言ではありません。
Pythonから呼び出す際も `llama-cpp-python` というライブラリが成熟しており、本番環境への組み込みが容易な点も選定理由です。

## Step 1: 環境を整える

まずは llama.cpp をビルドするためのツールチェーンをインストールします。
「ビルド」と聞くと難しそうですが、コマンドを数行打つだけです。
パッケージマネージャー経由で入れるよりも、自分でビルドしたほうがそのPCのCPU/GPU命令に最適化されるため、推論速度が10〜20%変わります。

Windowsの場合はWSL2（Ubuntu）上、もしくはPowerShellでCMakeを使って行います。
ここでは最もトラブルが少ない、MacおよびLinux（WSL2含む）での手順を示します。

```bash
# リポジトリをクローン
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp

# ビルド（Mac / Apple Siliconの場合）
# METALを有効にすることでGPUアクセラレーションを効かせます
make LLAMA_METAL=1

# ビルド（Windows / NVIDIA GPUの場合）
# CUDAを使用して高速化します。CUDA Toolkitがインストールされている必要があります。
# cmake -B build -DGGML_CUDA=ON
# cmake --build build --config Release
```

`make` コマンドは、ソースコードを自分のPCで実行可能なバイナリ（実行ファイル）に変換しています。
成功すると、ディレクトリ内に `llama-cli` や `llama-quantize` といった実行ファイルが生成されます。

⚠️ **落とし穴:**
Windowsユーザーがネイティブ環境でビルドしようとすると、Visual StudioのC++ビルドツールが入っていないためにエラーになるケースが非常に多いです。
こだわりがなければ、WSL2（Ubuntu）をインストールして、その中で作業することをお勧めします。
また、CUDAを使う場合は、自分のGPUドライバーのバージョンとCUDA Toolkitのバージョンが一致しているか必ず確認してください。

## Step 2: モデルを取得して配置する

llama.cppで動かすためには「GGUF形式」のモデルファイルが必要です。
Hugging Faceには、世界中の有志が量子化したモデルがアップロードされています。
最初は「Llama-3.1-8B-Instruct」を4ビット量子化したもの（Q4_K_M）を探すのがベストです。

量子化とは、モデルの重みの精度を落とすことで、メモリ消費を劇的に減らす技術です。
FP16（元の精度）では15GBほど必要なモデルが、Q4_K_M（4ビット）なら約5GBまで軽量化されます。
私の経験上、4ビットまでなら知能の低下はほとんど感じられず、速度のメリットが大きく上回ります。

```bash
# モデルを格納するディレクトリを作成
mkdir models

# Hugging Faceからモデルをダウンロード（例としてLlama-3.2-1Bを使用）
# 本来はブラウザでhuggingface.coからダウンロードしてmodelsフォルダに入れるのが確実です
curl -L https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF/resolve/main/Llama-3.2-1B-Instruct-Q4_K_M.gguf -o models/llama-3.2-1b.gguf
```

ここでは軽量な1Bモデルを例にしていますが、VRAMが12GB以上あるなら 8Bモデルを選んでください。
「bartowski」氏や「MaziyarPanahi」氏のリポジトリは、量子化の質が高く、常に最新モデルがアップされているのでフォローしておく価値があります。

## Step 3: コマンドラインで動かしてみる

Pythonから動かす前に、まずは llama.cpp 単体で動作確認を行います。
ここで動かない場合は、環境構築に問題があるため、切り分けが容易になります。

```bash
# インタラクティブモード（対話モード）で起動
./llama-cli -m models/llama-3.2-1b.gguf \
  -n 512 \
  --color \
  -p "あなたは優秀なエンジニアです。Pythonで素数を判定する関数を書いてください。" \
  -ngl 99
```

設定項目の意味：
- `-m`: 使用するモデルファイルへのパス
- `-n`: 生成する最大トークン数
- `-p`: プロンプト（命令文）
- `-ngl 99`: 「GPUにオフロードするレイヤー数」です。99に設定しておけば、全レイヤーがGPUに乗ります。GPUメモリが足りない場合は、ここを少しずつ下げますが、基本は最大値でOKです。

### 期待される出力

```text
def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True
```

私の環境（RTX 4090）では、この生成に0.5秒もかかりません。
MacBook Air M2でも、秒間20〜30トークンは出るはずです。
もし出力が極端に遅い（1文字ずつゆっくり出る）場合は、GPUが使われずCPUだけで動いている可能性があります。その際は `-ngl` の設定とビルド時のログを見直してください。

## Step 4: Pythonから実用レベルで呼び出す

コマンドラインで動くことが確認できたら、いよいよPythonから制御します。
`llama-cpp-python` というバインディングライブラリを使います。
これを使うことで、OpenAI APIとほぼ同じ形式でローカルモデルを扱えるようになります。

```bash
# ライブラリのインストール
# GPUを使うための環境変数を設定してインストールするのがコツです
# Mac (Metal) の場合
CMAKE_ARGS="-DGGML_METAL=ON" pip install llama-cpp-python

# Windows/Linux (CUDA) の場合
# CMAKE_ARGS="-DGGML_CUDA=ON" pip install llama-cpp-python
```

では、実用的なスクリプトを書きましょう。
単に回答を得るだけでなく、後から再利用しやすいようにクラス化して実装します。

```python
import os
from llama_cpp import Llama

class LocalAI:
    def __init__(self, model_path):
        # n_gpu_layers=-1 は全レイヤーをGPUに送る設定
        # n_ctx は文脈ウィンドウサイズ。デフォルトは512だが、実務では4096以上に設定する
        if not os.path.exists(model_path):
            raise FileNotFoundError(f"モデルが見つかりません: {model_path}")

        self.llm = Llama(
            model_path=model_path,
            n_gpu_layers=-1,
            n_ctx=4096,
            verbose=False # 起動時のログを抑制
        )

    def generate(self, prompt, system_prompt="あなたは親切なアシスタントです。"):
        # Llama 3 系のフォーマットに合わせて整形
        full_prompt = f"<|begin_of_text|><|start_header_id|>system<|end_header_id|>\n\n{system_prompt}<|eot_id|><|start_header_id|>user<|end_header_id|>\n\n{prompt}<|eot_id|><|start_header_id|>assistant<|end_header_id|>\n\n"

        response = self.llm(
            full_prompt,
            max_tokens=1024,
            stop=["<|eot_id|>"],
            echo=False
        )
        return response["choices"][0]["text"]

# 実行
if __name__ == "__main__":
    MODEL_FILE = "./models/llama-3.2-1b.gguf"
    ai = LocalAI(MODEL_FILE)

    print("AI: 準備完了。質問をどうぞ。")
    user_input = "ローカルLLMを導入する最大のメリットを3つ教えてください。"
    result = ai.generate(user_input)
    print(f"\n回答:\n{result}")
```

このコードのポイントは `n_ctx`（コンテキストサイズ）の設定です。
デフォルトのままだと、長い文章を読み込ませた瞬間にAIが「物忘れ」を始めます。
また、Llama 3のようなモデルには特定のプロンプトテンプレートが必要で、これを無視すると回答の質が著しく低下します。
上記のコードでは、簡易的ながらテンプレートを適用しています。

## よくあるトラブルと解決法

| エラー内容 | 原因 | 解決策 |
|-----------|------|--------|
| `Address already in use` | 前のプロセスが残っている | `pkill -f llama` でプロセスを終了させる |
| `CUDA error: out of memory` | VRAMが足りない | モデルをさらに量子化（Q4→Q3）するか、軽量モデルに変更する |
| `llama_model_load: error loading model` | GGUFファイルが破損している | ダウンロードをやり直す。ブラウザのキャッシュを確認 |
| 推論がめちゃくちゃ遅い | CPUで動作している | `n_gpu_layers` が 0 になっていないか確認し、ビルド時にGPUオプションを指定したか見直す |

## 次のステップ

ここまでで、自分専用の推論環境が手に入りました。
次にやるべきことは、この環境を「外部から叩けるようにする」ことです。
`llama-cpp-python` には、OpenAI APIと互換性のあるWebサーバー機能が内蔵されています。

```bash
python -m llama_cpp.server --model models/llama-3.2-1b.gguf --n_gpu_layers -1
```

これを立ち上げておけば、VS Codeの拡張機能である「Continue」や「Cursor」のバックエンドとして自分のローカルLLMを指定できます。
普段のコーディングを、自分のPC内で動くAIがサポートしてくれる環境は、セキュリティの観点からも実務への導入が容易です。

また、RAG（検索拡張生成）への応用も考えてみてください。
ローカルのPDFファイルを読み込ませて、それに基づいた回答をさせるスクリプトも、llama.cppをベースにすれば数時間で構築可能です。
クラウドの制限（プライバシーポリシーやリクエスト上限）から解放されたAI開発を楽しんでください。

## よくある質問

### Q1: 量子化タイプ（Q4_K_Mなど）はどう選べばいいですか？

実用上のベストバランスは「Q4_K_M」です。精度低下を最小限に抑えつつ、ファイルサイズを大幅に削れます。もしVRAMに余裕があるなら「Q8_0」を選ぶと、ほぼFP16と遜色ない精度になりますが、推論は少し重くなります。

### Q2: 複数のGPUを同時に使うことはできますか？

可能です。llama.cppはマルチGPUをネイティブサポートしています。ビルド時にCUDAを有効にしていれば、レイヤーを複数のGPUに分散してロードします。私は4090を2枚使って、70Bモデルを分割ロードして運用しています。

### Q3: 日本語の能力が低い気がするのですが？

モデルの選定が原因かもしれません。Llama 3自体は強力ですが、日本語特化の微調整が施された「Llama-3-Swallow」や、Alibabaが公開している「Qwen-2.5」シリーズを試してみてください。これらもGGUF形式で公開されており、llama.cppで全く同じ手順で動かせます。

{{< rawhtml >}}
<div style="border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa">
<p style="margin:0 0 4px;font-size:13px;color:#888">📦 この記事に関連する商品（楽天メインで価格確認）</p>
<strong style="font-size:16px">RTX 4060 Ti 16GB</strong>
<p style="color:#555;margin:8px 0;font-size:14px">VRAM 16GBでこの価格は、7B以上のモデルをローカルで動かす際の最適解</p>
<div style="display:flex;gap:8px;flex-wrap:wrap">
<a href="https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F" target="_blank" rel="noopener sponsored" style="padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold">楽天で価格を見る</a>
<a href="https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22" target="_blank" rel="noopener sponsored" style="padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold">Amazonでも確認</a>
</div>
<p style="margin:8px 0 0;font-size:11px;color:#aaa">※アフィリエイトリンクを含みます</p>
</div>
{{< /rawhtml >}}

---

## あわせて読みたい

- [llama.cpp 使い方 入門 GGUF 量子化でローカルLLMを動かす方法](/posts/2026-10-17-llamacpp-gguf-quantization-local-llm-guide/)
- [llama.cpp 使い方 入門：GGUF量子化でローカルLLMを爆速にする方法](/posts/2026-07-12-llama-cpp-gguf-quantization-tutorial-python/)
- [llama.cpp 使い方 入門！低スペックPCでLLMを爆速にするGGUF量子化ガイド](/posts/2026-11-25-llamacpp-gguf-quantization-setup-guide/)

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "量子化タイプ（Q4_K_Mなど）はどう選べばいいですか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "実用上のベストバランスは「Q4KM」です。精度低下を最小限に抑えつつ、ファイルサイズを大幅に削れます。もしVRAMに余裕があるなら「Q80」を選ぶと、ほぼFP16と遜色ない精度になりますが、推論は少し重くなります。"
      }
    },
    {
      "@type": "Question",
      "name": "複数のGPUを同時に使うことはできますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "可能です。llama.cppはマルチGPUをネイティブサポートしています。ビルド時にCUDAを有効にしていれば、レイヤーを複数のGPUに分散してロードします。私は4090を2枚使って、70Bモデルを分割ロードして運用しています。"
      }
    },
    {
      "@type": "Question",
      "name": "日本語の能力が低い気がするのですが？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "モデルの選定が原因かもしれません。Llama 3自体は強力ですが、日本語特化の微調整が施された「Llama-3-Swallow」や、Alibabaが公開している「Qwen-2.5」シリーズを試してみてください。これらもGGUF形式で公開されており、llama.cppで全く同じ手順で動かせます。 {{< rawhtml >}} <div style=\"border:1px solid #e0e0e0;border-radius:8px;padding:16px;margin:20px 0;background:#fafafa\"> <p style=\"margin:0 0 4px;font-size:13px;color:#888\">📦 この記事に関連する商品（楽天メインで価格確認）</p> <strong style=\"font-size:16px\">RTX 4060 Ti 16GB</strong> <p style=\"color:#555;margin:8px 0;font-size:14px\">VRAM 16GBでこの価格は、7B以上のモデルをローカルで動かす際の最適解</p> <div style=\"display:flex;gap:8px;flex-wrap:wrap\"> <a href=\"https://hb.afl.rakuten.co.jp/hgc/5000cbfd.5f52567b.5000cbff.924460a4/?pc=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F&m=https%3A%2F%2Fsearch.rakuten.co.jp%2Fsearch%2Fmall%2FRTX%25204060%2520Ti%252016GB%2F\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:10px 18px;background:#bf0000;color:#fff;text-decoration:none;border-radius:4px;font-size:14px;font-weight:bold\">楽天で価格を見る</a> <a href=\"https://www.amazon.co.jp/s?k=RTX%204060%20Ti%2016GB&tag=negi3939-22\" target=\"blank\" rel=\"noopener sponsored\" style=\"padding:8px 16px;background:#ff9900;color:#fff;text-decoration:none;border-radius:4px;font-size:13px;font-weight:bold\">Amazonでも確認</a> </div> <p style=\"margin:8px 0 0;font-size:11px;color:#aaa\">※アフィリエイトリンクを含みます</p> </div> {{< /rawhtml >}} ---"
      }
    }
  ]
}
</script>
