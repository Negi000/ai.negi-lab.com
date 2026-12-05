---
title: "Apple SiliconのMacでMLX LMを試す：日本語生成とストリーミング"
date: 2026-12-05T00:00:00+09:00
slug: "apple-silicon-mlx-local-llm-guide"
cover:
  image: "/images/posts/2026-12-05-apple-silicon-mlx-local-llm-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "MLX"
  - "Apple Silicon"
  - "ローカルLLM"
  - "Qwen"
---

Apple Silicon搭載のMacで、[MLX LM](https://github.com/ml-explore/mlx-lm)を使って小さなモデルの日本語生成を試します。初回にモデルをダウンロードしますが、この例の推論はMac上で行います。コードは公式APIに合わせた例で、実機の速度やメモリは測定していません。

## 仮想環境を用意する

Apple Silicon向けのPythonを使用します。インストール条件は[MLX LM公式リポジトリ](https://github.com/ml-explore/mlx-lm#installation)で確認できます。

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U mlx-lm
```

## 日本語を逐次表示する

例は日本語にも対応するQwen2.5 Instructの[1.5B・4bit MLX変換版](https://huggingface.co/mlx-community/Qwen2.5-1.5B-Instruct-4bit)です。最初はこの程度のモデルで手順を確認し、必要に応じて大きくします。下記を `main.py` として保存し、仮想環境で `python main.py` を実行します。

```python
from mlx_lm import load, stream_generate
from mlx_lm.sample_utils import make_sampler

model, tokenizer = load("mlx-community/Qwen2.5-1.5B-Instruct-4bit")
messages = [
    {"role": "user", "content": "日本語で、雨の日の散歩の楽しみを3つ挙げてください。"},
]
prompt = tokenizer.apply_chat_template(
    messages, tokenize=False, add_generation_prompt=True
)

sampler = make_sampler(temp=0.7)
for chunk in stream_generate(
    model, tokenizer, prompt, max_tokens=160, sampler=sampler
):
    print(chunk.text, end="", flush=True)
print()
```

[公式のPython利用例](https://github.com/ml-explore/mlx-lm#python)では、生成途中の断片に `stream_generate` を使います。全文をまとめて受け取りたい場合は `generate` に切り替えます。温度はどちらも `sampler=make_sampler(temp=0.7)` で指定し、`generate(..., temp=0.7)` とは書きません。 `max_tokens` は生成するトークン数の上限で、日本語の文字数ではありません。

## Macを買い替える前に確認すること

モデルのダウンロード容量と、実行時のメモリ使用量は同じではありません。長い入力や同時に使うアプリもメモリを消費します。まずは短い入力で動かし、アクティビティモニタのメモリプレッシャーを見ながら、実際に使う長さまで少しずつ試すと判断しやすくなります。遅さが気になる場合も、初回ダウンロード時間と、ダウンロード後の推論時間は分けて比べてください。

## あわせて読みたい

- [Apple SiliconでLLMを動かすならMLX一択！MLX 使い方 入門](/posts/2026-09-10-mlx-apple-silicon-llm-tutorial/)
- [MLX 使い方 入門：Apple SiliconでローカルLLMを爆速で動かす実践ガイド](/posts/2026-11-01-apple-silicon-mlx-local-llm-tutorial/)
- [MLX 使い方 入門 Apple Silicon MacでローカルLLMを高速化する方法](/posts/2026-11-03-mlx-apple-silicon-local-llm-tutorial/)
