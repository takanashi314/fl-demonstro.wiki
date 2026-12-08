# Dockerfileの命令と、起動から起動完了まで（04）

前半は`Dockerfile`の全命令の記法・フラグ、後半はコンテナが起動してからgunicornのワーカーがリクエストを受け付けるまでの、プロセスとコマンドの動き。

対象は`Dockerfile`と`docker/entrypoint.sh`（mainの`c7fa369`の時点）。

抜粋の1行目に行番号を書いている。コメントは省き、幅60を超える行は`\`で折り返している（Dockerfileとしても同じ意味）。

なぜその設定にしたかは`Dockerfile`のコメントに書いてあるので、ここでは記法・用語・フラグの意味を中心に書く。

## 用語

- **イメージ**：コンテナの元になる、ファイルシステムと設定（環境変数・ユーザー・起動コマンドなど）の組。読み取り専用。
- **レイヤー**：`RUN`・`COPY`などが作る、ファイルシステムの差分。イメージはレイヤーを重ねたもの。
- **ビルドキャッシュ**：命令と入力が前回と同じなら、その命令を実行せずに前回のレイヤーを使う仕組み。1つの命令でキャッシュが外れると、それより後の命令はすべてやり直しになる。
- **ビルドコンテキスト**：`docker build`に渡すフォルダ（`compose.yaml`の`build: .`）。`COPY`のコピー元はこの中だけで、`.dockerignore`に書いたものは最初から送られない。
- **BuildKit**：今のDockerのビルドエンジン。`RUN --mount`などは、BuildKitでしか使えない。
- **フロントエンド**：Dockerfileを解釈して、BuildKitが実行できる形に変えるもの。`# syntax=`で選ぶ。
- **ステージ（段）**：`FROM`から次の`FROM`までのまとまり。ステージごとに別のファイルシステムを持つ。
- **マルチステージビルド**：ステージを2つ以上使うビルド。前のステージから必要なファイルだけを`COPY --from`で持ってくる。
- **レジストリ**：イメージを置くサーバー。名前にホストがなければDocker Hub（`docker.io`）。`ghcr.io`はGitHubのレジストリ。
- **タグ・ダイジェスト**：イメージの指定方法。タグ（`:3.15-slim`）は付け替えられる名前で、中身は変わりうる。ダイジェスト（`@sha256:...`）は中身のハッシュで、中身が固定される。
- **PID 1**：コンテナの中で最初に起動したプロセス。`docker stop`のSIGTERMはPID 1にだけ送られる。

## 共通の記法

### 命令の形

1行が`命令 引数`の形。命令は大文字・小文字を区別しないが、引数と見分けるために大文字で書く慣習。

### コメントとパーサーディレクティブ

- 行頭の`#`はコメント。行の途中の`#`はコメントにならず、引数の一部になる。
- ファイルの先頭の`# 名前=値`は、コメントではなくパーサーディレクティブ（パーサーへの指示）。使えるのは`syntax`・`escape`・`check`。
- BuildKitは、コメント・空行・命令を1つでも読むと、それ以降はディレクティブを探さない。そのため`# syntax=`は1行目に置く。

### 行の継続

行末の`\`で、次の行に続ける。`\`はエスケープ文字で、`# escape=`で変えられる（Windowsのパスを書くときに`` ` ``にするため）。`\`の後ろに空白があると、継続にならない。

### 変数の置き換え

- `$名前`・`${名前}`は、BuildKitがビルドのときに置き換える。`${名前:-既定値}`・`${名前:+値}`も使える。
- 置き換わるのは`ENV`・`COPY`・`WORKDIR`・`USER`・`EXPOSE`・`FROM`などの引数。`ENV`で定義した変数は、後の命令で使える。
- `RUN`のシェル形式の`$`は、BuildKitではなくシェルが実行時に置き換える。exec形式（下）では、どちらも置き換えない。

### exec形式とシェル形式

`RUN`・`CMD`・`ENTRYPOINT`には、2つの書き方がある。

- **exec形式**：`["実行ファイル", "引数", ...]`。JSONの配列として読まれ、シェルを通さずに直接実行する。JSONなので、引用符はダブルクォートでなければならない。シングルクォートで書くとJSONとして読めず、シェル形式として扱われる。
- **シェル形式**：`命令 文字列`。`/bin/sh -c "文字列"`として実行する（`SHELL`命令で変えられる）。`&&`・パイプ・`$`の置き換えなど、シェルの機能が使える。

