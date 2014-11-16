[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Url

## 概要

Urlクラス（Url.php）は、URL操作に関するメソッドが格納されたクラスです。

> このクラスはRisoluto-Core v2.0.7より、[Utilクラス（Util.php）](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AUtil)から分割される形で追加されました。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）

***

### getBaseUrl()

#### 概要

サイトのURL情報を取得します

#### 引数

1. $_SERVER 相当の情報が格納された配列(省略可能、'HTTP_HOST'／'SERVER_PORT'／'PHP_SELF'の情報が必要)

#### 戻り値

サイトのURL情報

#### コード例

```` php
echo Url::getBaseUrl($_SERVER);
````

***

### redirectTo()

#### 概要

Risoluto内の指定された画面へ遷移する

> Risoluto-Core v2.1.0以前のRedirectTo()は致命的なバグがあるため、第2及び第3引数を指定した場合に正常に動作しませんでした。

> Risoluto-Core v2.1.1にてバグは修正され、そのタイミングで機能拡充がなされました。このリファレンスにはRisoluto-Core v2.1.1の情報が記載されています。

> このメソッドは自サイト内でのリダイレクトを行うことを前提に設計されています。他サイトへのリダイレクトにも使おうと思えば使えます。しかし、それは推奨しません。

#### 引数

1. リダイレクト先の画面識別子（省略可能）
1. リダイレクト時に付与するパラメタが格納された連想配列（省略可能）
1. リダイレクト時に付与するHTTPステータスコード（省略可能、デフォルトは'302'）
1. $_SERVER相当の情報が含まれた連想配列（省略可能、'HTTP_HOST'／'SERVER_PORT'／'PHP_SELF'の情報が必要）

#### 戻り値

戻り値はありません

#### コード例

```` php
    Url::redirectTo('FooBar', array('key1' => 'val1', 'key2' => 'val2'), '303');
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)