Whisper (kotoba-tech/kotoba-whisper-v2.2) で日本語音聲を文字起こしし、2人分の話者ラベル附きでテキストファイルに保存します。

[`mise`](https://mise.jdx.dev/) で Python 3.15.2 と uv 0.11.21 を使用します。初囘だけ以下を實行して環境を用意します:

```sh
mise install
mise exec -- uv sync
```

Black と flake8 は開發依存として `uv sync` でインストールされます。整形と檢查は以下のコマンドで行へます:

```sh
mise exec -- uv run black .
mise exec -- uv run black --check .
mise exec -- uv run flake8 .
```

呼び出し方:

```sh
#!/bin/bash
set -eux

mise exec -- uv sync

ffmpeg -i ./*.mp4 \
       -ac 1 \
       -af "loudnorm" \
       -ar 16000 \
       meeting.wav

set +x
#云々="$(echo -n '云々' | openssl enc -e -aes-256-cbc -pbkdf2 -base64 -pass 'pass:云々')"
HF_TOKEN="$(echo "$云々" | openssl enc -d -aes-256-cbc -pbkdf2 -base64 -pass 'pass:云々')"
set -x
export HF_TOKEN
mise exec -- uv run python dictate.py meeting.wav
```
