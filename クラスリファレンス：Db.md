[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# クラスリファレンス：Db

## 概要

Dbクラス（Db.php）は、URL操作に関するメソッドが格納されたクラスです。v2.1.0以降で使用可能です。

このクラスはPDO(PHP Data Objects)をラップしたものであるため、詳細については[PDOのドキュメント](http://php.net/manual/ja/book.pdo.php)を合わせて参照してください。

## クラス変数

Publicなクラス変数はありません。

## クラスメソッド

Publicなクラスメソッドは下記の通りです。

***

### Connect()

#### 概要

データベースに接続します

#### 引数

1. DB接続に必要となる情報を含んだ連想配列（driver/dbname/host/user/passの項目が必要、dsnという項目が存在する場合はdriver/dbname/hostは省略可能）
1. オプション情報を含んだ配列（PDO::Connectの第4引数に渡されます）、省略可

#### 戻り値

実行結果（true: 成功 / false: 失敗）

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

***

### DisConnect()

#### 概要

データベース接続を解除します

#### 引数

1. 持続的接続時に切断するか(true: 切断する / false: 切断しない（デフォルト）)

#### 戻り値

常にtrue

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // 接続を解除する
        $db->DisConnect();

***

### GetAttribute()

#### 概要

データベース接続に関する属性値を取得します

#### 引数

1. 取得対象となるアトリビュート（[PDO::ATTR_*](http://php.net/manual/ja/pdo.constants.php)から「PDO::ATTR_*」を除いたもの（'AUTOCOMMIT'、'PREFETCH'、'TIMEOUT'、'ERRMODE'、'SERVER_VERSION'、'CLIENT_VERSION'、'SERVER_INFO'、'CONNECTION_STATUS'、'CASE'、'DRIVER_NAME'、'ORACLE_NULLS'、'PERSISTENT'、'STATEMENT_CLASS'、'DEFAULT_FETCH_MODE'が指定可能）、または「ALL」）、省略可

#### 戻り値

属性値が格納された連想配列

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // 属性値を取得
　　　　 var_dump($db->GetAttribute());
        var_dump($db->GetAttribute('AUTOCOMMIT'));

        // 接続を解除する
        $db->DisConnect();

***

### SetAttribute()

#### 概要

データベース接続に関する属性値を設定します

#### 引数

1. 設定対象となるアトリビュート
1. 設定する値

#### 戻り値

true：正常終了／false:異常終了

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // 属性値を設定
        $db->GetAttribute('PDO::ATTR_AUTOCOMMIT', true);

        // 接続を解除する
        $db->DisConnect();

***

### BeginTransaction()

#### 概要

トランザクションを開始します

#### 引数

なし

#### 戻り値

true：正常終了／false:異常終了

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // トランザクションを開始
        $db->BeginTransaction();

        // 接続を解除する
        $db->DisConnect();

***

### InTransaction()

#### 概要

トランザクションが開始しているかを取得します

#### 引数

なし

#### 戻り値

true：トランザクションが開始している／false:トランザクションが開始していない

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // トランザクションが開始しているかをチェック
        var_dump($db->InTransaction());

        // トランザクションを開始
        $db->BeginTransaction();

        // トランザクションが開始しているかをチェック
        var_dump($db->InTransaction());

        // 接続を解除する
        $db->DisConnect();

***

### Commit()

#### 概要

トランザクションをコミットします

#### 引数

なし

#### 戻り値

true：正常終了／false:異常終了

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // トランザクションを開始
        $db->BeginTransaction();

        // トランザクションをコミット
        $db->Commit();

        // 接続を解除する
        $db->DisConnect();

***

### RollBack()

#### 概要

トランザクションをロールバックします

#### 引数

なし

#### 戻り値

true：正常終了／false:異常終了

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // トランザクションを開始
        $db->BeginTransaction();

        // トランザクションをロールバック
        $db->RollBack();

        // 接続を解除する
        $db->DisConnect();

***

### LastInsertId()

#### 概要

最後に挿入されたID値を取得します

#### 引数

1. 取得対象となるID値のカラム名

#### 戻り値

取得したID値

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // 最後に挿入されたID値を取得
        var_dump($db->LastInsertId());

        // 接続を解除する
        $db->DisConnect();

***

### Exec()

#### 概要

SQLを実行します

#### 引数

1. 実行するSQL

#### 戻り値

true:正常終了／false:異常終了

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // SQLを実行
        $db->exec('TRUNCATE risoluto_db_test;');

        // 接続を解除する
        $db->DisConnect();

***

### DoQuery()

#### 概要

SQLを実行します

#### 引数

1. 実行するSQL（"clear"が指定された場合はPDOStatementのインスタンスをクリア）
1. PDOStatement::bindParam()へ渡すバインドする値（array(id, value, type[, length])）、省略可
1. PDO::prepare()へ渡すオプション、省略可
1. PDOStatement::fetchAll()へ渡すオプション（[PDO::FETCH_**](http://php.net/manual/ja/pdo.constants.php)のいずれか）、省略可

#### 戻り値

SQLの実行結果／false:異常終了

#### コード例

        $db_conf = new Conf;
        $db_conf->Parse(RISOLUTO_CONF . 'risoluto_db.ini');

        // DBへ接続する
        $db = new Db;
        $db->Connect($db_conf->GetIni('DB'));

        // SQLを実行
        $db->DoQuery('SELECT id, column1, column2 FROM risoluto_db_test WHERE id = :id;', array('id' => ':id', 'value' => 1, 'type' => \PDO::PARAM_INT));

        // 接続を解除する
        $db->DisConnect();

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)