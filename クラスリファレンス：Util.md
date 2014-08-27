[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Util

## 概要

Utilクラス（Util.php）は、普段よく使う処理を簡単におこなうためのメソッドが格納されたクラスです。

> このクラスは[Risoluto-Core v2.0.7](https://github.com/Risoluto/Risoluto-Core/releases/tag/v2.0.7)がリリースされた際に廃止されました。
> このクラスは互換性のために残されていますが、v2.1.0で削除されました。
> 今後は[「Dateクラス(Date.php)」](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9ADate)、[「Fileクラス(File.php)」](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AFile)、[「Textクラス(Text.php)」](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AText)、[「Urlクラス(Url.php)」](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AUrl)、[「Validateクラス(Validate.php)」](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9AValidate)を使用してください。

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
$obj = new Util;
echo $obj->GetBaseUrl($_SERVER);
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
$obj = new Util;
echo $obj->RedirectTo('FooBar', array('key1', 'key2'), array('val1', 'val2'));
````

***

### StatChecker()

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
$obj = new Util;
echo $obj->StatChecker(array('path' => '/path/to/dir/foobar.ini', 'stat' => 'readable'));
````

***

### FileOperator()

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
$obj = new Util;
$obj->FileOperator('make', '/path/to/dir/make.txt');
$obj->FileOperator('copy', '/path/to/dir/make.txt', '/path/to/dir/make_copy.txt');
$obj->FileOperator('copy_with_replace', '/path/to/dir/make.txt', '/path/to/dir/make_copy2.txt', 'FOOBAR');
$obj->FileOperator('move', '/path/to/dir/make_copy.txt', '/dev/null');
$obj->FileOperator('unlink', '/path/to/dir/make_copy2.txt');
$obj->FileOperator('mkdir', '/path/to/dir/make_dir');
$obj->FileOperator('rmdir', '/path/to/dir/make_dir');
$obj->FileOperator('symlink', '/path/to/dir/make.txt', '/path/to/dir/make.sl');
````

***

### AutoUrlLink()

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
$obj = new Util;

// Return「<a href="http://example.com/" target="_blank">http://example.com/</a>」
echo $obj->AutoUrlLink('http://example.com/');

// Return「<a href="http://example.com/">http://example.com/</a>」
echo $obj->AutoUrlLink('http://example.com/', false);

// Return「<a href="http://example.com/" class="foobar">http://example.com/</a>」
echo $obj->AutoUrlLink('http://example.com/', false, 'class="foobar"');
````

***

### IsEmailAddr()

#### 概要

引数で指定された文字列が電子メールアドレスとして正しいかを判定する

#### 引数

1. 対象となる文字列

#### 戻り値

判定結果（true：正しい、false：正しくない）

#### コード例

```` php
$obj = new Util;
echo $obj->IsEmailAddr('foobar@example.com');
````

***

### IsHalfWidth()

#### 概要

引数で指定された文字列がいわゆる「半角文字」のみで構成されているかを判定する

#### 引数

1. 対象となる文字列

#### 戻り値

判定結果（true：いわゆる「半角文字」のみ、false：いわゆる「半角文字」以外が含まれる）

#### コード例

```` php
$obj = new Util;
echo $obj->IsEmailAddr('abcdefg');
````

***

### IsLeapYear()

#### 概要

引数で指定された西暦年（4桁）が閏年か判定する

#### 引数

1. 対象となる西暦年（4桁）

#### 戻り値

判定結果（true：閏年である、false：閏年ではない）

#### コード例

```` php
$obj = new Util;
echo $obj->IsLeapYear(2014);
````

***

### IsBetween()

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
$obj = new Util;
echo $obj->IsBetween(10, 0, 100);
````

***

### CnvYear()

#### 概要

引数で指定された西暦年（4桁）を和暦に変換する

#### 引数

1. 対象となる西暦年（4桁）

#### 戻り値

変換結果（エラーなどの場合は空文字）

このメソッドでは、1868年以前の和暦は取得できません（明治以降のみ対応）
また、あくまで「年」のみを意識したものであり「月」や「日」を意識した厳密な判定ではありません

#### コード例

```` php
$obj = new Util;
echo $obj->CnvYear(2014);
````

***

### GenYear()

#### 概要

「年」の情報が含まれた配列を生成する

このメソッドはセレクトボックスなどで使用するための配列を生成するものです

#### 引数

1. 配列の先頭を未選択を意味するキー／値にするか（省略可能、true：する、false：しない（デフォルト））
1. 未選択を意味するキー（省略可能、デフォルト：''）
1. 未選択を意味する値（省略可能、デフォルト：''）
1. 生成開始年（省略可能、デフォルト：現在年から5年前）
1. 生成年数（省略可能、デフォルト：10年分）
1. 値の形式（省略可能、0:西暦のみ（デフォルト）、1:和暦のみ、2:両方）

#### 戻り値

「年」の情報が格納された配列

#### コード例

```` php
$obj = new Util;
echo $obj->GenYear(true, '0000', '選択してください', 2000, 14, 2);
````

***

### GenMonth()

#### 概要

「年」の情報が含まれた配列を生成する

このメソッドはセレクトボックスなどで使用するための配列を生成するものです

#### 引数

1. 配列の先頭を未選択を意味するキー／値にするか（省略可能、true：する、false：しない（デフォルト））
1. 未選択を意味するキー（省略可能、デフォルト：''）
1. 未選択を意味する値（省略可能、デフォルト：''）

#### 戻り値

「月」の情報が格納された配列

#### コード例

```` php
$obj = new Util;
echo $obj->GenMonth(true, '00', '選択してください');
````

***

### GenDay()

#### 概要

「日」の情報が含まれた配列を生成する

このメソッドはセレクトボックスなどで使用するための配列を生成するものです

#### 引数

1. 配列の先頭を未選択を意味するキー／値にするか（省略可能、true：する、false：しない（デフォルト））
1. 未選択を意味するキー（省略可能、デフォルト：''）
1. 未選択を意味する値（省略可能、デフォルト：''）
1. 生成対象となる「月」と「年」の情報が含まれた連想配列（省略可能、month：月、year：年）

第4引数は特定の「月」用の配列を生成する場合に指定します

#### 戻り値

「日」の情報が格納された配列

#### コード例

```` php
$obj = new Util;
echo $obj->GenDay(true, '00', '選択してください', array('month' => 2, year => 2014));
````

***

### GenHour()

#### 概要

「時」の情報が含まれた配列を生成する

このメソッドはセレクトボックスなどで使用するための配列を生成するものです

#### 引数

1. 配列の先頭を未選択を意味するキー／値にするか（省略可能、true：する、false：しない（デフォルト））
1. 未選択を意味するキー（省略可能、デフォルト：''）
1. 未選択を意味する値（省略可能、デフォルト：''）
1. 24時間制にするかどうか（省略可能、true：24時間制（デフォルト）、false：12時間制（値の方に「午前」または「午後」が付く））

#### 戻り値

「時」の情報が格納された配列

#### コード例

```` php
$obj = new Util;
echo $obj->GenHour(true, '00', '選択してください', false);
````

***

### GenMinSec()

#### 概要

「分」または「秒」の情報が含まれた配列を生成する

このメソッドはセレクトボックスなどで使用するための配列を生成するものです

#### 引数

1. 配列の先頭を未選択を意味するキー／値にするか（省略可能、true：する、false：しない（デフォルト））
1. 未選択を意味するキー（省略可能、デフォルト：''）
1. 未選択を意味する値（省略可能、デフォルト：''）

#### 戻り値

「分」または「秒」の情報が格納された配列

#### コード例

```` php
$obj = new Util;
echo $obj->GenMinSec(true, '00', '選択してください');
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)