このDockerfileでは、`RUN`はシェル形式（`&&`を使うため）、`ENTRYPOINT`・`CMD`はexec形式（PID 1にするため）。

### パスの基準

- `COPY`のコピー元は、ビルドコンテキストからの相対パス。`../`でコンテキストの外は指せない。
- コピー先や`RUN`の作業場所の相対パスは、`WORKDIR`からの相対パス。

## syntax

```dockerfile
# Dockerfile:1
# syntax=docker/dockerfile:1
```

- パーサーディレクティブ（上）。値は、フロントエンドのイメージの名前。
- `docker/dockerfile:1`は、Docker Hubの`docker/dockerfile`イメージのタグ`1`で、1.xの最新版を指す。BuildKitはビルドのたびにこのイメージを確かめ、Docker本体を更新しなくても新しい書き方が使える。
- 書かなければ、BuildKitに組み込まれたフロントエンドが使われる。

## FROM（1段目）

```dockerfile
# Dockerfile:20
FROM python:3.15-slim AS builder
```

記法：`FROM [--platform=<プラットフォーム>] <イメージ>[:<タグ>|@<ダイジェスト>] [AS <名前>]`

- `python:3.15-slim`：ホストがないので`docker.io/library/python:3.15-slim`のこと（`library/`はDocker Hubの公式イメージの置き場所）。手元に見ると、`PATH`・`LANG=C.UTF-8`・`PYTHON_VERSION`の環境変数と、`CMD ["python3"]`を持っている。`USER`と`WORKDIR`はないので、rootで`/`から始まる。
- `AS builder`：ステージに名前を付ける。後で`COPY --from=builder`のように参照する。名前を付けなくても、0から数えた番号（`--from=0`）で参照できるが、順番を変えると壊れる。

## COPY --from（イメージから）

```dockerfile
# Dockerfile:30
COPY --from=ghcr.io/astral-sh/uv:0.13.5 \
     /uv /usr/local/bin/uv
```

記法：`COPY [フラグ...] <コピー元>... <コピー先>`

- `--from=`：コピー元を、ビルドコンテキストではなく、別のステージかイメージにする。値にはステージの名前・番号・イメージの名前が書ける。ステージの名前と一致しなければ、イメージとして取ってくる。
- `/uv`：コピー元。`--from`のイメージの中の絶対パス。`ghcr.io/astral-sh/uv`は`/uv`と`/uvx`だけが入ったイメージ（手元で`docker export`して確かめた）。
- `/usr/local/bin/uv`：コピー先。末尾に`/`がないので、`uv`という名前のファイルとして置く。
- イメージは丸ごと使うのではなく、指定したファイルだけを取り出す。uvのイメージのほかのレイヤーは、出来上がるイメージに入らない。

## ENV（1段目）

```dockerfile
# Dockerfile:45-47
ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never
```

記法：`ENV <名前>=<値> [<名前>=<値> ...]`

- 1つの`ENV`に複数書ける。値に空白を含むときは、引用符で囲むか`\ `でエスケープする。
- 古い記法の`ENV 名前 値`（`=`なし）もあるが、1つしか書けず、値の空白の扱いが分かりにくいので使わない。
- 設定した環境変数は、後の`RUN`と、このステージから作ったコンテナに引き継がれる。次の`FROM`では、新しい元のイメージの環境変数から始まるので、2段目には引き継がれない。
- `UV_COMPILE_BYTECODE`・`UV_LINK_MODE`・`UV_PYTHON_DOWNLOADS`は、それぞれ`uv`の`--compile-bytecode`・`--link-mode`・`--no-python-downloads`と同じ意味の環境変数。
  - `UV_LINK_MODE`の値は`clone`（Linuxの既定。コピーオンライト）・`copy`・`hardlink`・`symlink`のどれか。
  - `UV_PYTHON_DOWNLOADS`の値は`automatic`（既定）・`manual`・`never`のどれか。

## WORKDIR

```dockerfile
# Dockerfile:50
WORKDIR /app
```

- 後の`RUN`・`COPY`・`CMD`・`ENTRYPOINT`の作業フォルダを決める。コンテナの起動時の作業フォルダにもなる。
- フォルダがなければ作る。このときの所有者はroot（`USER`より前なので）。
- 相対パスで書くと、直前の`WORKDIR`からの相対パスになる。
- 2段目でも、もう一度書いている（117行目）。`WORKDIR`も`ENV`と同じく、次のステージに引き継がれないため。

