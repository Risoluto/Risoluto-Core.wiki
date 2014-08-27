[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# カスタマイズのためのヒント：RisolutoControllerBase

## 概要

RisolutoControllerBaseクラス（RisolutoControllerBase.php）は、ユーザが作成するアプリケーションのコントローラが継承することを想定したクラスです。一般にRisolutoのユーザアプリケーションが必要とする処理をおこなうメソッドが含まれています。

なお、下記の情報は必要に応じてオーバライドする場合やカスタマイズする際の参考情報として提供されているものです。

## 解説

## ユーザアプリケーションで使用可能なメソッド

***

### GetParam()

#### 概要

クラス変数に保存されたパラメタ情報を取得する

#### 引数

引数はありません

#### 戻り値

パラメタ情報が格納されたクラス変数の値

#### コード例

```` php
$param = $this->GetParam();
````

***

### InitTemplate()

#### 概要

テンプレートエンジンを初期化する

このメソッドはv2.1.0以降非推奨となり、メソッド本体は[RisolutoViewTrait](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9ARisolutoViewTrait)に移動されました。これは画面表示を伴わないアプリケーションを考慮したことにより構成を変更したためです。

#### 引数

1. テンプレートが格納されたディレクトリのパス

#### 戻り値

テンプレートエンジンのオブジェクト

#### コード例

```` php
$obj = $this->InitTemplate('/path/to/dir/');
$this->AssignTemplate($obj, array('key' => 'value'));
$this->DispTemplate($obj, 'foobar.tpl');
````

***

### AssignTemplate()

#### 概要

テンプレートに値をアサインする

このメソッドはv2.1.0以降非推奨となり、メソッド本体は[RisolutoViewTrait](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9ARisolutoViewTrait)に移動されました。これは画面表示を伴わないアプリケーションを考慮したことにより構成を変更したためです。

#### 引数

1. テンプレートエンジンのオブジェクト（InitTemplate()の戻り値）
1. アサインする値が格納された連想配列

#### 戻り値

常にtrue

#### コード例

```` php
$obj = $this->InitTemplate('/path/to/dir/');
$this->AssignTemplate($obj, array('key' => 'value'));
$this->DispTemplate($obj, 'foobar.tpl');
````

***

### DispTemplate()

#### 概要

Webブラウザに表示または表示内容を取得する

このメソッドはv2.1.0以降非推奨となり、メソッド本体は[RisolutoViewTrait](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9ARisolutoViewTrait)に移動されました。これは画面表示を伴わないアプリケーションを考慮したことにより構成を変更したためです。

#### 引数

1. テンプレートエンジンのオブジェクト（InitTemplate()の戻り値）
1. テンプレートファイル名
1. モード（view：Webブラウザに表示（デフォルト）、fetch：表示内容を取得）

#### 戻り値

モードがviewの時は常にtrue、モードがfetchの時は取得結果（取得できなかったときはfalse）

#### コード例

```` php
$obj = $this->InitTemplate('/path/to/dir/');
$this->AssignTemplate($obj, array('key' => 'value'));
$this->DispTemplate($obj, 'foobar.tpl');
````

***

### GetDefaultHeader()

#### 概要

HTMLの<head>タグ内で使用する情報を取得する

Risolutoに同梱されているヘッダ（header.tpl）内で使用するためのもので、AssignTemplate()メソッドにてアサインします。

このメソッドはv2.1.0以降非推奨となり、メソッド本体は[RisolutoViewTrait](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9ARisolutoViewTrait)に移動されました。これは画面表示を伴わないアプリケーションを考慮したことにより構成を変更したためです。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報が格納された配列

下記の情報が格納された連想配列です。

* 'robots'
* 'Description'
* 'keywords'
* 'author'
* 'css'
* 'js'
* 'favicon'
* 'title'
* 'outboards'

#### コード例

```` php
var_dump($this->GetDefaultHeader());
````

***

## ユーザアプリケーション側でオーバーライドすることを想定したメソッド

***

### Init()

#### 概要

ユーザアプリケーションの初期化処理を記述する

Risolutoのディスパッチャにより最初に呼び出されます

#### 引数

1. パラメタ情報

この情報はRisolutoのディスパッチャにより提供されます

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### Play()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、後述のPlayGet/PlayPost/PlayPut/PlayDelete/PlayOption/PlayHead/PlayTrace/PlayConnectが定義されてないときに呼ばれるメソッドです

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayGet()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがGETでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayPost()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがPOSTでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayPut()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがPUTでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayDelete()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがDELETEでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayOption()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがOPTIONでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayHead()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがHEADでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

***

### PlayTrace()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがTRACEでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### PlayConnect()

#### 概要

ユーザアプリケーション側で必要となる処理を記述する

Init()の後に呼び出され、HTTPのメソッドがCONNECTでアクセスされた場合にコールされます
このメソッドが定義されていないときはPlay()メソッドがコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### Error()

#### 概要

Init()またはPlay/PlayGet/PlayPost/PlayPut/PlayDelete/PlayOption/PlayHead/PlayTrace/PlayConnectをコールされている間に例外が発生した場合の処理を記述する

#### 引数

1. エラー（例外）オブジェクト

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

### Clean()

#### 概要

ユーザアプリケーションの実行後に必要となる処理を記述する

このメソッドは例外が発生下かどうかによらずコールされます

#### 引数

引数はありません

#### 戻り値

戻り値はありません

#### コード例

コード例はありません

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)