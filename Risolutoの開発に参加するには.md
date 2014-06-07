[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# Risolutoの開発に参加するには

## はじめに

RisolutoならびにRisolutoの開発に興味を持っていただきありがとうございます。

このドキュメントは、Risolutoで私たちと一緒に開発をしようとお考えの方にとって必要な情報を提供するために作成されました。不明な点があったりRisolutoの開発への参加をしたいという場合は、何らかの方法でRisoluto Developerにご連絡ください。

ご連絡いただく際は下記の情報を記載していただくとスムーズです

* GitHubのアカウント
* AUTHORSファイルへ掲載を希望する内容
* 希望するメールアドレス（@より前の部分）
* Risolutoに関するご意見や参加するにあたって不安なことなど

通常は[AUTHORSファイル](https://github.com/Risoluto/Risoluto-Core/blob/master/AUTHORS)内のメールアドレス宛にご連絡いただくのが一番手っ取り早くはありますが、[GitHubのIssues](https://github.com/Risoluto/Risoluto-Core/issues)でも[Twitter](https://twitter.com/risoluto_dev)や[Facebook](https://www.facebook.com/pages/Risoluto/184154274969159)などでも構いません。

### Risolutoのプロジェクト

Risolutoには下記のプロジェクトが存在しています。現在は「Risoluto-Core」と「Risoluto-Artwork」のみがアクティブですが、これらが落ち着いたら、他のプロジェクトにも着手する予定です。

* [Risoluto-Core](https://github.com/Risoluto/Risoluto-Core)：Risolutoのメインコンポーネントの開発プロジェクト
* [Risoluto-Artwork](https://github.com/Risoluto/Risoluto-Artwork)：Risolutoに関連するアートワーク関連のプロジェクト
* [Risoluto-Admin](https://github.com/Risoluto/Risoluto-Admin)：Risoutoにおける管理機能の開発プロジェクト
* [Risoluto-SimpleNews](https://github.com/Risoluto/Risoluto-SimpleNews)：Risolutoにおけるニュースモジュールの開発プロジェクト
* [Risouto-SimpleBlog](https://github.com/Risoluto/Risoluto-SimpleBlog)：Risolutoにおけるブログモジュールの開発プロジェクト

### Risolutoの開発体制

#### コアメンバー

コアメンバーは、Risolutoおよびその関連プロジェクトで継続して活動いただける方の総称です。「Risoluto Developer」という名義が指し示すのは、このコアメンバーです。

最低でも1年程度は継続して活動していただけることと、PHPやSmartyなどのRisolutoで使用している技術について知識をお持ちの方（あるいは今後知識を習得するだけの意欲をお持ちの方）が条件です。なお、アートワークや翻訳など、プログラミング以外の分野については、各自の専門性を生かせる要素があればコアメンバーとしてお迎えしております。

コアメンバーについては、

* 担当するタスクのアサイン（特に希望がない／何からやればよいか分からない場合など）
* PhpStorm/WebStormの提供（OSSライセンスに基づく、設定ファイルも提供）
* risoluto.orgドメインでのメールアドレス提供
* 簡易的な開発環境の提供

などのサポートを提供します。このほかにもお困りのことがあれば、できる限り／分かる範囲でサポートさせていただきます。……というより、私たちも分からないことや困ったことがあるので、お互いに助け合いましょう。

#### コントリビューター

コントリビュータは、Risolutoおよびその関連プロジェクトにスポットでお力添えいただける方の総称です。基本はPull Requestをいただいた方や、何らかの方法でRisolutoやその関連プロジェクトについてなんらかのご指摘いただいた方をそのようにお呼びすることにします。

継続しての活動は難しいが、ちょっとだけ参加したいという場合は是非コントリビュータとしてご参加ください。なお、基本的にはRisolutoやその関連プロジェクトにて何らかのご貢献いただいた場合は、AUTHORSファイルにお名前を記載させていただきます。希望される書式がある場合や掲載を希望されない場合は、その旨ご連絡ください。

### Risolutoの開発ポリシー

Risolutoは「できるときに、できることを、できるだけ」をモットーに開発しています。もちろんRisolutoとしての目標はありますが、無理はせず自分のペースで開発に参加いただければと考えております。

また、特に高度な技術力が必要というわけではなく、各自の得意な分野を最大限活用していただければと思っております。例えば、ダメなコードがあれば、他のメンバーがコードをみて修正を提案すればよい……といったノリです。

打ち合わせが必要な場合は、基本的にGitHubのIssuesでおこなっています。気になる点があれば、Issuesに登録し、それについて開発メンバーがコメントして方針を決めていく……という感じなので、必要な情報の9割はGitHubにまとめる感じでしょうか。

Issues関連やコミットメッセージ関連などは、日本語でもOKです。今後日本国外のメンバーが増えたら別として、現状は開発メンバーは日本人しかいません。英語が苦手だからという場合でも、お気軽に参加いただけるかと思います。

Risolutoでは、1ヶ月に1度のペースでリリースできればと考えています。もちろんリリースできない月もあるかもしれませんが、Issuesにアップされた課題の中から次回のリリースに含むものを決め、それを各自のペースで達成するような流れです。

### 募集中のメンバー

Risolutoでは現在下記のスキルを持つ方をお待ちしています。ちょっと堅苦しい感じで書いてますが、今現在Risolutoの開発でやっているのが下記のようなタスクになります……ということで。

下記に記載のない分野でも、Risolutoで生かせるスキルがあれば「こんなスキルがあるんだけどどう？」とお申し出いただければ嬉しいです。

#### PHPエンジニア(Developer)

【作業内容】

* RisolutoおよびRisoluto関連プロジェクトでの開発

【必須スキル】

* PHPについての知識（特にPHP5.5系）

【あると望ましいスキル】

* Smarty 3についての知識
* Composerについての知識
* DBに関する知識

#### フロントエンジニア(Developer)

【作業内容】

* Risolutoのテンプレートファイル関連の作業（マークアップ等コーディング）

【必須スキル】

* HTML/CSS/JavaScriptについての知識

【あると望ましいスキル】

* HTML5についての知識
* CSS3についての知識
* jQuery/jQuery Mobile/jQuery UIについての知識
* UI/UXについての知識
* デザインについての知識

#### サーバエンジニア（Server Administrator）

【作業内容】

* RisolutoのWebサーバやメール／メーリングリストサーバ等の構築・運用

【必須スキル】

* GNU/Linuxについての知識

【あると望ましいスキル】

* Apache等のWebサーバについての知識
* Postfixやdovecot等のメールサーバについての知識
* Mailman等のメーリングリストサーバについての知識

#### テストエンジニア（Tester）

【作業内容】

* Risolutoに関するテスト関連全般

【必須スキル】

* テストについての知識（TDDなど）
* PHPについての知識（特にPHP5.5系）

【あると望ましいスキル】

* PHPUnitについての知識

#### 翻訳者（Translator）

【作業内容】

* Risolutoに関するテキストの翻訳（日本語から外国語、外国語から日本語）

【必須スキル】

* 翻訳先の言語についての知識

【あると望ましいスキル】

* プログラミングについての知識（特にPHP）

#### デザイナ(Designer)

【作業内容】

* Risolutoのテンプレートファイル関連の作業（テンプレートデザイン）

【必須スキル】

* HTML/CSS/JavaScriptについての知識

【あると望ましいスキル】

* HTML5についての知識
* CSS3についての知識
* jQuery/jQuery Mobile/jQuery UIについての知識
* UI/UXについての知識
* デザインについての知識

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)