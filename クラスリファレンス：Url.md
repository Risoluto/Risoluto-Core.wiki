[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Url

## 概要

Urlクラス（Url.php）は、URL操作に関するメソッドが格納されたクラスです。

> このクラスは[Risoluto-Core v2.0.7](https://github.com/Risoluto/Risoluto-Core/releases/tag/v2.0.7)より、[Utilクラス（Util.php）](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AUtil)から分割される形で追加されました。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

***

### GetBaseUrl()

#### 概要

サイトのURL情報を取得します

#### 引数

1. $_SERVER 相当の情報が格納された配列(省略可能、'HTTP_HOST'／'SERVER_PORT'／'PHP_SELF'の情報が必要)

#### 戻り値

サイトのURL情報

#### コード例

```` php
echo Url::GetBaseUrl($_SERVER);
````

***

### RedirectTo()

#### 概要

Risoluto内の指定された画面へ遷移する

#### 引数

1. リダイレクト先の画面識別子（省略可能）
1. リダイレクト時に付与するGETパラメタのキー（省略可能）
1. リダイレクト時に付与するGETパラメタの値（省略可能）

#### 戻り値

戻り値はありません

#### コード例

```` php
    echo Url::RedirectTo('FooBar', array('key1', 'key2'), array('val1', 'val2'));
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)