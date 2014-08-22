[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# Risoluto開発環境の構築方法について

## はじめに

このドキュメントでは、Risolutoの開発環境を構築する方法についてまとめています。

Risolutoの開発に参加するには通常とは少々異なるセットアップが必要になります。例えば、Risolutoでは不完全ながらも[PHPUnit](http://phpunit.de/)を使用したユニットテストを用意しています。これらはリポジトリへのPushが行われた際に[Travis-CI](https://travis-ci.com/)により実行されることを想定して用意していますが、開発者が手動で実行することも可能です。しかし、通常の環境ではPHPUnit関連のパッケージがインストールされませんので、それらをインストールする必要があります。

## 動作確認用環境の準備

まず、Risolutoが動作可能な環境を構築してください。詳細については[Risolutoを動作させるための推奨環境](https://github.com/Risoluto/Risoluto-Core/wiki/Risoluto%E3%82%92%E5%8B%95%E4%BD%9C%E3%81%95%E3%81%9B%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E6%8E%A8%E5%A5%A8%E7%92%B0%E5%A2%83)や[Risolutoの入手とインストール／アップデート／アンインストール](https://github.com/Risoluto/Risoluto-Core/wiki/Risoluto%E3%81%AE%E5%85%A5%E6%89%8B%E3%81%A8%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%EF%BC%8F%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88%EF%BC%8F%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を参照してください。

## Risolutoのインストール

PHPUnitが実行可能なよう、Risolutoをセットアップする必要があります。

通常のセットアップでは

```` bash
cd /path/to/dir/risoluto/lib/
curl -s http://getcomposer.org/installer | php
php composer.phar install -o --no-dev
chmod -R 777 ../../risoluto/data/
````

のようにコマンドを実行するよう指示されますが、Risolutoの開発を行う場合は下記のようなコマンドを実行する必要があります。

```` bash
cd /path/to/dir/risoluto/lib/
curl -s http://getcomposer.org/installer | php
php composer.phar install -o --dev
chmod -R 777 ../../risoluto/data/
````

違いは3行目です。通常のセットアップでは「--no-dev」オプションを使用しますが、Risolutoの開発においては「--dev」オプションを使用します。これにより、PHPUnitによるユニットテスト実行に必要となるパッケージがインストールされます。

また、開発の前に`php composer.phar update  -o --dev`と`php composer.phar self-update`を実行してComposerによってインストールされる外部プロダクトを最新化するクセを付けておいた方が良いかもしれません。

## データベースのセットアップ

Risolutoが用意しているユニットテストの中にはデータベースへのアクセスに関するものが含まれています。このテストを正常に実行する為にはデータベース側の準備が必要です。

### MySQLのインストール

Risolutoでは[MySQL](http://dev.mysql.com/)を使用することを前提としたテストを用意しています。そのため、Risolutoの開発環境と同じサーバにMySQLをインストールする必要があります。インストール方法については、各自使用している開発環境で使用しているOSやディストリビューションの情報を参照してください。

### MySQLの初期設定

Risolutoのテストでは下記の条件を満たした状態でMySQLがセットアップされていることを前提としています。

* MySQLが正常に動作するようインストールされていること
* MySQLのrootユーザが存在すること
* MySQLのrootユーザパスワードが設定されていないこと

条件を満たしている環境が用意できたら、最初の一回だけ下記のコマンドを実行してテスト用のデータベースとテーブルを作成する必要があります。正確に言えば1行目と3行目については不要なのですが、環境を再構築した場合などに備えて用意してあります。

```` bash
mysql -uroot -e 'DROP DATABASE IF EXISTS risoluto_db_test;'
mysql -uroot -e 'CREATE DATABASE IF NOT EXISTS risoluto_db_test;'
mysql -uroot -e 'DROP TABLE IF EXISTS `risoluto_db_test`.`risoluto_db_test`'
mysql -uroot -e 'CREATE TABLE IF NOT EXISTS `risoluto_db_test`.`risoluto_db_test` (`id` int(11) unsigned NOT NULL AUTO_INCREMENT, `column1` varchar(100) DEFAULT NULL, `column2` varchar(100) DEFAULT NULL, PRIMARY KEY (`id`)) ENGINE=InnoDB DEFAULT CHARSET=utf8;'
````

以上のコマンドがエラーなく終了すればOKです。

もし、MySQLの環境をカスタマイズする必要が生じた場合は、/path/to/dir/risoluto/lib/phpunit.xmlを参照してください。この中にDBのユーザ、パスワード、DB名、ホスト名などが定義されています。

## Risolutoの開発

Risolutoの開発環境が整いましたので、自由にRisolutoの開発を行ってください。RisolutoのGitHubリポジトリへPushする際は、Risolutoの標準配布物以外のファイルが含まれないように注意してください。Risoluto Developersとしては、ソースのリポジトリと動作確認用の環境をはっきり分離することをオススメします。

Risoluto DevelopersではOSSライセンスによりPHPStormの使用許諾を受けており、コアメンバーにはライセンスを無償で提供してます。環境の構築に困ったら既存のメンバーにお声がけいただければサポートいたします。

## PHPUnitによるテストの実行

開発を行ったらGitHubにPushする前にPHPUnitによるユニットテストを実行しましょう。

```` bash
cd /path/to/dir/risoluto/lib/
sh ./phpunit_run.sh
````

で実行できます。

いくつか「Incomplete」なテストがあります。これらは現状どのようにテストを書けば良いか悩んでいる箇所ですので、スルーしてください（というか、だれかテストを書くかどう書けば良いかポインタだけでもください）。エラーが出ないことを確認すればOKです。

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)