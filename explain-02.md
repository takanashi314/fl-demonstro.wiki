# test_config.pyの解説（02）

対象は`tests/test_config.py`（9関数・17ケース）。行番号は`docs/add-code-comments`ブランチの作業ツリーの時点のもの。

## 前提

### テストできるのは呼び出し時に環境変数を読む関数だけ

設定クラスの属性は`class`文の実行時、つまり`config.py`のimport時に評価される。pytestはcollectの段階で全テストファイルをimportするので、テスト関数が動く時点では値が確定している。`monkeypatch.setenv("TRUSTED_PROXY_COUNT", "1")`をしても`Config.TRUSTED_PROXY_COUNT`は変わらない。

そのため、このファイルは呼び出し時に`os.environ`を読む関数だけを対象にしている。

- `get_config()`：`APP_ENV`
- `_env_int()`：引数で渡した名前の環境変数
- `_instance_path()`（`create_app()`の中）：`INSTANCE_PATH`

属性（`ProductionConfig.SESSION_COOKIE_SECURE`など）を環境変数ごとに確かめるには、`importlib.reload()`でモジュールを読み直す必要がある。このファイルはそれをしていない。

### `create_app()`を直接呼ぶ

DBに接続しないので`make_app`フィクスチャを使わない。Flask-SQLAlchemyは`init_app()`でエンジンを作るが、接続は最初のクエリまで作られない。そのため`dispose()`しなくても`ResourceWarning`は出ない（`docs/04.md`）。

### pytestの挙動で効いているところ

- `monkeypatch`
  - 変更はテストのteardownで元に戻る。
  - `delenv(..., raising=False)`は、もともと未設定でも`KeyError`にしない。
  - `setenv()`に文字列以外を渡すと、`PytestWarning`を出して`str()`で変換する。`None`を渡すと`"None"`が入るので、「未設定」の状態は`delenv()`でしか作れない。
- `pytest.raises(E, match=...)`
  - `match`は`str(例外)`に対する`re.search()`。
  - 例外が起きなければ`Failed: DID NOT RAISE E`。
  - `E`以外の例外は捕まえずにそのまま失敗する。
- `parametrize`のID
  - 値を`-`でつなぐ。
  - 空文字は何も出ないので、`("", 0)`は`-0`になる。
  - `None`は`None`、クラスは`__name__`になる。
  - 非ASCIIはエスケープされ、`"２"`は`２`と表示される。

## 対象のコード

### `get_config()`（`config.py:186-197`）

```python
def get_config(name: str | None = None) -> type[Config]:
    name = name or os.environ.get("APP_ENV", "production")
    try:
        return CONFIGS[name]
    except KeyError:
        choices = ", ".join(CONFIGS)
        raise ValueError(
            f"APP_ENV の値 '{name}' は使えません（{choices} のどれか）。"
        ) from None
```

- `or`なので、`name=""`も未指定として扱われ、`APP_ENV`を見る。`name`が真なら右辺は評価されない。
- `choices`は`CONFIGS`のキーから作るので、キーを増やせばメッセージも追従する。
- `from None`は`__suppress_context__`を立て、`KeyError`との連鎖を表示しない。付けないと次のように出る。

```text
KeyError: 'staging'

During handling of the above exception, another exception occurred:

ValueError: APP_ENV の値 'staging' は使えません
```

`KeyError`は辞書の実装の都合なので、`from None`で隠し、`APP_ENV`の値の問題としてだけ見せている。

### `_env_int()`（`config.py:36-49`）

```python
def _env_int(name: str, default: int) -> int:
    value = os.environ.get(name, "").strip()
    if not value:
        return default
    if not (value.isascii() and value.isdigit()):
        raise ValueError(f"{name} は 0 以上の整数にしてください（今の値: {value!r}）。")
    return int(value)
```

- `strip()`はUnicodeの空白を対象にするので、全角スペース（U+3000）も取れる。
- `strip()`がないと、`" 2 ".isdigit()`が`False`になって弾かれる。`int(" 2 ")`自体は通る。
- `isdigit()`だけでは足りない理由：
  - 全角の`"２"`は`isdigit()`が`True`で、`int("２")`も`2`を返す。全角の値が黙って通る。
  - 上付きの`"²"`は`isdigit()`が`True`だが、`int("²")`は`ValueError: invalid literal for int()`になる。`isascii()`で先に弾けば、メッセージが環境変数名入りになる。
- `TRUSTED_PROXY_COUNT = _env_int(...)`はクラス本体にあるので、不正な値はimport時の例外として起動を止める。

