[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Session

## 概要

Sessionクラス（Session.php）は、セッションに関する操作をおこなうためのクラスです。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）

***

### start()

#### 概要

セッションをスタートさせます。

#### 引数

1. セッションファイルを保存するディレクトリのパス（省略可能）
2. セッション名（省略可能）

#### 戻り値

処理結果（true：セッションスタート成功/false:セッションスタート失敗）

#### コード例

```` php
$obj = new Session;
$obj->start('/path/to/dir/foobar/', 'hoge');
````

***

### restart()

#### 概要

セッションを再スタートさせます。

#### 引数

1. セッションファイルを保存するディレクトリのパス（省略可能）
2. セッション名（省略可能）

#### 戻り値

処理結果（true：セッション再スタート成功/false:セッション再スタート失敗）

#### コード例

```` php
$obj = new Session;
$obj->restart('/path/to/dir/foobar/', 'hoge');
````

***

### end()

#### 概要

セッションをストップさせます。

セッションをストップさせずにセッションの内容をクリアしたい場合は、RevokeAll()を使用する方法があります。

#### 引数

引数はありません

#### 戻り値

処理結果（true：セッションストップ成功/false:セッションストップ失敗）

#### コード例

```` php
$obj = new Session;
$obj->end();
````

***

### store()

#### 概要

セッションに値を格納します。

#### 引数

1. セッション変数（識別）名
1. 格納する値

#### 戻り値

常にtrue

#### コード例

```` php
$obj = new Session;
$obj->store('foobar', 'hoge');
````

***

### load()

#### 概要

セッションに格納した値を取得します。

#### 引数

1. セッション変数（識別）名

#### 戻り値

取得した値、またはnull（指定されたセッション変数（識別）名が存在しない場合）

#### コード例

```` php
$obj = new Session;
$obj->load('foobar');
````

***

### isThere()

#### 概要

指定されたセッション変数（識別）名が存在するかをチェックします。

#### 引数

1. セッション変数（識別）名

#### 戻り値

true（存在する場合）、またはfalse（存在しない場合）

#### コード例

```` php
$obj = new Session;
$obj->isThere('foobar');
````

***

### revoke()

#### 概要

指定されたセッション変数（識別）名の情報を削除します。

#### 引数

1. セッション変数（識別）名

#### 戻り値

常にtrue

#### コード例

```` php
$obj = new Session;
$obj->revoke('foobar');
````

***

### revokeAll()

#### 概要

セッション中の情報をすべて削除します。

このメソッドはセッションをストップさせません。もし、セッションをストップさせても支障が無い場合は、End()を使用する方法もあります。

#### 引数

引数はありません

#### 戻り値

常にtrue

#### コード例

```` php
$obj = new Session;
$obj->revokeAll();
````

***

### getRand()

#### 概要

マイクロセコンドの時刻情報をシードに使用し、乱数を生成する

> このメソッドはRisoluto-Core v2.2.0より追加されました

#### 引数

引数はありません

#### 戻り値

生成された乱数値

#### コード例

```` php
$obj = new Session;
echo $obj->genRand();
````

***
[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)