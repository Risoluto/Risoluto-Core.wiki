[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Session

## 概要

Sessionクラス（Session.php）は、セッションに関する操作をおこなうためのクラスです。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

***

### Start()

#### 概要

セッションをスタートさせます。

#### 引数

1. セッションファイルを保存するディレクトリのパス（省略可能）
2. セッション名（省略可能）

#### 戻り値

処理結果（true：セッションスタート成功/false:セッションスタート失敗）

#### コード例

    $obj = new Session;
    $obj->Start('/path/to/dir/foobar/', 'hoge');

***

### Restart()

#### 概要

セッションを再スタートさせます。

#### 引数

1. セッションファイルを保存するディレクトリのパス（省略可能）
2. セッション名（省略可能）

#### 戻り値

処理結果（true：セッション再スタート成功/false:セッション再スタート失敗）

#### コード例

    $obj = new Session;
    $obj->Restart('/path/to/dir/foobar/', 'hoge');

***

### End()

#### 概要

セッションをストップさせます。

#### 引数

引数はありません

#### 戻り値

処理結果（true：セッションストップ成功/false:セッションストップ失敗）

#### コード例

    $obj = new Session;
    $obj->End();

***

### Store()

#### 概要

セッションに値を格納します。

#### 引数

1. セッション変数（識別）名
1. 格納する値

#### 戻り値

常にtrue

#### コード例

    $obj = new Session;
    $obj->Store('foobar', 'hoge');

***

### Load()

#### 概要

セッションに格納した値を取得します。

#### 引数

1. セッション変数（識別）名

#### 戻り値

取得した値、またはnull（指定されたセッション変数（識別）名が存在しない場合）

#### コード例

    $obj = new Session;
    $obj->Load('foobar');

***

### IsThere()

#### 概要

指定されたセッション変数（識別）名が存在するかをチェックします。

#### 引数

1. セッション変数（識別）名

#### 戻り値

true（存在する場合）、またはfalse（存在しない場合）

#### コード例

    $obj = new Session;
    $obj->IsThere('foobar');

***

### Revoke()

#### 概要

指定されたセッション変数（識別）名の情報を削除します。

#### 引数

1. セッション変数（識別）名

#### 戻り値

常にtrue

#### コード例

    $obj = new Session;
    $obj->Revoke('foobar');

***

### RevokeAll()

#### 概要

セッション中の情報をすべて削除します。

#### 引数

引数はありません

#### 戻り値

常にtrue

#### コード例

    $obj = new Session;
    $obj->RevokeAll();

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)