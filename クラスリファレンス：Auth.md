[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Auth

## 概要

Authクラス（Auth.php）は、認証に関するメソッドが格納されたクラスです。Risoluto-Core v2.2.0以降で使用可能です。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

***

### getBasicAuthDialog()

#### 概要

BASIC認証のダイアログを表示するためのヘッダを出力します。
認証情報が存在する場合は、認証処理を行います。

#### 引数

1. レルム（省略可、デフォルトは'Authorization Required'）
1. ブラウザ側に出力するメッセージ（省略可、デフォルトは'Authorization Required'）

#### 戻り値

ユーザ情報：認証成功/false: 認証失敗時

#### コード例

```` php
var_dump(Auth::getBasicAuthDialog());
````

***

### callProviderMethod()

#### 概要

認証プロバイダのメソッドをコールします。

#### 引数

1. オペレーション識別子（init/addUser/addGroup/modUser/modGroup/delUser/delGroup/showUser/showGroup/showUserAll/showGroupAll）
1. オプション情報（省略可）

#### 戻り値

trueまたは取得内容:成功/false:失敗

#### コード例

```` php
var_dump(Auth::callProviderMethod('showUserAll'));
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)