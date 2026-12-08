# Dockerfileについての疑問と答え（05）

`04.md`（Dockerfileの命令と、起動から起動完了まで）を読んで出た疑問と、その答え。各節の引用が疑問。

手元で確かめた環境は、Docker Engine 29.7.2、buildx v0.36.1、BuildKit v0.32.2。イメージは`python:3.15-slim`と、このプロジェクトの`fl-demonstro-web:latest`。

## ホストとは何か

> 以下のホストというのはなにか？また、何をもっているか、どうやって見るのか？
>
> ```
> python:3.15-slim：ホストがないのでdocker.io/library/python:3.15-slimのこと（library/はDocker Hubの公式イメージの置き場所）。手元に見ると、PATH・LANG=C.UTF-8・PYTHON_VERSIONの環境変数と、CMD ["python3"]を持っている。USERとWORKDIRはないので、rootで/から始まる。
> ```

### イメージ名の中のホスト

イメージ名の形は`[<ホスト>[:<ポート>]/]<パス>[:<タグ>|@<ダイジェスト>]`。ホストは、イメージを置いているレジストリのサーバー名。

- 最初の`/`の前が、`.`か`:`を含むか`localhost`なら、ホストとみなす。`ghcr.io/astral-sh/uv`のホストは`ghcr.io`。
- そうでなければホストは省略されたとみなし、`docker.io`（Docker Hub）を補う。さらに`/`が1つもなければ`library/`も補う。`python:3.15-slim`は`docker.io/library/python:3.15-slim`になる。
- タグも省略すると`latest`になる。

### レジストリが持っているもの

レジストリは、リポジトリ（`library/python`など）ごとに、次のものを持つ。

- **タグ**：名前から、マニフェストのダイジェストへの対応。push し直すと付け替わる。
- **イメージインデックス**：プラットフォーム（`linux/amd64`・`linux/arm64`など）ごとのマニフェストの一覧。`docker pull`は、手元のプラットフォームに合うものを選ぶ。
- **マニフェスト**：1つのプラットフォームのイメージの中身の一覧。設定（config）とレイヤーのダイジェストを並べたもの。
- **config**：環境変数（`Env`）・`Cmd`・`Entrypoint`・`User`・`WorkingDir`などの、イメージの設定のJSON。「`PATH`・`LANG`…を持っている」は、このconfigの中身のこと。
- **レイヤー**：ファイルシステムの差分のtar（圧縮済み）。

### 見る方法

レジストリにあるインデックスとマニフェストは、`docker buildx imagetools inspect`で見る（pullしない）。

```
$ docker buildx imagetools inspect python:3.15-slim
Name:      docker.io/library/python:3.15-slim
MediaType: application/vnd.oci.image.index.v1+json
Manifests:
  Platform:    linux/amd64
    org.opencontainers.image.version: 3.15.3-slim-trixie
    org.opencontainers.image.base.name: debian:trixie-slim
  Platform:    unknown/unknown
    vnd.docker.reference.type: attestation-manifest
  Platform:    linux/arm/v5
  ...
```

（抜粋）`unknown/unknown`はイメージではなく、ビルドの来歴（provenance）などを入れたアテステーション。

手元にpullしたイメージのconfigは、`docker image inspect`で見る。

```
$ docker image inspect \
    --format '{{json .Config}}' python:3.15-slim
{"Env":["PATH=/usr/local/bin:...","LANG=C.UTF-8",
"PYTHON_VERSION=3.15.2","PYTHON_SHA256=..."],
"Cmd":["python3"]}
```

- `User`・`WorkingDir`のキーがない（空）ので、rootで`/`から始まる。
- 手元は3.15.2、レジストリは3.15.3で、タグ`3.15-slim`が付け替わっている。ビルドは手元のイメージを使い続ける（`docs/6B.md`）。
- レイヤーごとに、どの命令で作られたかは`docker history`で見る。

## BuildKitは何をするか、何をビルドできるか

> BuildKitは何をするか？何ならビルドできるのか？

BuildKitは、ビルドの手順をグラフにして実行するエンジン。Docker Engine 23.0からは`docker build`の既定で、`docker compose build`もBuildKitを使う。手元では、Docker Engineの中にBuildKitが入っている（`docker`ドライバの`default`ビルダー）。