## COPY（ビルドコンテキストから）

```dockerfile
# Dockerfile:57
COPY pyproject.toml uv.lock ./
```

```dockerfile
# Dockerfile:81-82
COPY README.md ./
COPY src ./src
```

- コピー元が2つ以上のときは、コピー先を`/`で終わるフォルダにする決まり。`./`は`WORKDIR`の`/app`。
- コピー元がフォルダのときは、フォルダそのものではなく中身をコピーする。`COPY src ./src`は「`src/`の中身を`/app/src/`に」という意味で、`COPY src ./`と書くと`/app/fl_demonstro/`になってしまう。
- コピー先のフォルダがなければ作る。
- キャッシュは、コピー元のファイルの中身（とパーミッション）のチェックサムで決まる。更新日時だけが変わっても、キャッシュは外れない。
- ファイルの実行権限は、そのまま持ってくる。所有者は`--chown`を付けなければroot。

## RUN --mountとuv sync（依存パッケージ）

```dockerfile
# Dockerfile:76-77
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-install-project
```

記法：`RUN [--mount=<オプション>] <コマンド>`（シェル形式）

`RUN`は、コマンドを実行し、ファイルシステムの変化を新しいレイヤーにする。キャッシュは、コマンドの文字列（と前のレイヤー）で決まる。コマンドの外の変化（パッケージの新しい版が出たなど）は見ないので、文字列が同じなら前回の結果をそのまま使う。

### --mountのオプション

`--mount=`の値は、`キー=値`をカンマで区切って並べる。

- `type=cache`：BuildKitが管理するキャッシュ用のフォルダを、この`RUN`の間だけ付ける。中身はビルドをまたいで残るが、レイヤーには入らず、`RUN`のキャッシュの判定にも使われない。
- `target=/root/.cache/uv`：付ける場所。uvの既定のキャッシュの場所は`$XDG_CACHE_HOME/uv`か`~/.cache/uv`で、rootの`~`は`/root`。
- 書いていないオプションは、既定値になる。
  - `id`：キャッシュを見分ける名前。既定は`target`の値なので、94行目の`RUN`と同じキャッシュになる。
  - `sharing`：同時に動くビルドが同じキャッシュを使うときの扱い。既定は`shared`（同時に読み書きする）。ほかに`private`（同時なら別のキャッシュを作る）・`locked`（終わるまで待つ）。
  - `uid`・`gid`・`mode`：フォルダの所有者と権限。既定は`0`・`0`・`0755`。

### uv sync

`uv sync`は、プロジェクトの仮想環境（既定は`./.venv`）を作り、`uv.lock`のとおりにする。入っていないものは入れ、`uv.lock`にないものは消す（消さないなら`--inexact`）。

- `--locked`：`uv.lock`が変わらないことを確かめる。`pyproject.toml`と食い違っていて、`uv.lock`を書き換える必要があれば失敗する。
  - 似たフラグの`--frozen`は、食い違いを確かめずに`uv.lock`をそのまま使う。
  - どちらも付けなければ、必要なら`uv.lock`を書き換えてから入れる。
- `--no-dev`：`[dependency-groups]`の`dev`グループを入れない。uvは既定で`dev`グループも入れる。
- `--no-install-project`：依存パッケージだけを入れ、プロジェクト（`fl_demonstro`）自体は入れない。
- 各フラグは、環境変数でも指定できる（`UV_LOCKED`・`UV_NO_DEV`・`UV_NO_INSTALL_PROJECT`）。

## RUN uv sync（アプリ）

```dockerfile
# Dockerfile:94-95
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-dev --no-editable
```

- `--mount`・`--locked`・`--no-dev`は、76行目と同じ。
- `--no-install-project`がないので、プロジェクトも入れる。
- `--no-editable`：プロジェクトを、editableではない形で入れる。
  - editable（既定）：site-packagesに`.pth`ファイルを置き、`src/`を`sys.path`に足す。コードは`src/`から読まれる。
  - `--no-editable`：ビルドバックエンド（`pyproject.toml`の`build-backend`の`uv_build`）でwheelを作り、site-packagesにコピーする。

## FROM（2段目）

```dockerfile
# Dockerfile:101
FROM python:3.15-slim
```

