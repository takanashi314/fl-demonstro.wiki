# conftest.pyの解説（03）

対象は`tests/conftest.py`（144行）。行番号は`docs/add-code-comments`ブランチの作業ツリーの時点のもの。

## 前提

### conftest.pyの読み込まれ方

- `tests/conftest.py`は、`tests/`以下のテストに対して、テストモジュールより先に読み込まれる。
- フィクスチャ（`make_app`・`app`・`app_ctx`・`client`）は、引数名で解決されるのでimportしない。
- 補助関数・定数・型（`get_csrf_token`・`create_user`・`login`・`VALID_SIGNUP`・`PASSWORD`・`MakeApp`）は、普通のモジュールとしてimportする。
- `from tests.conftest import ...`が通るのは、`tests/__init__.py`があり、pytestの既定のimportモード（prepend）が「上にたどって`__init__.py`のない最初のディレクトリ」（プロジェクト直下）を`sys.path`の先頭に入れるため。

### フィクスチャの解決・キャッシュ・後片付け

- スコープはすべて`function`。テストごとに作り直されるので、DB・Cookie・`apps`リストはテスト間で共有されない。
- 1つのテストの中では、各フィクスチャは1回だけ作られてキャッシュされる。テストが`app`と`client`の両方を要求しても、`client`が包んでいるアプリとテストに渡されるアプリは同じオブジェクト。
- `yield`フィクスチャの後片付けは、テストが失敗しても実行される（準備が最後まで終わった場合）。
- 後片付けは、準備と逆の順に実行される。

```text
$ uv run pytest "tests/test_main.py::test_footer_is_shown" --setup-show
        SETUP    F make_app
        SETUP    F app (fixtures used: make_app)
        SETUP    F client (fixtures used: app)
        tests/test_main.py::test_footer_is_shown (fixtures used: app, client, make_app) .
        TEARDOWN F client
        TEARDOWN F app
        TEARDOWN F make_app
```

テストが要求したのは`client`だけだが、依存をたどって`make_app`まで準備される。`make_app`の後片付け（接続を閉じる）は最後に動くので、`app`・`client`がもう使われない時点で行われる。`app_ctx`を使うテストも同じ形で、`client`の位置に`app_ctx`が入る。

### アプリコンテキストを開いたままにしない理由

`db`・`current_app`・`g`は、アプリコンテキストから現在のアプリを引く。コンテキストの外で使うと`RuntimeError: Working outside of application context.`になる。

Flask 3.1の`RequestContext.push()`は、同じアプリのアプリコンテキストがすでにpushされていれば、新しく作らずにそれを使う。そのため、外側でコンテキストを開いたままリクエストを送ると、リクエスト間で`g`が共有される。

実験（`/set`で`g.value`を設定し、`/get`で読む）：

```python
client.get("/set")
client.get("/get")              # → "none"

with app.app_context():
    client.get("/set")
    client.get("/get")          # → "set"（前のリクエストの g が残る）
```

影響が大きいのは次の2つ。

- Flask-Loginの`current_user`は`g._login_user`をキャッシュとして使う（`flask_login/utils.py`の`_get_user()`）。`g`が共有されると、あるリクエストでログインしたユーザーが、別のクライアントのリクエストでも`current_user`になる。
- Flask-WTFのCSRFトークンも`g`に置かれる。

このため、`app`はコンテキストを開かずに返し、DBを触るときだけ`with app.app_context():`で短く開く。開いたままにする`app_ctx`は、リクエストを送らないテスト専用。

## `MakeApp`（27行目）

```python
MakeApp = Callable[[type[Config]], Flask]
```

- `make_app`が返す関数の型エイリアス。フィクスチャの戻り値（`Iterator[MakeApp]`）と、テスト側の引数の注釈（`make_app: MakeApp`）に使う。
- 4つのテストファイルがimportしている。テスト側は、フィクスチャ本体ではなく、この型だけをimportする。

## `make_app`（30〜57行目）

```python
@pytest.fixture
def make_app() -> Iterator[MakeApp]:
    apps: list[Flask] = []

    def _make_app(config_class: type[Config]) -> Flask:
        app = create_app(config_class)
        with app.app_context():
            db.create_all()
        apps.append(app)
        return app

    yield _make_app

    for app in apps:
        with app.app_context():
            db.session.remove()
            db.drop_all()
            db.engine.dispose()
```

（コメント・docstringは省略）

### 書き方：factoryをフィクスチャにする