```
$ docker buildx ls
NAME/NODE     DRIVER/ENDPOINT   STATUS    BUILDKIT
default*      docker
 \_ default    \_ default       running   v0.32.2
```

### ビルドの流れ

1. **フロントエンド**が、Dockerfileを**LLB**（Low-Level Build definition）に変える。LLBは、命令をノードにした有向非巡回グラフ。ノードの種類は、source（イメージ・ビルドコンテキスト・Gitリポジトリ・URLを取ってくる）、exec（ファイルシステムの上でコマンドを実行する。`RUN`）、file（コピー・フォルダの作成など。`COPY`・`WORKDIR`）など。
2. **ソルバー**が、グラフを実行する。
   - 最終的な結果に必要なノードだけを実行する。どこからも参照されないステージは、ビルドされない。
   - 互いに依存しないノードは、並列に実行する。2段目の`FROM python:3.15-slim`の取得や`useradd`は、1段目の`uv sync`を待たずに進められる。
   - ノードごとに、命令の内容と入力（前のノードの結果、コピー元のファイルのチェックサム）からキャッシュキーを作る。キーが前回と同じなら、実行せずに前回の結果を使う。
3. **エクスポーター**が、結果を出力する。出力先は、Dockerのイメージ（`docker`ドライバの既定）、レジストリへのpush、手元のフォルダ（`--output type=local,dest=<フォルダ>`）、tarファイル、OCIイメージのtarなど。

### 何をビルドできるか

- 入力の形式は、フロントエンドが決める。`# syntax=`には任意のイメージを書けるので、LLBを作れるフロントエンドがあれば、Dockerfile以外の形式もビルドできる。
- 出力はイメージに限らない。`--output type=local`なら、最後のステージのファイルシステムをそのまま手元に書き出す（ビルドした実行ファイルだけを取り出す、など）。
- CPUアーキテクチャは、ビルダーが持つプラットフォームの分だけ。手元は`linux/amd64`（v2〜v4を含む）と`linux/386`だけで、`linux/arm64`をビルドするにはQEMU（binfmt）を入れる必要がある。

### キャッシュの掃除

BuildKitは、キャッシュをGC（ガベージコレクション）で消す。手元のビルダーの1つ目のルールは、ビルドコンテキスト・`--mount=type=cache`のフォルダ・Gitの取得結果を対象に、使われないまま48時間が過ぎたもの、または合計が13GiBを超えた分を消す。そのため、uvのキャッシュ（`/root/.cache/uv`）は、しばらくビルドしないと空になり、次のビルドでは全部ダウンロードし直す。

```
$ docker buildx inspect
GC Policy rule#0:
 All:            false
 Filters:        type==source.local type==exec.cachemount
                 type==source.git.checkout
 Keep Duration:  48h0m0s
 Max Used Space: 13GiB
```

## PATHに入っている場所とは

> pathに入っている場所とは？
>
> ```
> # /usr/local/bin/uv：
> # コピー先。PATH に入っている場所なので、uv とだけ書けば実行できる。
> COPY --from=ghcr.io/astral-sh/uv:0.13.5 /uv /usr/local/bin/uv
> ```

`PATH`は、コマンドを探すフォルダを`:`で区切って並べた環境変数。コマンドの名前に`/`が入っていなければ、前のフォルダから順に探し、最初に見つかった実行ファイルを使う。`/`が入っていれば（`./x`・`/usr/bin/x`）、`PATH`は使わない。

`python:3.15-slim`の`PATH`：

```
/usr/local/bin:/usr/local/sbin:/usr/local/bin:
/usr/sbin:/usr/bin:/sbin:/bin
```

- 「`PATH`に入っている場所」は、このどれか。
- `/usr/local/bin`が2回あるのは、公式イメージが`ENV PATH=/usr/local/bin:$PATH`で、Debianの既定の`PATH`（すでに`/usr/local/bin`を含む）の前に足しているため。2回目は探す意味がないが、害もない。
- 公式イメージはPythonをソースからビルドして`/usr/local`に入れているので、`/usr/local/bin`には`python3`・`pip`などがある。`uv`もここに置いたので、`uv`とだけ書けば見つかる。

### 誰が探すか

- シェル（`/bin/sh`はdash）：シェル形式の`RUN`や、`entrypoint.sh`の中の`flask`・`exec "$@"`の`gunicorn`。
- コンテナランタイム（runc）：exec形式の`ENTRYPOINT ["entrypoint.sh"]`。シェルを通さないので、イメージの設定の`PATH`を使ってランタイムが探す。

