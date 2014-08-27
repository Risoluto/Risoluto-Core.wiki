[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# カスタマイズのためのヒント：RisolutoViewTrait

## 概要

RisolutoViewTrait（RisolutoViewTrait.php）は、ユーザアプリケーションで使用するViewに関する様々な機能を提供するために用意されています。v2.1.0から追加されました。

このトレイトには、旧バージョンで[RisolutoControllerBase](https://github.com/Risoluto/Risoluto-Core/wiki/%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%92%E3%83%B3%E3%83%88%EF%BC%9ARisolutoControllerBase)に定義されていたメソッドの一部が含まれています。これはViewを必要としないアプリケーションに配慮し、構成を変更したためです。

トレイト中に定義されているメソッドを下記に列挙します。なお、下記の情報は必要に応じてオーバライドする場合やカスタマイズする際の参考情報として提供されているものです。

## 解説

## ユーザアプリケーションで使用可能なメソッド

***

### RisolutoView()

#### 概要

ユーザアプリケーションで使用するViewに関する処理をおこなう

#### 引数

1. アサインする値が格納された連想配列、省略可
1. モード（view：Webブラウザに表示（デフォルト）、fetch：表示内容を取得）、省略可

#### 戻り値

モードがviewの時は常にtrue、モードがfetchの時は取得結果（取得できなかったときはfalse）

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            $this->RisolutoView();
        }
    }
````

***

### InitTemplate()

#### 概要

テンプレートエンジンを初期化する

このメソッドはRisolutoView()メソッドにより適切な引数を付与した状態で呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

#### 引数

1. テンプレートが格納されたディレクトリのパス

#### 戻り値

テンプレートエンジンのオブジェクト

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            $obj = $this->InitTemplate('/path/to/dir/');
            $this->AssignTemplate($obj, array('key' => 'value'));
            $this->DispTemplate($obj, 'foobar.tpl');
        }
    }
````

***

### AssignTemplate()

#### 概要

テンプレートに値をアサインする

このメソッドはRisolutoView()メソッドにより適切な引数を付与した状態で呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

#### 引数

1. テンプレートエンジンのオブジェクト（InitTemplate()の戻り値）
1. アサインする値が格納された連想配列

#### 戻り値

常にtrue

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            $obj = $this->InitTemplate('/path/to/dir/');
            $this->AssignTemplate($obj, array('key' => 'value'));
            $this->DispTemplate($obj, 'foobar.tpl');
        }
    }
````

***

### DispTemplate()

#### 概要

このメソッドはRisolutoView()メソッドにより適切な引数を付与した状態で呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

#### 引数

1. テンプレートエンジンのオブジェクト（InitTemplate()の戻り値）
1. テンプレートファイル名
1. モード（view：Webブラウザに表示（デフォルト）、fetch：表示内容を取得）

#### 戻り値

モードがviewの時は常にtrue、モードがfetchの時は取得結果（取得できなかったときはfalse）

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            $obj = $this->InitTemplate('/path/to/dir/');
            $this->AssignTemplate($obj, array('key' => 'value'));
            $this->DispTemplate($obj, 'foobar.tpl');
        }
    }
````

***

### GetDefaultHeader()

#### 概要

HTMLの<head>タグ内で使用する情報を取得する

Risolutoに同梱されているヘッダ（header.tpl）内で使用するためのもので、RisolutoView()メソッドおよびAssignTemplate()メソッドの引数として使用することを想定したものです。

ユーザアプリケーションでこのメソッドにより得られる値を使用することは、多くの場合不適切です。ユーザアプリケーションにて使用する場合は、下記のいずれかの方法にて適切な値が得られるよう調整する必要があります。

1. GetDefaultHeader()メソッドを使用せず他の方法で値をセットする（ヘッダを含むテンプレートに直接書いたり、RisolutoView()メソッドやAssignTemplate()メソッドの引数として使う連想配列を自前で生成する）
1. GetDefaultHeader()メソッドにて取得した値をReplaceHeader()メソッドを使用してひとつずつ置き換える
1. ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeader*()メソッドをオーバーライドする
1. RisolutoControllerBaseなどの基底クラスにて「GetUserHeader〜()」メソッドを作成し、そのメソッドにて適切な値をセットする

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
* 'mobile'

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeader());
        }
    }
````

***

### ReplaceHeader()

#### 概要

GetDefaultHeader()などによって生成されたHTMLの<head>タグ内で使用する情報の内容を置換する

#### 引数

1. GetDefaultHeader()などによって生成されたHTMLの<head>タグ内で使用する情報が含まれた配列
1. 置換対象となる項目のキー
1. セットする値

#### 戻り値

HTMLの<head>タグ内で使用する情報が格納された配列

GetDefaultHeader()などによって生成されたHTMLの<head>タグ内で使用する情報が含まれた配列が空だったり、置換対象となる項目のキーが存在しない場合はfalseを返します。

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            $header = $this->GetDefaultHeader();
            $header = $this->ReplaceHeader($header, 'robots', 'NOINDEX,NOFOLLOW');
        }
    }
````

***

### GetDefaultHeaderRobots()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderRobots()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderRobots()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(robots)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderRobots());
        }
    }
````

***

### GetDefaultHeaderDescription()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderDescription()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderDescription()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(Description)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderDescription());
        }
    }
````

***

### GetDefaultHeaderKeywords()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderKeywords()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderKeywords()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(Keywords)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderKeywords());
        }
    }
````

***

### GetDefaultHeaderAuthor()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderAuthor()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderAuthor()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(Author)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderAuthor());
        }
    }
````

***

### GetDefaultHeaderCss()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderCss()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderCss()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(Css)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderCss());
        }
    }
````

***

### GetDefaultHeaderJavaScript()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderJavaScript()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderJavaScript()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(JavaScript)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderJavaScript());
        }
    }
````

***

### GetDefaultHeaderFavicon()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderFavicon()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderFavicon()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(Favicon)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderFavicon());
        }
    }
````

***

### GetDefaultHeaderTitle()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderTitle()をオーバーライドするか、RisolutoControllerBaseなどの基底クラスに希望する戻り値を返す「GetUserHeaderTitle()」メソッドを作成することで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(title)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderTitle());
        }
    }
````

***

### GetDefaultHeaderMobile()

#### 概要

このメソッドはGetDefaultHeader()により呼び出されます。特別な理由がないかぎり、このメソッドをユーザアプリケーションから直接使用したりオーバーライドしないでください。

このメソッドの戻り値を変更したい場合は、ユーザアプリケーションのクラス（RisolutoControllerBaseなどの基底クラスは不可）にてGetDefaultHeaderMobile()をオーバーライドすることで可能となります。

#### 引数

引数はありません

#### 戻り値

HTMLの<head>タグ内で使用する情報(モバイル判定情報)

#### コード例

```` php
    class Foo {
        use \Risoluto\RisolutoViewTrait;

        public function play() {
            var_dump($this->GetDefaultHeaderMobile());
        }
    }
````

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)