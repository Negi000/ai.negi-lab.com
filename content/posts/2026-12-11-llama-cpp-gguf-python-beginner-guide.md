---
title: "llama.cpp入門：GGUFモデルをCMakeで動かす"
date: 2026-12-11T00:00:00+09:00
slug: "llama-cpp-gguf-python-beginner-guide"
description: "macOS・Linux・Windowsでllama.cppをCMakeでビルドし、GGUFをCLIで試す手順。Python連携とGPU設定は必要な場合だけ追加します。"
cover:
  image: "/images/posts/2026-12-11-llama-cpp-gguf-python-beginner-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "llama.cpp"
  - "GGUF"
  - "ローカルLLM"
  - "CMake"
---

最初は **CLIで小さめのGGUFモデルが1回応答するところ**を目標にします。PythonやGPUは必須ではありません。手順は[llama.cpp公式ビルドガイド](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)に基づき、個別のマシンでの速度は測定していません。

## 1. ビルドする

公式の[リリース一覧](https://github.com/ggml-org/llama.cpp/releases)に環境に合うビルドがあれば、そちらも使えます。ソースから進める場合は、Git・CMake・C/C++コンパイラを用意します。macOSではXcode Command Line Tools、WindowsではVisual Studio Build ToolsのC++環境が一例です。

```sh
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

macOSでは標準でMetalが有効です。NVIDIAでCUDAビルドが必要な場合は、対応するドライバーとCUDA Toolkitを用意し、最初のCMakeコマンドに`-DGGML_CUDA=ON`を追加します。CPUだけで試すならCUDAの準備は不要です。

## 2. GGUFを読み込む

配布元が示すライセンスと用途を確認し、会話用のInstruct系GGUFを1つ選びます。以下の`models/model.gguf`は自分のファイル名に置き換えてください。GGUFはモデルのファイル形式で、すべてのGGUFが同じ量子化方式ではありません。ファイルだけでなく、実行中のバッファや文脈を保持するメモリも必要です。

macOS・Linuxの例：

```sh
./build/bin/llama-cli -m ./models/model.gguf -ngl 0 -c 2048 -n 128 -p "量子化とは何ですか？"
```

Windows PowerShell（Visual Studioのマルチ構成ジェネレーター）の例：

```powershell
.\build\bin\Release\llama-cli.exe -m .\models\model.gguf -ngl 0 -c 2048 -n 128 -p "量子化とは何ですか？"
```

実行ファイルの場所はジェネレーターで変わります。WindowsでNinjaなどを使った場合は`build/bin/`も確認します。`-ngl 0`はGPUへレイヤーを移さない確認用の指定です。GPU対応版で加速したい場合は、確認後にこの指定を見直し、起動ログで実際の割り当てを確認します。`-c`は文脈長、`-n`は最大生成トークン数です。

## 3. Pythonで組み込む場合だけ

Python連携には別プロジェクトの[llama-cpp-python](https://github.com/abetlen/llama-cpp-python#installation)を使います。CLIを動かすだけなら不要です。仮想環境を有効にしてから次を実行します。

```sh
python -m pip install llama-cpp-python
```

```python
from llama_cpp import Llama

llm = Llama(model_path="models/model.gguf", n_ctx=2048, n_gpu_layers=0)
result = llm.create_chat_completion(
    messages=[{"role": "user", "content": "量子化とは何ですか？"}],
    max_tokens=128,
)
print(result["choices"][0]["message"]["content"])
```

Python版のGPU対応はCLIのビルド設定を自動では引き継ぎません。必要ならPython版公式のOS・バックエンド別手順で導入してください。

## よくある質問

### メモリ8GBのPCでも試せますか？

小さめのモデルと短めの文脈から試してください。空きメモリ、モデル、量子化、バックエンドによって必要容量は変わります。

### モデルが見つからないと言われたら？

実行しているフォルダを基準に、-mに指定したGGUFのパスとファイル名を確認してください。WindowsのPowerShellではパスに空白があれば引用符で囲みます。

### モデルを保存すればAPI料金なしで動きますか？

ローカルファイルをCLIで推論する例では外部の推論APIを使いません。ソフトやモデルの取得には通信が必要で、モデルの利用条件は別途確認してください。

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "メモリ8GBのPCでも試せますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "小さめのモデルと短めの文脈から試してください。空きメモリ、モデル、量子化、バックエンドによって必要容量は変わります。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルが見つからないと言われたら？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "実行しているフォルダを基準に、-mに指定したGGUFのパスとファイル名を確認してください。WindowsのPowerShellではパスに空白があれば引用符で囲みます。"
      }
    },
    {
      "@type": "Question",
      "name": "モデルを保存すればAPI料金なしで動きますか？",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "ローカルファイルをCLIで推論する例では外部の推論APIを使いません。ソフトやモデルの取得には通信が必要で、モデルの利用条件は別途確認してください。"
      }
    }
  ]
}
</script>