### 2段目の`PATH`

2段目では`ENV PATH="/app/.venv/bin:$PATH"`で、仮想環境の`bin`を先頭に足している。

- `python`・`flask`・`gunicorn`は、`/usr/local/bin`より先に`/app/.venv/bin`で見つかる。
- `/app/.venv/bin/python`は、同じ仮想環境の`pyvenv.cfg`を見つけて、仮想環境の`site-packages`を`sys.path`に入れる。`flask`・`gunicorn`は、1行目（シバン）がこの`python`を指すスクリプト。
- そのため、`source .venv/bin/activate`をしなくても、仮想環境を使える。`activate`がしていることも、主に`PATH`の先頭に`bin`を足すこと。

## .pycとは、なぜインストールのときに作るか

> `インストールのときに .py を .pyc にしておく`とあるがなにか？なぜか？

### .pyc

CPythonは、`.py`をバイトコードにコンパイルしてから実行する。`.pyc`は、そのバイトコードをファイルに保存したもの。

- 置き場所は、`.py`と同じフォルダの`__pycache__/<名前>.cpython-315.pyc`。`cpython-315`は`sys.implementation.cache_tag`で、Pythonのバージョンごとに別のファイルになる。
- `import`のとき、`.pyc`があり、ヘッダーに記録された`.py`の更新日時とサイズが今の`.py`と一致すれば、コンパイルを飛ばして`.pyc`を読む。一致しなければコンパイルし直し、`.pyc`を書く。書けなければ（権限がない、`-B`・`PYTHONDONTWRITEBYTECODE`）、エラーにせず書かないだけ。
- キャッシュされるのは`import`したモジュールだけ。`python foo.py`の`foo.py`自体は、毎回コンパイルされる。

### uvの既定と`UV_COMPILE_BYTECODE`

- pipはインストールのときに`.pyc`を作るが、uvの既定は作らない。インストールを速くするためで、`.pyc`は最初に`import`したときに作られる。
- `UV_COMPILE_BYTECODE=1`（`--compile-bytecode`）で、インストールの最後に`site-packages`の`.py`をまとめてコンパイルする（`docs/6B.md`の32）。

### このDockerfileで作る理由

2段目では、最初の`import`で`.pyc`を作ることができない。

- `/app/.venv`の所有者はroot（`COPY --from=builder`に`--chown`がないので）で、プロセスは`app`ユーザーで動く。`__pycache__`に書けない。
- `PYTHONDONTWRITEBYTECODE=1`で、書こうともしない。

```
$ docker run --rm --entrypoint sh fl-demonstro-web \
    -c 'id; ls -ld /app/.venv'
uid=999(app) gid=999(app) groups=999(app)
drwxr-xr-x 4 root root 4096 Nov 26 21:29 /app/.venv
```

そのため、1段目で作っておかないと、プロセスが起動するたびにすべてをコンパイルし直す。`entrypoint.sh`の`flask db upgrade`、gunicornのmaster、ワーカー（`--preload`なしなので、ワーカーごとにアプリを`import`する）のどれもが毎回コンパイルする。

イメージの中で、`import flask, sqlalchemy, flask_sqlalchemy`にかかる時間を測った（各3回）。`.pyc`なしは、`site-packages`を`/tmp`にコピーして`__pycache__`を消し、`PYTHONPATH`で先に読ませた。

| `.pyc` | 時間（ミリ秒） |
|---|---|
| あり（イメージのまま） | 707・741・704 |
| なし | 1526・1506・1493 |

- イメージには924個の`.pyc`がある（`docs/6B.md`の`Bytecode compiled 911 files`は1回目の`uv sync`の分）。
- `COPY --from`はファイルの更新日時を保つので、2段目でも`.py`と`.pyc`のヘッダーが一致し、`.pyc`がそのまま使われる（上の「あり」が速いことからも分かる）。

## なぜ2つの書き方があるか、なぜexec形式でPID 1にするか、なぜJSONか

> 何故2つの書き方が有るか？PID 1はexecなのは何故か？ なぜJSONとして読むのか？
>
> ```
> このDockerfileでは、RUNはシェル形式（&&を使うため）、ENTRYPOINT・CMDはexec形式（PID 1にするため）。
> ```

### 2つの書き方がある理由

