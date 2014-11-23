[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Text

## 概要

Textクラス（Text.php）は、テキスト処理に関するメソッドが格納されたクラスです。

> このクラスはRisoluto-Core v2.0.7より、[Utilクラス（Util.php）](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AUtil)から分割される形で追加されました。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）

***

### autoUrlLink()

#### 概要

引数で指定された文字列中のURLをリンクに変換する

#### 引数

1. 変換対象となる文字列
1. リンククリック時に新規Windowでオープンさせるか（省略可能、true：新規ウィンドウ（デフォルト）、false：現在のウィンドウで）
1. リンクタグに設定するアトリビュート（省略可能、デフォルト：null）

#### 戻り値

URLをリンクに変換した後の文字列

#### コード例

```` php
// Return「<a href="http://example.com/" target="_blank">http://example.com/</a>」
echo Text::autoUrlLink('http://example.com/');

// Return「<a href="http://example.com/">http://example.com/</a>」
echo Text::autoUrlLink('http://example.com/', false);

// Return「<a href="http://example.com/" class="foobar">http://example.com/</a>」
echo Text::autoUrlLink('http://example.com/', false, 'class="foobar"');
````

***

### checkFalseVal()

#### 概要

引数で指定された値がfalse判定されるか否かを判定し、判定される場合は引数で指定されたデフォルト値をそうでない場合は元の値を返す

> このメソッドはRisoluto-Core v2.2.0より追加されました

#### 引数

1. 変換対象となる文字列
1. リンククリック時に新規Windowでオープンさせるか（省略可能、true：新規ウィンドウ（デフォルト）、false：現在のウィンドウで）
1. リンクタグに設定するアトリビュート（省略可能、デフォルト：null）

#### 戻り値

引数で指定された元の値または指定されたデフォルト値

#### コード例

```` php
echo Text::checkFalseVal('ALL YOUR BASE ARE BELONG TO US');
````

***
[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)