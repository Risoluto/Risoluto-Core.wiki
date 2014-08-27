[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# カスタマイズのためのヒント：index.php

## 概要

ドキュメントルート配下に配置される唯一のプログラムです。Risolutoの前提となる環境かどうかをチェックし、コアクラスインスタンスを生成、ディスパッチャの呼び出しをおこないます。

## 解説

### PHPのバージョンチェック

```` php
// PHPバージョンが指定された以前のものであれば強制終了
if (version_compare(PHP_VERSION, '5.5.0', '<')) {
    exit('Risoluto requires PHP 5.5.0 or later...');
}
````

ここではPHPのバージョン情報を取得し、PHP5.5系でない場合は処理を中断しています。

もし、PHP5.5系以前のバージョンでRisolutoを動作させたい場合は、ここを編集すると動くかもしれません。
（ただし、RisolutoではPHP5.5系でのみ使用可能なメソッド等を使用している場合があるので、正常動作は保証できません）

### URLの正規化

この機能はRisoluto-Core v2.1.0より改善されました。詳細は[Risolutoを設定する - URL_CANONICALファイル](https://github.com/Risoluto/Risoluto-Core/wiki/Risoluto%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B#url_canonical%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)をご覧ください。
```` php
// // OPTIONAL: URLの正規化
// if (isset($_SERVER['SERVER_NAME']) and !preg_match('/^www.*/i', $_SERVER['SERVER_NAME'])) {
//     header('Location: ' . ((isset($_SERVER['HTTPS']) and !empty($_SERVER['HTTPS'])) ? 'https' : 'http')
//                         . '://www.' . $_SERVER['SERVER_NAME'] . $_SERVER['REQUEST_URI'], true, 301);
//     exit;
// }
````

URLの正規化（wwwなしでアクセスされた場合にwwwありのURLにリダイレクトさせる）が必要な場合は、ここのコメントアウトを解除することで簡単に実現できます。

「wwwありの時にwwwなしへリダイレクトさせたい」、「wwwから始まらないURLへリダイレクトさせたい」などの場合もここを編集することで実現できるはずです。

### 定数定義

```` php
define('RISOLUTODIR', dirname(dirname(__FILE__)));

define('RISOLUTO_DOCROOT', dirname(__FILE__));
define('RISOLUTO_SYSROOT', RISOLUTODIR . '/risoluto/');

define('RISOLUTO_APPS', RISOLUTO_SYSROOT . 'apps/');
define('RISOLUTO_CLI', RISOLUTO_SYSROOT . 'cli/');
define('RISOLUTO_CONF', RISOLUTO_SYSROOT . 'conf/');
define('RISOLUTO_DATA', RISOLUTO_SYSROOT . 'data/');
define('RISOLUTO_LIB', RISOLUTO_SYSROOT . 'lib/');

define('RISOLUTO_CACHE', RISOLUTO_DATA . 'cache/');
define('RISOLUTO_LOGS', RISOLUTO_DATA . 'logs/');
define('RISOLUTO_SESS', RISOLUTO_DATA . 'sess/');
define('RISOLUTO_UPLOAD', RISOLUTO_DATA . 'upload/');

define('RISOLUTO_LIB_VENDOR', RISOLUTO_LIB . 'vendor/');
````

ここで各種定数を定義しています。Risolutoに関連するディレクトリに関する定数です。
これらの定数はユーザアプリケーション側から使用することもできます。

Risolutoを特殊なディレクトリ配置で使用したい場合などは、この部分をカスタマイズする必要があるかもしれません。

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)