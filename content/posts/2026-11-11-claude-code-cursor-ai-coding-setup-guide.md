---
title: "Claude CodeとCursorの使い分け：FastAPIで小さな天気APIを作る"
date: 2026-11-11T00:00:00+09:00
slug: "claude-code-cursor-ai-coding-setup-guide"
cover:
  image: "/images/posts/2026-11-11-claude-code-cursor-ai-coding-setup-guide.jpg"
  alt: "AI generated thumbnail"
  relative: false
categories:
  - "AI Guide"
tags:
  - "Claude Code 使い方"
  - "Cursor 併用"
  - "AIコーディング"
  - "FastAPI 自動生成"
description: "Claude CodeとCursorの役割分担を、東京の気温を表示するFastAPIの例で確認します。"
---
Cursor は差分の確認や細かい編集に、Claude Code は同じフォルダでの調査やテストに使います。どちらか一つでも開発できますが、同じファイルを両方から同時に書き換えないのがコツです。

## 準備：専用GPU・API前払いは必須ではない

[Anthropic の公式要件](https://code.claude.com/docs/en/setup#system-requirements)では、Claude Code の CLI は RAM 4 GB 以上、x64 または ARM64、インターネット接続が必要です。これは CLI 単体の要件で、Cursor や他のアプリを同時に使う場合の推奨容量ではありません。専用 GPU は要件に含まれません。

Claude Code は対応する Claude プランや Anthropic Console など、[利用可能な認証方法](https://code.claude.com/docs/en/quickstart)から選べます。API の従量課金は Console などの利用経路を選んだ場合の話で、一律の前払い額や API Tier はありません。Cursor の利用枠や料金は別に確認してください。

## 小さな天気APIで試す

Cursor で空の作業フォルダを開き、以下を `main.py` として保存します。東京の座標に対して、Open-Meteo の気温を 1 件返す例です。返るのは気象モデルに基づく値で、観測所の実測値とは限りません。

```python
import httpx
from fastapi import FastAPI, HTTPException

app = FastAPI()

@app.get("/weather")
async def weather():
    try:
        async with httpx.AsyncClient(timeout=5.0) as client:
            response = await client.get(
                "https://api.open-meteo.com/v1/forecast",
                params={
                    "latitude": 35.6895,
                    "longitude": 139.6917,
                    "current": "temperature_2m",
                    "timezone": "Asia/Tokyo",
                },
            )
            response.raise_for_status()
            data = response.json()
            value = data["current"]["temperature_2m"]
            unit = data["current_units"]["temperature_2m"]
    except httpx.TimeoutException as exc:
        raise HTTPException(status_code=504, detail="Weather API timeout") from exc
    except (httpx.HTTPError, ValueError, KeyError, TypeError) as exc:
        raise HTTPException(status_code=502, detail="Weather API unavailable") from exc
    return {"city": "Tokyo", "temperature": value, "unit": unit}
```

Python の仮想環境を使い、同じターミナルで依存関係を入れて起動します。例は PowerShell 用です。

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install fastapi uvicorn httpx
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8000
```

[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) を開いて `GET /weather` を実行します。通信できれば都市名・気温・単位が返ります。ローカルサーバーは外部に公開せず、確認後に Ctrl+C で終了します。[FastAPI の起動ガイド](https://fastapi.tiangolo.com/tutorial/first-steps/)・[Open-Meteo の仕様](https://open-meteo.com/en/docs)も参照してください。商用に使う場合は Open-Meteo の利用条件を別に確認します。

## 2つのツールをどう使い分けるか

Cursor のターミナルから、[公式手順](https://code.claude.com/docs/en/setup)でインストール済みの `claude` を起動します。最初は「`main.py` は変更せず、正常・タイムアウト・異常な応答の3ケースを、外部APIを呼ばない方法でテストする案を出して」と頼みます。案を読んでからテストだけを書かせ、Cursor で差分を確認します。最後に、許可した変更だけをコミットします。機密情報や環境変数の実値は、プロンプトやテストに入れないでください。

本記事は構成例です。速度の比較や機材別の性能測定は行っていません。
