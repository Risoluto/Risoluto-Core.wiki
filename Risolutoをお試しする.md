[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# Risolutoをお試しする

Risolutoをお試しするにはLAMP環境を構築したりとなにかと大変です。そこでRisoluto Developersでは、VirtualBoxとVagrantを使って簡単にRisolutoをお試しすることのできる環境を用意しました。

最初にいくつかのソフトウェアをインストールする必要はありますが、誰でもお手軽にRisolutoの動作する環境を構築することができます。Risolutoの試用だけではなく、開発を行う方にも最適です。

## 事前準備

まずはお手持ちのPCに下記のソフトウェアをインストールしてください。

* [VirtualBox](https://www.virtualbox.org/)
* [Vagrant](https://www.vagrantup.com/)

Windows環境の方でコマンドラインでSSHが動作しない場合は、下記のソフトウェアなどをインストールしてください。これは必須ではありません。「vagrant ssh」などを使用したいという場合に検討してください。

* [Git for Windows](http://msysgit.github.io/)

インストールが終わったら、お手持ちのPCに空ディレクトリを作成します。ここでは「c:¥vagrant」（Windowsの場合）／「/vagrant」（MacやLinux等の場合）を作成したものと仮定します。異なる場合は読み替えてください。

空ディレクトリを作成したら、その中に下記のファイルをダウンロードして配置します。ファイル名は変更せず、両方のファイルを同じディレクトリ内に格納してください。

* [Vagrantfile](https://github.com/Risoluto/Risoluto-DevelopmentSupport/blob/master/Vagrant/Vagrantfile)
* [setup.sh](https://github.com/Risoluto/Risoluto-DevelopmentSupport/blob/master/Vagrant/setup.sh)

これで準備は整いました。

## お試し環境を起動する

Windowsならコマンドプロンプト（cmd.exe）、MacやLinuxならコンソールを開いてください。

開いたらキーボードから「cd c:¥vagrant」(Windowsの場合)／「cd /vagrant」とタイプしてください。先ほど作成した空ディレクトリの中に移動しているはずです。

移動したら、「vagrant up」とタイプしてください。コマンドプロンプト／コンソールにいろいろな情報が出力されていくのが確認できるはずです。少し時間がかかるので、コーヒーでも飲みながらゆっくりお待ちください。

ずらずらと出てくる表示が止まったら……環境構築は完了です。途中でGitHubから最新のRisolutoを取得し動作する様にセットアップします。タイミングによってはうまく動かないバージョンがお手元に降ってくるかもしれません。

## お試し環境を使う

この作業で起動するお試し環境にアクセスするのは簡単です。Vagrantの機能によって「192.168.56.10」のIPv4アドレスが設定されているので特別な作業は必要ありません。

お手元のPCでブラウザを起動し、「 http://192.168.56.10 」や「 https://192.168.56.10 」にアクセスしてみてください。RisolutoのTopページが見えるはずです。

ssh/scp/sftpなら「ssh root@192.168.56.10」か「vagrant ssh」をお試しください。もちろんPuttyやPoderosaなどのターミナルエミュレータを使っても構いません。rootユーザのパスワードは「root」に設定されています。

一通りお試ししたら、ホストOS側（「vagrant up」を実行した方）で「vagrant destroy」とタイプします。あなたがお試し環境に加えた変更はすべて消えてしまいますので、注意してください。また使いたくなったら「vagrant up」です。

## 困ったときは

これらはまだベータ版です。私たちの環境でうまくいくことは確認できていますが、あなたの環境ではうまく動かないかもしれませんし、カスタマイズが必要になるかもしれません。私たちが認識していないような問題があるかもしれません。

基本的にはVirtualBoxやVagrant、CentOS7やApache/PHP/xdebug/MariaDBについてのドキュメント等を参照することで解決するかもしれません。構成をカスタマイズしたい等の場合も同様です。

なにかお困りのことがありますか？自力ではどうしようもなくなった場合は、[Risoluto Developersにご連絡ください](https://github.com/Risoluto/Risoluto-Core/issues)。何らかのお力になれるかもしれません。

## 開発者の方へ

Risolutoの開発のためにこのページをご覧の方へ。

* Windows/Mac/Linuxなど、すべての環境でそこそこ動くように作っているはずですが、もしなにか問題がある場合は[Risoluto Developersにご連絡ください](https://github.com/Risoluto/Risoluto-Core/issues)
* 「Vagrantfile」と「setup.sh」は各自開発がしやすいように変更してください（配布物の構成が不適切だと思う場合は、[Risoluto Developersにご連絡ください](https://github.com/Risoluto/Risoluto-Core/issues)）
* 環境に関する問題を報告する場合は、配布物の標準構成にて再現することを確認してください（あなたのカスタマイズによって生じた問題ではないことを確認してください）
* ApacheやPHPのコンフィグは「/usr/local/apache2/conf」にあります
* xdebugのIDEキーは「risoluto_debug」で、ポートは「9000」です
* ドキュメントルートは「/var/www/public_html」です
* 「/root/setup_risoluto_by_hand.sh」はGitHubから最新のRisolutoを取得し、動作する様セットアップするシェルスクリプトです
* 「/root/cleaning_before_create_vagrant_box.sh」は元となるVirtualBoxで構成に変更を加えた際に使用するメンテナンス用シェルスクリプトです。通常は使用する必要はありません
* PhpStormでxdebugを使う場合は、[JetBrains社のサイトからブックマークレットを取得](https://www.jetbrains.com/phpstorm/marklets/)すると便利です（Start Debugのブックマークレットでデバッグできるはずです）
* Boxファイルは重要なパッチが出たタイミングやapache/phpのアップデートがあったとき、VirtualBoxのバージョンが上がったときなどをトリガーに定期的に行います（vagrant package --base risoluto-dev --output risoluto-dev_vX.Y.Z.box）

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)