- 新しいステージを始める。ファイルシステムも`ENV`・`WORKDIR`・`USER`も、元のイメージの状態に戻る。
- 最後のステージが、出来上がるイメージになる（`docker build --target=builder`のように、途中のステージを指定することもできる）。
- BuildKitは、最後のステージに必要なステージだけをビルドする。1段目は`COPY --from=builder`で参照されているので、ビルドされる。

## RUN groupadd・useradd

```dockerfile
# Dockerfile:115
RUN groupadd --system app \
    && useradd --system --gid app --create-home app
```

- `&&`：シェルの記法で、左が成功（終了ステータス0）したときだけ右を実行する。1つの`RUN`にまとめると、レイヤーも1つになる。
- `groupadd --system app`（短い形は`-r`）：システム用のグループ`app`を作る。GIDは`/etc/login.defs`の`SYS_GID_MIN`〜`SYS_GID_MAX`（既定は100〜999）から、大きい方から選ばれる（今は999）。
- `useradd`のフラグ：
  - `--system`（`-r`）：システム用のユーザーを作る。UIDは`SYS_UID_MIN`〜`SYS_UID_MAX`から選ばれる（今は999）。パスワードの期限を設けず、ホームディレクトリも作らない。
  - `--gid app`（`-g`）：主グループを、既存の`app`グループにする。Debianは`USERGROUPS_ENAB yes`なので、書かないと同じ名前のグループを作ろうとして、`group app exists`で失敗する（手元で確かめた）。
  - `--create-home`（`-m`）：ホームディレクトリ（`/home/app`）を作る。
  - 最後の`app`：ユーザー名。
- ログインシェルは`/etc/default/useradd`の`SHELL=/bin/sh`になる。

## COPY --from（ステージから）

```dockerfile
# Dockerfile:124
COPY --from=builder /app/.venv /app/.venv
```

- `--from=builder`：20行目で名前を付けたステージから、そのステージの最終的なファイルシステムの中をコピーする。
- コピー元がフォルダなので中身をコピーし、コピー先`/app/.venv`がなければ作る。
- 仮想環境の`bin/python`は、`/usr/local/bin/python3`へのシンボリックリンク（`pyvenv.cfg`の`home`も`/usr/local/bin`）。シンボリックリンクはそのままコピーされるので、2段目にも同じ場所にPythonがあることが前提になる（同じ`python:3.15-slim`を使う理由）。

## COPY（マイグレーションとスクリプト）

```dockerfile
# Dockerfile:126
COPY migrations ./migrations
```

```dockerfile
# Dockerfile:129
COPY docker/entrypoint.sh /usr/local/bin/entrypoint.sh
```

- 記法は57行目と同じ。
- `entrypoint.sh`の実行権限は、Gitに記録したモード（`100755`）がそのまま持ち込まれる。権限がなければ、起動時に`permission denied`になる。

## RUN mkdir・chown

```dockerfile
# Dockerfile:138
RUN mkdir -p /app/instance && chown app:app /app/instance
```

- `mkdir -p`（`--parents`）：途中のフォルダもまとめて作り、すでにあってもエラーにしない。
- `chown app:app`：所有者を`ユーザー:グループ`の形で変える。`app:`（グループを省いて`:`を付ける）なら、ユーザーの主グループになる。
- フォルダ自体の所有者だけを変える。中身もまとめて変えるなら`-R`。

## ENV（2段目）

```dockerfile
# Dockerfile:157-162
ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    FLASK_APP=fl_demonstro \
    APP_ENV=production \
    INSTANCE_PATH=/app/instance
```

- 記法は45行目と同じ。
- `$PATH`は、ビルドのときにBuildKitが、この時点の`PATH`（元のイメージの`/usr/local/bin:...`）に置き換える。イメージに保存されるのは置き換えた後の文字列。
- 値を引用符で囲むと、引用符は値に含まれない。
- `PYTHONDONTWRITEBYTECODE`・`PYTHONUNBUFFERED`は、Pythonの`-B`・`-u`オプションと同じ意味の環境変数。空でない値なら有効になる（`0`でも有効）。
- ここで設定した値は、イメージの設定として保存される。`compose.yaml`の`environment:`で、同じ名前を上書きできる。

## USER

```dockerfile
# Dockerfile:165
USER app
```

記法：`USER <ユーザー>[:<グループ>]`（名前でもUID・GIDでもよい）