- テストに渡すのはアプリではなく、アプリを作る関数（`_make_app`）。テストは設定クラスを選べて、1つのテストで何個でも作れる。
- `_make_app`は外側の`apps`を閉包として持つ。作るたびに記録されるので、`yield`の後でもれなく片付けられる。
- `apps`はフィクスチャの呼び出しごとに作られるので、テストをまたいで混ざらない。

### 準備

- `db.create_all()`は、モデルからテーブルを直接作る。
  - 本番の`flask db upgrade`（マイグレーション）とは経路が違う。マイグレーションとモデルが一致することは、`test_migrations.py`が別に確かめている。
  - このとき初めてDBに接続し、`StaticPool`が接続を持つ（`docs/04.md`）。

### 後片付け

- `db.session.remove()`：scoped sessionを閉じる。使っていた接続はプールに返るだけで、閉じない。
- `db.drop_all()`：テーブルを消す。in-memoryのDBは次の`dispose()`で消えるので、実質は不要。修正前の`app`フィクスチャの後片付けを引き継いでいる。
- `db.engine.dispose()`：`StaticPool`が持っている接続を`close()`する。in-memoryのDBもここで消える。

### 経緯

#5より前は、`make_app`は普通の関数で、テストがimportして呼んでいた。普通の関数にはテストの終了を知る手段がないので、エンジンを`dispose()`できず、接続はGCに任されて`ResourceWarning`が出ていた（`docs/04.md`）。

### 境界

- `make_app`を要求しても一度も呼ばなければ、`apps`は空で、後片付けは何もしない。
- `create_app()`が例外を投げた場合（`SECRET_KEY`がないなど）は`append`に届かない。例外はエンジンを作る前に起きているので、片付けるものもない。

## `app`（60〜70行目）

```python
@pytest.fixture
def app(make_app: MakeApp) -> Flask:
    return make_app(TestingConfig)
```

- 後片付けは`make_app`が持つので、`yield`ではなく`return`にしている。
- `TestingConfig`はCSRFと回数制限を切っている。ほとんどのテストはトークンなしでフォームを送れる。CSRFや回数制限そのものを確かめるテストだけが、`make_app`で有効にした設定を選ぶ。
- 前提の節のとおり、コンテキストは開かずに返す。

## `app_ctx`（73〜81行目）

```python
@pytest.fixture
def app_ctx(app: Flask) -> Iterator[Flask]:
    with app.app_context():
        yield app
```

- `with`の中で`yield`することで、テストの間だけコンテキストを開いておく。
- `db.session`や、`current_app.config`を読むモデルのメソッド（`set_password()`など）を、`with`を書かずに使える。
- 使っているのは`test_models.py`・`test_passwords.py`で、どちらもリクエストを送らない。
- `client`との併用は、`g`が共有されるので避けている。今のテストに併用している箇所はない。`test_passwords.py`でもリクエストを送るテストは`app`と`client`を使っている。

## `client`（84〜90行目）

```python
@pytest.fixture
def client(app: Flask) -> FlaskClient:
    return app.test_client()
```

- サーバーを起動せず、WSGIアプリを直接呼ぶ。
- クライアントごとにCookie jarを持つので、1クライアントが1ブラウザ（1利用者）にあたる。
- 複数の利用者が要るテストは、`app.test_client()`を自分で複数回呼ぶ（`test_session.py`の`_plant_attacker_session()`は、攻撃者と被害者を別のクライアントで表している）。

## `get_csrf_token`（93〜101行目）

```python
def get_csrf_token(html: str) -> str:
    match = re.search(r'name="csrf_token"[^>]*value="([^"]+)"', html)
    assert match, "CSRF トークンが見つかりません"
    return match.group(1)
```

対象のHTML（CSRFを有効にした設定のサインアップ画面。トークンは途中で切っている）：

```html
<input id="csrf_token" name="csrf_token" type="hidden" value="ImI5ZTQz...">
```

- `[^>]*`はタグの終わりの`>`を越えないので、同じタグの中の属性だけを読み飛ばす。
- `name`が`value`より前にあることを前提にしている。Flask-WTFの出力はこの順。
- `assert match`には2つの役割がある。
  - 見つからないときに、`AttributeError: 'NoneType' object has no attribute 'group'`ではなく、意味のあるメッセージで失敗させる。
  - mypyに`match`が`None`でないことを伝える（型の絞り込み）。
- 使い方は、同じクライアントでGET → トークンを取り出す → トークン付きでPOST、の順。GETでトークンがセッションに入り、同じCookieでPOSTするので照合が通る。

