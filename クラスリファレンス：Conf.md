[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Conf

## 概要

Confクラス（Conf.php）は、Iniファイルで記述されたコンフィグファイルを処理し、プログラム中から簡単に使用するためのクラスです。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）
***

### getParseStatus()

#### 概要

コンフィグがパース済みかどうかを判定します

#### 引数

引数はありません

#### 戻り値

パース状況（true：パース済み/false:未パース）

#### コード例

```` php
$obj = new Conf;
if ($obj->getParseStatus()) {
    echo "parseされています";
} else {
    echo "parseされていません";
}
````

***

### parse()

#### 概要

引数で指定されたIniファイルをパースします

#### 引数

1. パース対象となるIniファイルのパス

#### 戻り値

パース結果（true：パース成功/false:パース失敗）

#### コード例

```` php
$obj = new Conf;
if ($obj->parse('/path/to/dir/foobar.ini')) {
    echo "parse成功";
} else {
    echo "parse失敗";
}
````

***

### getIni()

#### 概要

Iniファイル中から引数で指定した条件にマッチする値を取得します

#### 引数

1. 取得したいセクション名（省略可）
1. 取得したいキー名（省略可）

#### 戻り値

取得結果（パースが済んでいない場合や取得対象が存在しなかった場合はnull）

セクション名とキー名の双方が引数として与えられなかった場合はIniファイルの内容すべてを、キー名のみ与えられない場合はIniファイル中の該当セクション内の項目すべてが返却される。

#### コード例

```` php
$obj = new Conf;
$obj->parse('/path/to/dir/foobar.ini');
echo $obj->getIni('SECTION', 'KEY');
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)