- 後の`RUN`と、コンテナの起動時のプロセス（`ENTRYPOINT`・`CMD`）を、このユーザーで動かす。
- `COPY`で置くファイルの所有者には効かない（`--chown`で指定する）。
- グループを書かなければ、`/etc/passwd`の主グループ（`app`）になる。
- 起動時に`docker run --user`や`compose.yaml`の`user:`で上書きできる。
- 書かなければ元のイメージの設定を引き継ぎ、どこにもなければroot。

## EXPOSE

```dockerfile
# Dockerfile:171
EXPOSE 8000
```

記法：`EXPOSE <ポート>[/<プロトコル>] ...`

- プロトコルを書かなければ`tcp`。`8000/udp`のように書ける。
- イメージの設定に記録されるだけで、ポートを開けるわけではない。
- `docker run -P`では、`EXPOSE`したポートがパソコン側の空いているポートにつながる。`compose.yaml`の`ports`や`docker run -p`は、`EXPOSE`がなくても使える。

## ENTRYPOINT

```dockerfile
# Dockerfile:179
ENTRYPOINT ["entrypoint.sh"]
```

- exec形式。`entrypoint.sh`はパスでなく名前なので、`PATH`から探される（`/usr/local/bin`）。
- コンテナの起動時に、`ENTRYPOINT`の後ろに`CMD`が引数として付く。
- `ENTRYPOINT`を設定すると、元のイメージから引き継いだ`CMD`（`python3`）は消える。このDockerfileでは、自分で`CMD`を書いている。
- 起動時に`docker run --entrypoint`や`compose.yaml`の`entrypoint:`で上書きできる。

`ENTRYPOINT`と`CMD`の組み合わせ：

- **ENTRYPOINTがexec形式**：`ENTRYPOINT`＋`CMD`の配列を実行する（このDockerfile）。
- **ENTRYPOINTがシェル形式**：`/bin/sh -c "ENTRYPOINT"`を実行し、`CMD`も起動時の引数も無視される。
- **ENTRYPOINTなし**：`CMD`だけを実行する。

## CMD

```dockerfile
# Dockerfile:193
CMD ["gunicorn", "--bind", "0.0.0.0:8000", \
     "--workers", "2", "--access-logfile", "-", \
     "fl_demonstro:create_app()"]
```

- exec形式。`ENTRYPOINT`があるので、実行ファイルではなく、`entrypoint.sh`への引数になる。`entrypoint.sh`の`exec "$@"`が、これをgunicornとして実行する。
- 起動時に`docker run <イメージ> <引数>`や`compose.yaml`の`command:`を書くと、`CMD`だけが置き換わる（`ENTRYPOINT`は残る）。
- 配列の要素はそのまま引数になる。`"--bind", "0.0.0.0:8000"`のように、フラグと値を別の要素にする（`"--bind 0.0.0.0:8000"`を1つの要素にすると、空白を含む1つの引数になる）。

### gunicornのフラグ

- `--bind 0.0.0.0:8000`（`-b`）：待ち受けるアドレスとポート。`0.0.0.0`は、コンテナのすべてのネットワークインターフェース。既定は`127.0.0.1:8000`（環境変数`PORT`があれば`0.0.0.0:$PORT`）。複数回書ける。
- `--workers 2`（`-w`）：ワーカープロセスの数。既定は1（環境変数`WEB_CONCURRENCY`があればその値）。
- `--access-logfile -`：アクセスログの出力先。`-`は標準出力。既定はなし（出さない）。エラーログ（`--error-logfile`）は既定で標準エラーに出る。
- `fl_demonstro:create_app()`：フラグではなく、位置引数のアプリの指定。`モジュール:名前`の形で、`()`を付けると関数として呼ぶ（`docs/6A.md`の7章の8）。

## 命令の結果がどこに残るか

- **レイヤー（ファイルシステム）を作る**：`RUN`・`COPY`。`RUN --mount`で付けたフォルダの中身は残らない。
- **イメージの設定だけを変える**：`ENV`・`WORKDIR`・`USER`・`EXPOSE`・`ENTRYPOINT`・`CMD`。`docker image inspect`の`Config`に入り、コンテナの起動時に使われる。
- **ビルドのときだけ使う**：`# syntax=`・`FROM ... AS`の名前・1段目のすべて（出来上がるイメージに残るのは、`COPY --from=builder`でコピーした`/app/.venv`だけ）。

