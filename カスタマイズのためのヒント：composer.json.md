[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# カスタマイズのためのヒント：composer.json

## 概要

Risolutoでは外部プロダクトを容易に導入するために、composerを使用しています。Risolutoのクラスローダも、composerによって生成されるものを使用しています。

## 解説

### PEAR/PEAR2のライブラリをインストールしたい場合

RisolutoでPEAR/PEAR2のライブラリをインストールし使用したい場合は、composer.jsonに下記を追記してください。

    "repositories": [
        {
            "type": "pear",
            "url": "http://pear.php.net",
            "vendor-alias": "pear"
        },
        {
            "type": "pear",
            "url": "http://pear2.php.net",
            "vendor-alias": "pear2"
        }
    ],

その後、「require」または「require-dev」に下記のような定義を追加すると導入することが可能です。

    "pear/Foo": "x.y.z",

    "pear2/Bar": "x.y.z",

この方法以外にもPEAR/PEAR2のライブラリを使用する方法はありますが、Risolutoとしてはこの方法をオススメいたします。

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)