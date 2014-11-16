[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：File

## 概要

Fileクラス（File.php）は、ファイルシステム操作に関するメソッドが格納されたクラスです。

> このクラスはRisoluto-Core v2.0.7より、[Utilクラス（Util.php）](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AUtil)から分割される形で追加されました。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

> Risoluto-Core v2.2.0よりメソッド名がcamelCase（lower-camelcase）になりました。それ以前のバージョンでは先頭が大文字です（upper-camelcase）

***

### statChecker()

#### 概要

ファイルやディレクトリの状態が要求された状態になっているかをチェックする

#### 引数

1. 判定対象と判定項目に対する情報が格納された連想配列

下記の情報が含まれている必要があります。

* 'path'：判定対象のパス
* 'stat'：要求される状態（'readable'（読み込み可能か）または'writable'（書き込み可能か））

#### 戻り値

判定結果が格納された連想配列

下記の情報が含まれています。いずれの場合も不明な場合は'unknown'となります。

* 'path'：判定対象のパス
* 'required'：要求される状態
* 'real'：現在の状態
* 'result'：判定結果（'OK'または'NG'）

#### コード例

```` php
echo File::statChecker(array('path' => '/path/to/dir/foobar.ini', 'stat' => 'readable'));
````

***

### fileOperator()

#### 概要

ファイルやディレクトリに対する各種操作をおこなう

#### 引数

1. 操作内容(make/copy/copy_with_replace/move/unlink/mkdir/rmdir/symlink のいずれか)
1. 操作対象となるファイルやディレクトリのパス
1. コピー先（「copy」、「copy_with_replace」）または移動先（「move」）、シンボリックリンク作成先（「symlink」）を指定
1. ファイル中の識別子を置換する文字列（「copy_with_replace」）

* 第1引数が「make」（空ファイルの作成）の場合：第2引数に作成したいファイルのパスを指定します
* 第1引数が「copy」（コピー）の場合：第2引数にコピー元のファイルまたはディレクトリのパス、第3引数にコピー先のパスを指定します（第4引数は省略可能であり、指定しても無視されます）
* 第1引数が「copy_with_replace」（内容を置換してコピー）の場合：第2引数にコピー元のファイルまたはディレクトリのパス、第3引数にコピー先のパス、第4引数にコピー元ファイル中に含まれる「`[[[_PREFIX]]]`」という文字列を置換する文字列を指定します
* 第1引数が「move」（移動）の場合：第2引数に移動元のファイルまたはディレクトリのパス、第3引数に移動先のパスを指定します（第4引数は省略可能であり、指定しても無視されます）
* 第1引数が「unlink」（ファイル削除）の場合：第2引数に削除対象のファイルのパスを指定します（第3および第4引数は省略可能であり、指定しても無視されます）
* 第1引数が「mkdir」（ディレクトリの作成）の場合：第2引数に作成するディレクトリのパスを指定します（第3および第4引数は省略可能であり、指定しても無視されます）
* 第1引数が「rmdir」（ディレクトリの削除）の場合：第2引数に削除するディレクトリのパスを指定します（第3および第4引数は省略可能であり、指定しても無視されます）
* 第1引数が「symlink」（シンボリックリンク作成）の場合：第2引数にシンボリックリンクが指し示す先のファイルのパス、第3引数にシンボリックリンク作成先のパスを指定します（第4引数は省略可能であり、指定しても無視されます）

#### 戻り値

処理結果（true：成功、false：失敗）

#### コード例

```` php
File::fileOperator('make', '/path/to/dir/make.txt');
File::fileOperator('copy', '/path/to/dir/make.txt', '/path/to/dir/make_copy.txt');
File::fileOperator('copy_with_replace', '/path/to/dir/make.txt', '/path/to/dir/make_copy2.txt', 'FOOBAR');
File::fileOperator('move', '/path/to/dir/make_copy.txt', '/dev/null');
File::fileOperator('unlink', '/path/to/dir/make_copy2.txt');
File::fileOperator('mkdir', '/path/to/dir/make_dir');
File::fileOperator('rmdir', '/path/to/dir/make_dir');
File::fileOperator('symlink', '/path/to/dir/make.txt', '/path/to/dir/make.sl');
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)