## 起動から起動完了まで

`docker compose up`でwebコンテナが起動してから、gunicornのワーカーがリクエストを受け付けられるようになるまで。

Docker側の準備（ネットワーク・ボリューム・Redisの起動）は`docs/06.md`のC〜E、`create_app()`の中身は`docs/6A.md`の7章にあるので、ここではプロセスとコマンドの動きを追う。

### 全体の流れ

```text
PID 1: sh entrypoint.sh gunicorn ...
 ├─ 子プロセス: flask db upgrade
 │   ├─ create_app()
 │   └─ Alembic（migrations/）
 │   （終了）
 └─ exec → PID 1: gunicorn（master）
     ├─ ワーカー1: create_app() → 待ち受け
     └─ ワーカー2: create_app() → 待ち受け
```

### 1. 最初のプロセス

- Dockerは、イメージの設定（`docker image inspect`の`Config`）からプロセスを作る。
  - ユーザー：`User`の`app`（`USER`）
  - 作業フォルダ：`WorkingDir`の`/app`（`WORKDIR`）
  - 環境変数：`Env`（`ENV`）に、`compose.yaml`の`environment:`を足したもの
  - 引数：`Entrypoint`と`Cmd`をつなげた`entrypoint.sh gunicorn --bind 0.0.0.0:8000 ... fl_demonstro:create_app()`
- `entrypoint.sh`はパスではないので、コンテナの`PATH`から`/usr/local/bin/entrypoint.sh`が見つかる。
- カーネルは、ファイルの先頭の`#!/bin/sh`（シバン）を見て、`/bin/sh /usr/local/bin/entrypoint.sh gunicorn ...`として実行する。`python:3.15-slim`の`/bin/sh`は、`dash`へのシンボリックリンク。
- このshがPID 1になる。`CMD`の8つの要素は、shの位置パラメータ`$1`〜`$8`になる。

### 2. entrypoint.sh

```sh
# docker/entrypoint.sh:1-8
#!/bin/sh
# （コメントは省略）
set -e

flask db upgrade

exec "$@"
```

- `set -e`：shの`-e`（errexit）オプションを有効にする。終了ステータスが0以外のコマンドがあると、その時点でスクリプトを終える。ただし、`if`・`while`の条件、`&&`・`||`の最後以外、`!`を付けたコマンドの失敗では終わらない。
- `flask db upgrade`：子プロセスとして実行し、終わるまで待つ（3）。
  - 失敗するとshが終わり、PID 1が終わるのでコンテナも終わる。
  - `compose.yaml`の`restart: unless-stopped`により、Dockerが起動し直す。
- `exec "$@"`：
  - `"$@"`：位置パラメータを、1つずつ別の引数として展開する（`"$1" "$2" ...`と同じ）。`"$*"`は全体を1つの引数にまとめ、引用符のない`$@`は空白で分割し直すので、どちらも空白を含む引数を壊す。
  - `exec`：子プロセスを作らず、今のプロセス（PID 1のsh）をそのコマンドに置き換える。PIDは1のままで、環境変数と作業フォルダも引き継ぐ。
  - `gunicorn`はパスではないので、shが`PATH`の先頭の`/app/.venv/bin`から見つける。

### 3. flask db upgrade

- `/app/.venv/bin/flask`は、パッケージのインストール時に作られたスクリプト。1行目が`#!/app/.venv/bin/python`なので、仮想環境のPythonで`flask.cli`の`main()`を呼ぶ。`uv run`や仮想環境の有効化（activate）がなくても、この仮想環境のパッケージが使われる。
- `.env`の読み込み：python-dotenvが入っているので、`flask`は作業フォルダから上へ`.env`・`.flaskenv`を探す。イメージにはないので、何も読まない。
- サブコマンドの探し方（`flask/cli.py:617-642`）：
  - `db`は、`flask`の組み込みのコマンド（`run`・`shell`・`routes`）ではない。
  - そのため`flask`は、`FLASK_APP=fl_demonstro`からアプリを読み込み（`create_app()`を呼ぶ）、アプリコンテキストを開いてから、`app.cli`の中で`db`を探す。
  - `db`のコマンド群は、`create_app()`の中の`migrate.init_app()`が`app.cli`に足したもの（`docs/6A.md`の7章の26）。
  - つまり`flask db upgrade`は、マイグレーションの前に必ず`create_app()`を1回通る。`create_app()`が失敗すると、マイグレーションまで進まない。
