[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# Risolutoを動作させるための推奨環境

## OS

GNU/Linuxでの使用を推奨します。

CentOS 6.5(64bit)とMac OS X 10.9(Mavericks)での動作は確認済みです。

## Webサーバ

PHP 5.5系が適切に動作する環境であれば特に制限はありません。

Apache 2.2/2.4系での動作は確認済みです。

## PHP

PHP 5.5系でのみ動作します。

PHPのconfigureオプションによっては、一部または全部が正常に動作しない可能性があります。また、Risoluto内部で使用している外部プロダクトによっては、追加の要求事項が存在する可能性があります。

## テンプレートエンジン

Smarty 3系を推奨します。

RisolutoではSmarty 3系を前提としたテンプレートファイルが含まれていますが、それ以外のテンプレートエンジンを使用することも可能です。

## データベース

Risoluto本体はデータベースを使用していません。

Risolutoの関連プロジェクトではMySQL 5系を前提にする予定があります。

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)