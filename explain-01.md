# ruffの結果と解説（01）

## 実行結果

```text
 % uv run ruff check
src/fl_demonstro/__init__.py:
  22:16 PTH100 `os.path.abspath()` should be replaced by `Path.resolve()`
  37:13 PTH118 `os.path.join()` should be replaced by `Path` with `/` operator

src/fl_demonstro/accounts/passwords.py:
  108:42 RUF007 Prefer `itertools.pairwise()` over `zip()` when iterating over successive pairs

src/fl_demonstro/config.py:
  109:18 S105 Possible hardcoded password assigned to: "SECRET_KEY"

src/fl_demonstro/errors.py:
  40:5 ISC004 Unparenthesized implicit string concatenation in collection

tests/test_accounts.py:
  137:31 S106 Possible hardcoded password assigned to argument: "password_confirm"

tests/test_auth.py:
  115:30 S106 Possible hardcoded password assigned to argument: "password"

tests/test_debug_toolbar.py:
  10:18 S105 Possible hardcoded password assigned to: "SECRET_KEY"
  17:18 S105 Possible hardcoded password assigned to: "SECRET_KEY"

tests/test_migrations.py:
  64:5 PT012 `pytest.raises()` block should contain a single simple statement

tests/test_models.py:
  8:45 S107 Possible hardcoded password assigned to function default: "password"

tests/test_passwords.py:
  108:26 S106 Possible hardcoded password assigned to argument: "password"

tests/test_security.py:
  24:18 S105 Possible hardcoded password assigned to: "SECRET_KEY"

Found 13 errors.
2 unsafe fixes available with `--fix --unsafe-fixes`.
```

> メモ：`src/fl_demonstro/__init__.py`は、このログを取ったあとでimportの書き方が変わった。そのため、今の行番号は7行ずれて**29行目・44行目**になっている。ほかのファイルの行番号は、このログのとおり。

## 解説

### 全体のまとめ

- 指摘は**13件・8種類**。**動作に困るバグは0件**。どれも「もっと良い書き方がある」「念のため確認して」という指摘。
- 新しく足したルールのうち、N（名前の付け方）・T20（`print`の消し忘れ）・E/W（書き方の基本）は0件だった。

| ルール | 件数 | ひとことで言うと | おすすめの対応 |
|---|---|---|---|
| PTH100 / PTH118 | 2 | `os.path`より`pathlib`を使う | 直す |
| RUF007 | 1 | 隣どうしのペアは`pairwise()`で書く | 直す（自動修正できる） |
| ISC004 | 1 | タプルの中の文字列の自動連結は、カンマ忘れと見分けがつかない | 直す（自動修正できる） |
| PT012 | 1 | `pytest.raises()`の中は1文だけにする | 直す |
| S105 / S106 / S107 | 8 | パスワードらしいものがコードに直接書かれている | テストは設定で除外し、`config.py`は書き換える |

### なぜ設定に書いていないRUF007とISC004が出たのか

`extend-select`は、ruffの標準セットに「**追加する**」という意味。ruff 0.17.5の標準セット（何も指定しなくても有効になるルール）は407個あり、RUF007とISC004はそこに入っている。

今の設定では、標準セットの407個に、`extend-select`で足した147個（E・W・N・S・PT・PTH・T20）を合わせた**554個**が有効になっている。

（`select`と書くと「このリストのルールだけを使う」という意味になり、標準セットは使われない。）

---

### PTH100・PTH118：`os.path`より`pathlib`を使う（2件）

**場所**：`src/fl_demonstro/__init__.py`の29行目（`os.path.abspath`）と44行目（`os.path.join`）

**何を言っているか**：ファイルの場所（パス）を扱うときは、古い`os.path`の関数ではなく、新しい`pathlib`の`Path`を使おう、という指摘。`Path`なら、パスを`/`でつなげるなど読みやすく書ける。同じ関数の31行目はすでに`Path`を使っているので、書き方をそろえると読みやすい。

**直し方**：

```python
# 29行目（前）
return os.path.abspath(path)
# 29行目（後）
return str(Path(path).resolve())

# 44行目（前）
os.path.join(app.instance_path, "sessions"), threshold=1000
# 44行目（後）
str(Path(app.instance_path) / "sessions"), threshold=1000
```

**注意**：

- `str(...)`で文字列に戻しておく。`instance_path`はテストで文字列として比べているため。
- `resolve()`は、シンボリックリンク（別の場所を指す「近道」のようなファイル）の行き先までたどる点が`abspath()`と違う。このプロジェクトでは影響しない。
- `os.environ`を使っているので、`import os`は消さない。

---

### RUF007：隣どうしのペアは`itertools.pairwise()`で書く（1件）

**場所**：`src/fl_demonstro/accounts/passwords.py`の108行目（「12345678」のような連続した文字かを調べる`_is_sequential()`）

**何を言っているか**：`zip(text, text[1:])`は、「1文字目と2文字目」「2文字目と3文字目」…という隣どうしのペアを作る書き方。Python 3.10からは同じことをする`itertools.pairwise()`があり、名前を見ただけで「隣どうしのペア」という意図が分かる。

**直し方**：

```python
from itertools import pairwise  # ファイルの先頭の import に足す

steps = {ord(b) - ord(a) for a, b in pairwise(text)}
```