- `upgrade`の引数とフラグ（このDockerfileでは、どれも書いていない）：
  - `revision`（位置引数）：どの版まで上げるか。既定は`head`（最新）。
  - `-d`・`--directory`：マイグレーションのフォルダ。省略すると`Migrate`の既定の`migrations`で、作業フォルダからの相対パス。`WORKDIR /app`なので`/app/migrations`になり、`COPY migrations ./migrations`の置き場所と合う。
  - `--sql`：DBに流さず、SQLを表示するだけ（オフラインモード）。
  - `--tag`・`-x`（`--x-arg`）：`migrations/env.py`に渡す任意の値。
- Alembicが`migrations/alembic.ini`と`migrations/env.py`を読み、`alembic_version`テーブルの版から`head`までのマイグレーションを順に流す（`docs/06.md`の76〜79）。
- 終わると、`flask`のプロセスは終了ステータス0で終わり、shは次の行へ進む。このプロセスで作ったアプリやエンジンは、プロセスと一緒に消える。

### 4. gunicornのmaster

- `/app/.venv/bin/gunicorn`も、`flask`と同じく仮想環境のPythonで動くスクリプト。`exec`されたので、PID 1になる。
- 設定は、作業フォルダの`gunicorn.conf.py`（`-c`・`--config`の既定値）→環境変数`GUNICORN_CMD_ARGS`→コマンドラインの順に読み、後のものが優先される（`gunicorn/app/base.py:171-196`）。今はファイルも環境変数もないので、`CMD`の引数と既定値だけで決まる。
- `Starting gunicorn 27.0.1`を出し、`--bind`のアドレスに待ち受けのソケットを作って、`Listening at`を出す。
- `--preload`がないので、masterはアプリを読み込まない（`fl_demonstro`もimportしない）。
- `--workers`の数だけ、ワーカーをforkする。待ち受けのソケットはforkで子に引き継がれ、2つのワーカーが同じソケットから接続を受け取る。
- その後のmasterは、ワーカーを見張るだけで、リクエストは処理しない。
  - `--timeout`（既定30秒）の間ワーカーから応答がなければ、そのワーカーを止めて作り直す。
  - SIGTERMを受けると、処理中のリクエストを`--graceful-timeout`（既定30秒）まで待ってから止まる。

### 5. ワーカー

- forkした直後に`Booting worker with pid: N`を出す（`gunicorn/arbiter.py:748`）。この時点では、まだアプリを読み込んでいない。
- `init_process()`で、シグナルのハンドラーを設定してから、アプリを読み込む（`gunicorn/workers/base.py:88-146`）。
  - `fl_demonstro:create_app()`を解釈し、`fl_demonstro`をimportして`create_app()`を呼ぶ（`docs/6A.md`の7章の8）。
  - importも`create_app()`もワーカーごとに行うので、`config.py`の評価も`create_app()`も、ワーカーの数だけ起きる。
- 読み込みが終わると`booted = True`にして、接続を待つループ（`run()`）に入る。ここが、そのワーカーの起動完了。
- 読み込みで例外が出たとき：
  - ワーカーは、終了ステータス3（`WORKER_BOOT_ERROR`）で終わる。アプリの指定そのものが見つからない（`AppImportError`）ときは4（`APP_LOAD_ERROR`）。
  - masterは、ワーカーが3か4で終わると、ワーカーを作り直さずにgunicorn全体を止める（`gunicorn/arbiter.py:681-686`）。
  - PID 1が終わるのでコンテナが終わり、`restart: unless-stopped`でDockerが起動し直す。
  - `create_app()`の失敗は、先に`flask db upgrade`（3）で起きて止まるので、ふつうはワーカーまで来ない。

### 起動完了の目安

- gunicornは、ワーカーがアプリを読み込み終えたときにログを出さない。`Booting worker`は読み込みの前に出るので、起動完了の印にはならない。
- エラーが出ずにワーカーのログが止まり、リクエストにアクセスログが出れば、起動は完了している。
- この時点では、Redisにまだつないでいない。つなぐのは、最初にセッションか回数制限を使うリクエストのとき（`docs/06.md`の96）。
- 機械的に確かめるなら、`compose.yaml`に`healthcheck:`を書いて、定期的にリクエストを送る方法がある（今は書いていない）。