```text
$ TRUSTED_PROXY_COUNT=abc python -c 'import fl_demonstro.config'
ValueError: TRUSTED_PROXY_COUNT は 0 以上の整数にしてください（今の値: 'abc'）。
```

### `_instance_path()`と`create_app()`の冒頭（`__init__.py:22-31`・`86-92`）

```python
def _instance_path() -> str:
    if path := os.environ.get("INSTANCE_PATH"):
        return str(Path(path).resolve())
    return str(Path(__file__).resolve().parents[2] / "instance")


def create_app(config_class: type[Config] | None = None) -> Flask:
    app = Flask(__name__, instance_path=_instance_path())
    app.config.from_object(config_class or get_config())

    if not app.config.get("SECRET_KEY"):
        raise RuntimeError(
            "SECRET_KEY が設定されていません。.env に SECRET_KEY=... を書いてください。"
        )
    ...
```

- `instance_path`を渡さない場合、srcレイアウトではFlaskが`src/instance`を選ぶ（`Flask("fl_demonstro").instance_path`で確認した）。READMEの`instance/`はプロジェクト直下なので、明示して揃えている。
- Dockerは`uv sync --no-editable`でパッケージをsite-packagesに入れ、`src/`を実行用イメージにコピーしない。`parents[2]`はプロジェクト直下を指さなくなるので、`Dockerfile`で`INSTANCE_PATH=/app/instance`を設定している。
- `SECRET_KEY`のチェックは`not`なので、空文字（`.env`に`SECRET_KEY=`だけ書いた場合）も止まる。
- チェックは拡張機能の初期化より前にあるので、例外のときはエンジンも作られない。
- このチェックがないと、最初にCSRFトークンを作るリクエストで初めて`RuntimeError: A secret key is required to use CSRF.`になる（Flask-WTF）。

## テスト

各テストについて、何を保証するか、要点、どんな変更で失敗するか（どの回帰を検出するか）を書く。

### 1. `test_get_config_by_name`（31行目）

ケース：`[development-DevelopmentConfig]`・`[production-ProductionConfig]`

- `CONFIGS`の名前とクラスの対応を保証する。
- クラスは同一性で比べる（`is`）。
- `name`を渡しているので、`APP_ENV`は評価されない。シェルの環境に左右されないので、`monkeypatch`は不要。
- 失敗する変更：
  - キーの綴りを変えた：`ValueError`が漏れて失敗する。
  - 対応を取り違えた：`assert`の失敗として、両方のクラスが表示される。

### 2. `test_get_config_defaults_to_production`（36行目）

- `name`も`APP_ENV`もないとき`ProductionConfig`になることを保証する。
- 既定を本番用にしているのは、`APP_ENV`を書き忘れたときに安全側（Secure Cookie有効）に倒すため。既定が開発用だと、書き忘れた本番でSecureが外れる。
- `delenv`は、シェルに`export APP_ENV=development`が残っていても結果を変えないため。pytestは`.env`を読まない（`.env`を読むのは`flask`コマンド）ので、影響するのはシェルの環境変数だけ。
- 失敗する変更：`os.environ.get()`の既定値を変えた。

### 3. `test_get_config_reads_app_env`（44行目）

- 呼び出し時に`APP_ENV`を読むことを保証する。2と合わせて、`os.environ.get()`の両方の分岐を確かめている。
- 値を既定と違う`"development"`にしているので、`APP_ENV`を無視して既定値を返す実装を区別できる。
- 失敗する変更：
  - `APP_ENV`を読まなくなった。
  - モジュールの一番上で、import時に1回だけ読むようにした。`setenv`が間に合わず、`ProductionConfig`が返る。

### 4. `test_get_config_rejects_unknown_name`（58行目）

ケース：`[staging]`・`[testing]`

- `CONFIGS`にない名前は`ValueError`で止まることを保証する。
- `staging`は未知の名前（綴りの間違いなど）の代表。黙って既定の設定で動かない。
- `testing`は、`TestingConfig`を`CONFIGS`に足す変更を検出するための番兵。本番で選ばれると、次のことが起きる。
  - CSRF対策と回数制限が無効になる。
  - DBがin-memoryになり、プロセスごとに別のDBになる。データは再起動で消える。
  - `SECRET_KEY`がプロセスごとの乱数になる。gunicornはワーカーごとにアプリを読み込むので鍵がそろわず、別のワーカーが発行したCSRFトークンを検証できない。
- `match="APP_ENV"`で、メッセージがどの環境変数の問題かを示していることも確かめている。
- 失敗する変更：
  - `CONFIGS`に`testing`を足した：`DID NOT RAISE`になる。
  - `except KeyError`を外した：`KeyError`は`pytest.raises(ValueError)`を素通りする。
  - 未知の名前で既定のクラスを返すようにした。
  - メッセージから`APP_ENV`を消した：`Regex pattern did not match`になる。