- 今ある`strict=False`は、`zip()`に「長さがそろっているかは確かめなくてよい」と伝えるためのもの。`pairwise()`にすれば要らなくなる。
- `uv run ruff check --fix --unsafe-fixes`で自動修正もできる。「unsafe（安全でない）」と出るのは、自分で作った特殊な型を渡すと動きが変わる可能性があるため。今回は普通の文字列なので、動きは変わらない。

---

### ISC004：タプルの中で、文字列が自動でつながっている（1件）

**場所**：`src/fl_demonstro/errors.py`の40行目（CSRFエラーの見出しと説明をまとめた`CSRF_ERROR_MESSAGE`）

**何を言っているか**：Pythonでは、文字列を並べて書くと自動で1つにつながる（`"あ" "い"`は`"あい"`になる）。今のコードは、長い説明文を2行に分けるためにこの仕組みを使っている。

ただ、タプルやリストの中では、これと「カンマの書き忘れ」の見分けがつかない。カンマを忘れて2つの項目が1つに混ざっても、エラーにならないので気づけない。

```python
CSRF_ERROR_MESSAGE = (
    "送信できませんでした",
    "ページの有効期限が切れたか、不正な送信の可能性があります。"  # ← カンマ忘れ？
    "ページを再読み込みしてから、もう一度お試しください。",
)
```

今回は「見出し」と「説明」の2つの組で、説明をわざとつなげているので、不具合ではない。

**直し方**：つなげている部分をかっこで囲んで、「わざとつなげている」と分かるようにする。`uv run ruff check --fix --unsafe-fixes`でも直り、そのあと`uv run ruff format`で形が整う。

```python
CSRF_ERROR_MESSAGE = (
    "送信できませんでした",
    (
        "ページの有効期限が切れたか、不正な送信の可能性があります。"
        "ページを再読み込みしてから、もう一度お試しください。"
    ),
)
```

---

### PT012：`pytest.raises()`の中は1文だけにする（1件）

**場所**：`tests/test_migrations.py`の64行目（ユーザー名の重複が断られるかのテスト）

**何を言っているか**：`with pytest.raises(エラー):`の中に文が2つ以上あると、どの文でエラーが起きたのか分からない。そのため、本当は失敗すべきテストが成功してしまうことがある。今のコードには、`execute`（INSERTを実行）と`commit`（確定）の2文が入っている。

**直し方**：試したところ、重複のエラーは`execute`の時点で起きていた。中は`execute`だけにして、`commit`は消す。

```python
with pytest.raises(IntegrityError):
    db.session.execute(INSERT_USER, {"name": "taro"})
```

---

### S105・S106・S107：パスワードらしいものが直接書かれている（8件）

**何を言っているか**：`password`や`secret`などを含む名前に、文字列が直接書かれていると反応する。本物のパスワードや秘密の鍵をコードに書くと、コードを見た人に知られてしまうため。

| ルール | 反応する書き方 | 今回の場所 |
|---|---|---|
| S105 | `SECRET_KEY = "..."`のような代入 | `config.py` 109行目、`test_debug_toolbar.py` 10・17行目、`test_security.py` 24行目 |
| S106 | `関数(password="...")`のような呼び出し | `test_accounts.py` 137行目、`test_auth.py` 115行目、`test_passwords.py` 108行目 |
| S107 | `def 関数(password="...")`のような初期値 | `test_models.py` 8行目 |

**判断**：どれも本物の秘密ではない。テスト用の偽のパスワード（`"wrong-password"`など）か、テスト専用の鍵（`"test-secret-key"`）。

**おすすめの対応**：

1. **テストの7件**：テストでは偽のパスワードを書くのが当たり前なので、設定でテストだけ除外する。すでに`S101`（テストの`assert`）を除外しているのと同じ考え方。

   ```toml
   [tool.ruff.lint.per-file-ignores]
   "tests/**/*.py" = ["S101", "S105", "S106", "S107"]
   ```

2. **`config.py`の`TestingConfig`（1件）**：アプリ本体（`src/`）にあるので、除外ではなく書き換えるのがおすすめ。テスト用の設定はCSRF対策や回数制限を切ってある。もし本番で`APP_ENV=testing`にしてしまうと、誰でも知っている鍵で動くことになり危険。起動のたびにランダムな鍵を作るようにすれば、鍵が知られる心配はなくなる。

   ```python
   import secrets  # ファイルの先頭の import に足す


   class TestingConfig(Config):
       SECRET_KEY = secrets.token_hex(32)  # 起動のたびに作るランダムな鍵
   ```

   - テストの中の`SECRET_KEY = "test-secret-key"`も`SECRET_KEY = TestingConfig.SECRET_KEY`にすれば、文字列を直接書かずに済む（すでにある`SESSION_TYPE = TestingConfig.SESSION_TYPE`と同じ書き方）。
   - さらに安全にするなら、`APP_ENV`で`testing`を選べないようにする方法もある（その場合は`tests/test_config.py`とREADMEも直す）。

---

### 補足

- **自動修正について**：`--fix --unsafe-fixes`で直せる「2件」はISC004とRUF007。「unsafe」は「意味が変わる可能性があるので、人が確かめてから使ってね」という意味。今回の2件は、どちらも意味が変わらないことを確認した。
- **`ruff format`**：新しい設定でも、整形のチェックは通っている（27ファイル）。