- シェル形式は、シェルの機能（`&&`・パイプ・リダイレクト・`$`の置き換え）を使うための書き方。ただし、シェル（`/bin/sh`）がないイメージ（`scratch`・distrolessなど）では使えない。
- exec形式は、シェルを通さずに、引数の区切りをそのまま決めて実行するための書き方。シェルがないイメージでも使え、シェルの解釈（空白での分割・`*`の展開・引用符）が入らない。

### JSONとして読む理由

exec形式では、引数の区切りを、シェルの規則を使わずに書き表す必要がある。そのために、既にある単純な形式として、文字列の配列（JSON）を使っている。

- `["--bind", "0.0.0.0:8000"]`は2つの引数、`["--bind 0.0.0.0:8000"]`は空白を含む1つの引数、と曖昧さなく決まる。
- パーサーは、引数をまずJSONの配列として読み、読めなければシェル形式として扱う（`04.md`）。シングルクォートや末尾のカンマで、黙ってシェル形式になるのはこのため。

### exec形式でPID 1にする理由

`docker stop`は、PID 1にSIGTERMを送り、10秒（`stop_grace_period`）待っても終わらなければSIGKILLを送る。SIGTERMを受け取ったプロセスが終わり方を決められるのは、PID 1だけ。

シェル形式の`CMD gunicorn ...`は`/bin/sh -c "gunicorn ..."`になり、PID 1はdashになる。手元の`python:3.15-slim`で確かめると、dashは最後のコマンドを`exec`せず、自分がPID 1のまま子プロセスを待つ。

```
$ docker run -d --name t python:3.15-slim \
    sh -c 'sleep 30'
$ docker exec t cat /proc/1/cmdline
sh -c sleep 30
$ docker stop t   # 終わるまで10秒かかった
```

- Linuxでは、PID名前空間のPID 1に届いたシグナルは、そのプロセスがハンドラを設定していなければ無視される（既定の動作の「終了」が適用されない）。dashはSIGTERMのハンドラを持たないので、SIGTERMは無視される。
- dashは、受け取ったシグナルを子プロセスに転送しない。
- そのため、子プロセス（gunicorn）にはSIGTERMが届かず、10秒後にSIGKILLで、コンテナの中のすべてのプロセスが強制終了する。処理中のリクエストは途中で切れる。

exec形式の`ENTRYPOINT ["entrypoint.sh"]`では、シバンの`/bin/sh`がPID 1になる。`entrypoint.sh`の最後の`exec "$@"`で、そのshがgunicornに置き換わり、gunicornのmasterがPID 1になる（`04.md`の後半）。

- gunicornのmasterはSIGTERMのハンドラを持つ。SIGTERMを受けると新しい接続を受け付けるのをやめ、ワーカーに処理中のリクエストを終えさせてから終わる。
- gunicornがワーカーを待つ時間（`--graceful-timeout`）の既定は30秒で、Dockerの10秒より長い。10秒以内に終わらないリクエストは、SIGKILLで切れる。
- `entrypoint.sh`で`exec`を付けずに`"$@"`と書くと、shがPID 1のまま残り、シェル形式と同じことになる。
- `RUN`はビルドのときに終わるまで実行するだけで、シグナルを受け取ることがないので、シェル形式でよい。

## 「BuildKitに組み込まれたフロントエンドが使われる」とは

> `BuildKitに組み込まれたフロントエンドが使われる。`とは？

BuildKit（buildkitd）の実行ファイルには、Dockerfileのフロントエンド（`dockerfile.v0`）が組み込まれている。`# syntax=`を書かなければ、これがDockerfileを読む。

- 組み込みのフロントエンドの版は、BuildKitの版で決まり、BuildKitの版はDocker Engine（手元では29.7.2の中のBuildKit v0.32.2）で決まる。使えるDockerfileの書き方は、入っているDockerの版次第になる。
- `# syntax=docker/dockerfile:1`を書くと、BuildKitは`docker/dockerfile:1`のイメージを取ってきて、コンテナとして動かす（ゲートウェイフロントエンド）。このコンテナが、Dockerfileを受け取ってLLBを返す。フロントエンドの版がDockerの版から切り離されるので、Dockerを更新しなくても新しい書き方が使える。
- 代わりに、ビルドのたびにレジストリでイメージを確かめるので、レジストリに届かないとビルドできないことがある。
