[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Log

## 概要

Logクラス（Log.php）は、ログ出力をおこなうためのクラスです。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）

***

### setLogFile()

#### 概要

出力先のログファイルをフルパスで指定します。ファイル名に「\[\[\[REPLACED\]\]\]」の文字を含めると、その部分は現在日付（YYYYMMDD）に置換されます。

デフォルトのパスがセットされるので、特に支障が無ければこのメソッドを明示的に呼び出す必要はありません。

#### 引数

1. ログファイルのパス

#### 戻り値

戻り値はありません

#### コード例

```` php
$obj = new Log;
$obj->setLogFile('/path/to/dir/foobar.log');
````

***

### setCurrentLogLevel()

#### 概要

現在のログレベルを設定します。

設定可能なログレベルは「stop」、「emerg」、「alert」、「crit」、「error」、「warn」、「notice」、「info」、「debug」のいずれかで、左に行くほど重要度高のログである事を意味し、右に行くほど重要度の低いログである事を示します。

デフォルトのログレベルは「warn」です。特に支障が無ければこのメソッドを明示的に呼び出す必要はありません。

#### 引数

1. ログレベル（stop|emerg|alert|crit|error|warn|notice|info|debug）

#### 戻り値

戻り値はありません

#### コード例

```` php
$obj = new Log;
$obj->setCurrentLogLevel('debug');
````

***

### log()

#### 概要

ログを出力します。

設定可能なログレベルは「stop」、「emerg」、「alert」、「crit」、「error」、「warn」、「notice」、「info」、「debug」のいずれかで、左に行くほど重要度高のログである事を意味し、右に行くほど重要度の低いログである事を示します。

#### 引数

1. ログレベル（stop|emerg|alert|crit|error|warn|notice|info|debug）
2. ログメッセージ

#### 戻り値

書き込んだバイト数（ログを出力して終了）またはtrue（ログを出力せず終了）、false（エラー）

#### コード例

```` php
$obj = new Log;
$obj->log('debug', 'ALL YOUR BASE ARE BELONG TO US!');
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)