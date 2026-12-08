- 以下のホストというのはなにか？また、何をもっているか、どうやって見るのか？
```
python:3.15-slim：ホストがないのでdocker.io/library/python:3.15-slimのこと（library/はDocker Hubの公式イメージの置き場所）。手元に見ると、PATH・LANG=C.UTF-8・PYTHON_VERSIONの環境変数と、CMD ["python3"]を持っている。USERとWORKDIRはないので、rootで/から始まる。
```

- BuildKitは何をするか？何ならビルドできるのか？

- pathに入っている場所とは？
```
# /usr/local/bin/uv：
# コピー先。PATH に入っている場所なので、uv とだけ書けば実行できる。
COPY --from=ghcr.io/astral-sh/uv:0.13.5 /uv /usr/local/bin/uv
```

- `インストールのときに .py を .pyc にしておく`とあるがなにか？なぜか？

- 何故2つの書き方が有るか？PID 1はexecなのは何故か？ なぜJSONとして読むのか？
```
このDockerfileでは、RUNはシェル形式（&&を使うため）、ENTRYPOINT・CMDはexec形式（PID 1にするため）。
```
- `BuildKitに組み込まれたフロントエンドが使われる。`とは？
