[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# カスタマイズのためのヒント：Core

## 概要

Core（Core.php）クラスはRisolutoの中核部分に関する処理が含まれているクラスです。

## 解説

### ディスパッチャ

Perform()メソッドは、[index.php](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9Aindex.php)内で呼び出されます。このメソッドではディスパッチ処理がおこなわれているので、ユーザアプリケーションのメソッドコールをカスタマイズしたい場合はチェックすると良いでしょう。

### コールするクラスの決定

FindCallClass()メソッドでは、URLで指定されたパラメタに応じて呼び出すクラスを決定しています。またユーザアプリケーションに引き渡すために、URLからパラメタの情報を取得する処理もおこなっています。

なお、Risoluto-Core v2.0.8以降ではGETで指定された「seq」（$_GET['seq']の値）をFixSeqParam()というメソッドを用いていくつかの文字列を編集しています（連続する「.」と「_」は1つのみに、「/」、「¥」、「\」、「¥」、スペース、タブ、改ページ、空白文字は削除）。この処理をおこなう前のURLが必要な場合は、「$_GET['seq']」を直接参照することで取得できます（$_GET['seq']の値は変更されません）。

URLでクラスが指定されなかった場合や指定されたクラスが存在しない場合、サーバの負荷がしきい値を超えた場合などの時、[risoluto.ini](https://github.com/Risoluto/Risoluto-Core/wiki/Risoluto%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B#risolutoini)で指定された情報に基づき、呼び出すクラスを変更します。

このあたりの動きをカスタマイズしたいときは、これらのメソッドをチェックすると良いでしょう。

### エラーの出力

CoreError()メソッドではCoreクラス内で発生したエラーに基づき、エラーメッセージを出力する処理をおこなっています。

最終的なログ出力はRisoluto-Core v2.1.0以降は[RisolutoErrorLogTrait](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9ARisolutoErrorLogTrait)、それより古いバージョンでは[Log](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9ALog)クラスが使用され、デフォルトのログにログレベル「error」にてエラーメッセージが出力されるようになっています。

このあたりをカスタマイズしたい場合は、このメソッドをチェックすると良いでしょう。

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)