### 5. `test_create_app_requires_secret_key`（65行目）

- `SECRET_KEY`がないと`create_app()`が`RuntimeError`で止まることを保証する（fail fast）。
- `NoSecretConfig`は関数の中で`TestingConfig`を継承し、`SECRET_KEY`だけを上書きしている。このテストでしか使わないので、モジュールの一番上に置いていない。
- `# type: ignore[assignment]`が必要なのは、`TestingConfig.SECRET_KEY = secrets.token_hex(32)`からmypyが型を`str`と推論するため。`None`の代入が型の不一致になる。mypyの設定に`warn_unused_ignores = true`があるので、このignoreが不要になればmypyが指摘する。
- 空文字のケースはテストしていない（チェックは`not`なので止まる）。
- 失敗する変更：
  - チェックを削除した：`DID NOT RAISE`になる。
  - 例外の型を変えた。

### 6. `test_instance_path_is_project_root`（76行目）

- `INSTANCE_PATH`がないとき、instanceフォルダがプロジェクト直下の`instance/`になることを保証する。
- 期待値はテストファイルの位置から計算する。アプリ側とテスト側で`parents`の数が違うのは、ファイルの深さが違うため。
  - アプリ側：`src/fl_demonstro/__init__.py`の`parents[2]`
  - テスト側：`tests/test_config.py`の`parents[1]`
- フォルダ名を書いていないので、どこにcloneしても通る。
- `delenv`がないと、`INSTANCE_PATH`が設定されたシェルでは失敗する。
- 失敗する変更：
  - `instance_path`を渡すのをやめた（Flaskの既定の`src/instance`になる）。
  - `parents`の数を変えた。

### 7. `test_env_int`（93行目）

ケース：`[None-0]`・`[-0]`・`[1-1]`・`[ 2 -2]`

- `_env_int()`が受け入れる値を保証する。
- 「未設定」（`None` → `delenv`）と「空文字が設定されている」（`""`）は環境変数として別の状態なので、両方を確かめている。`os.environ.get(name, "")`でどちらも`""`になり、`default`が返る。
- composeや`.env`で`TRUSTED_PROXY_COUNT=`と値を空にしても、既定値で動く。
- 環境変数名は任意だが、実際に使っている`TRUSTED_PROXY_COUNT`にしている。
- 失敗する変更：
  - `strip()`を消した：`[ 2 -2]`が`ValueError`になる。
  - 空文字の早期returnを消した：`[None-0]`・`[-0]`が`ValueError`になる。

### 8. `test_env_int_rejects_invalid_value`（107行目）

ケース：`[-1]`・`[abc]`・`[1.5]`・`[２]`

- 0以上の整数として読めない値で、起動を止めることを保証する。
- ケースごとに、弾くチェックが違う。
  - `-1`・`abc`・`1.5`：`isdigit()`が弾く。
  - `２`：`isdigit()`は通り、`isascii()`だけが弾く。`isascii()`が要る理由を示す唯一のケース。
- 既定値（0）に黙ってフォールバックしない理由：プロキシの後ろで0のまま動くと、全員がプロキシのIPに見え、IPごとの回数制限が全員で1つになる。
- `match="TRUSTED_PROXY_COUNT"`で、メッセージに原因の環境変数名が入っていることを確かめている。
- 失敗する変更：
  - `isascii()`を消した：`[２]`で`int("２") == 2`になり、`DID NOT RAISE`になる。
  - 不正な値で`default`を返すようにした。
  - メッセージから`{name}`を消した。

### 9. `test_instance_path_from_env`（117行目）

- `INSTANCE_PATH`があれば、それがinstanceフォルダになることを保証する（Dockerの経路）。6と対になるテスト。
- `tmp_path`はテストごとに一意な絶対パスなので、`resolve()`しても同じ文字列のまま比べられる。実在のパスを使わないので、実行する環境に依存しない。
- `TestingConfig`の`create_app()`はinstanceフォルダを作らない。DBはin-memory、セッションは`SimpleCache`だから。
- 失敗する変更：`INSTANCE_PATH`を読まなくなった。

## テストしていないこと

- `_env_bool()`。どのテストからも直接呼ばれていない。
- 環境変数で決まるクラス属性（`ProductionConfig.SESSION_COOKIE_SECURE`など）。前提の節のとおり、import時に評価されるため。
- `SECRET_KEY`が空文字の場合。
- 各設定値そのもの。効果は`test_security.py`・`test_passwords.py`などで、振る舞いとして確かめている。
