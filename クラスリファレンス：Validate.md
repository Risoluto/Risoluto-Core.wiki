[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Validate

## 概要

Validateクラス（Validate.php）は、データ検証に関するメソッドが格納されたクラスです。

> このクラスはRisoluto-Core v2.0.7より、[Utilクラス（Util.php）](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AUtil)から分割される形で追加されました。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）

***

### isEmailAddr()

#### 概要

引数で指定された文字列が電子メールアドレスとして正しいかを判定する

#### 引数

1. 対象となる文字列

#### 戻り値

判定結果（true：正しい、false：正しくない）

#### コード例

```` php
echo Validate::isEmailAddr('foobar@example.com');
````

***

### isHalfWidth()

#### 概要

引数で指定された文字列がいわゆる「半角文字」のみで構成されているかを判定する

#### 引数

1. 対象となる文字列

#### 戻り値

判定結果（true：いわゆる「半角文字」のみ、false：いわゆる「半角文字」以外が含まれる）

#### コード例

```` php
echo Validate::isEmailAddr('abcdefg');
````

***

### isLeapYear()

#### 概要

引数で指定された西暦年（4桁）が閏年か判定する

#### 引数

1. 対象となる西暦年（4桁）

#### 戻り値

判定結果（true：閏年である、false：閏年ではない）

#### コード例

```` php
echo Validate::isLeapYear(2014);
````

***

### isBetween()

#### 概要

引数で指定された数値が指定の範囲内に収まっているかを判定する

#### 引数

1. 対象となる数値
1. 範囲の下限値
1. 範囲の上限値

#### 戻り値

判定結果（true：範囲内である、false：範囲内ではない（範囲外である））

このメソッドでは、対象となる数値が下限値または上限値と同値だった場合はtrue（範囲内である）と判定されます

#### コード例

```` php
echo Validate::isBetween(10, 0, 100);
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)