## `VALID_SIGNUP`・`PASSWORD`（103〜111行目）

```python
VALID_SIGNUP = {
    "username": "taro",
    "password": "correct-horse",
    "password_confirm": "correct-horse",
}

PASSWORD = VALID_SIGNUP["password"]
```

- キーは`SignupForm`のフィールド名と同じで、各バリデーターをすべて通る。
  - ユーザー名：半角英小文字と数字で3〜32文字
  - パスワード：8〜128文字
  - `EqualTo("password")`
  - パスワードポリシー：`password_policy_error("correct-horse", "taro")`は`None`
- テストは`{**VALID_SIGNUP, **overrides}`で1項目だけ変えた入力を作る（`test_accounts.py`の`signup()`）。成功する入力を基準にすると、失敗の原因をその1項目に絞れる。
- モジュールの変数はテストをまたいで残るので、`VALID_SIGNUP`そのものは書き換えない。
- `PASSWORD`は`create_user()`と`login()`の既定値。`create_user(app)`で作ったユーザーに、`login(client)`でそのままログインできる。

## `create_user`（114〜125行目）

```python
def create_user(app: Flask, username: str = "taro", password: str = PASSWORD) -> int:
    with app.app_context():
        user = User(username=username)
        user.set_password(password)
        db.session.add(user)
        db.session.commit()
        return user.id
```

- コンテキストが要る理由は2つ。`db.session`を使うことと、`set_password()`が`current_app.config`の`ARGON2_*`を読むこと。
- サインアップの画面を通さずDBに直接作るので、ログインやセッションのテストがサインアップの不具合の影響を受けない。
- `User`ではなくIDを返す理由：
  - `commit()`で属性がexpireされる（`expire_on_commit=True`）。
  - `with`を抜けるとFlask-SQLAlchemyがセッションを閉じ、オブジェクトはdetachedになる。
  - expireされた属性をdetachedのオブジェクトから読むと、再読み込みできずに例外になる（実験）。

```text
DetachedInstanceError: Instance <User at 0x...> is not bound to a Session; attribute refresh operation cannot proceed
```

`user.id`は`with`の中で読んでいる（この時点で再読み込みされる）。オブジェクトが要るテストは、IDを使ってコンテキストの中で取り直す。

## `login`（128〜144行目）

```python
def login(
    client: FlaskClient,
    username: str = "taro",
    password: str = PASSWORD,
    **extra: Any,
) -> TestResponse:
    query = extra.pop("query", "")
    return client.post(
        f"/accounts/login{query}",
        data={"username": username, "password": password, **extra},
    )
```

- `**extra`はフォームの追加項目（`remember="y"`など）。
- `query`だけはURLに付ける文字なので、`pop()`でフォームの項目から外している。
- 実際の応答（実験）：
  - `login(client)`は`302`、`Location: /`。
  - `password="wrong-password"`は`400`（フォームをエラー付きで表示し直す）。
  - `query="?next=/accounts/signup/done"`は`302`で、そのパスに飛ぶ（`is_safe_redirect_url()`を通る場合）。
- CSRFを切った`TestingConfig`が前提。CSRFを有効にしたアプリでログインするテスト（`test_session.py`の`_login_with_csrf()`）は、トークンを取ってから`client.post()`を直接書いている。

## 使われ方

- `make_app`（フィクスチャ）：`test_errors.py`・`test_security.py`・`test_debug_toolbar.py`・`test_session.py`。`app`フィクスチャも使う。
- `app`（フィクスチャ）：DBを使うテストの多く。`client`・`app_ctx`も依存している。
- `app_ctx`（フィクスチャ）：`test_models.py`・`test_passwords.py`
- `client`（フィクスチャ）：`test_accounts.py`・`test_auth.py`・`test_security.py`・`test_errors.py`・`test_debug_toolbar.py`・`test_session.py`・`test_passwords.py`・`test_main.py`
- `MakeApp`（型）：`make_app`を使う4ファイル
- `get_csrf_token`：`test_security.py`・`test_session.py`
- `VALID_SIGNUP`：`test_accounts.py`・`test_security.py`
- `PASSWORD`：`test_auth.py`・`test_passwords.py`・`test_session.py`
- `create_user`・`login`：`test_auth.py`・`test_passwords.py`・`test_session.py`・`test_security.py`

`conftest.py`を使わないのは次の3ファイル。

- `test_config.py`：DBに接続しない。
- `test_migrations.py`：自前の`migration_app`フィクスチャを持つ。
- `test_utils.py`：関数を直接呼ぶだけ。
