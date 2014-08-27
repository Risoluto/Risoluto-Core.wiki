[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# カスタマイズのためのヒント：RisolutoErrorLogTrait

## 概要

RisolutoErrorLogTrait（RisolutoErrorLogTrait.php）は、ログ出力を簡単に行う為に用意されたトレイトです。v2.1.0から追加されました。

「RisolutoErrorLog($loglevel, $msg)」というプライベートなメソッドが定義されています。第1引数にログレベル（ログレベルについてはクラスリファレンスの[Log](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AF%E3%83%A9%E3%82%B9%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9%EF%BC%9ALog)を参照してください）、第2引数に出力したいメッセージを指定します。

下記のように使用します。

```` php
<?php

namespace Risoluto;

class Foo
{
    use RisolutoErrorLogTrait;
    public function Bar()
    {
        $this->RisolutoErrorLog('error', 'All your base are belong to us!');
    }
}
````

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)