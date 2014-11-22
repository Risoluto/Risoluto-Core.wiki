[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# Risoluto開発環境の構築方法について

## はじめに

このドキュメントでは、Risolutoの開発環境を構築する方法についてまとめています。

## 動作確認用環境の準備

まず、[Risolutoをお試しする](https://github.com/Risoluto/Risoluto-Core/wiki/Risoluto%E3%82%92%E3%81%8A%E8%A9%A6%E3%81%97%E3%81%99%E3%82%8B)を参照して、Risolutoの動作環境を用意してください。

## Risolutoの開発

Risolutoの開発環境が整いましたので、自由にRisolutoの開発を行ってください。RisolutoのGitHubリポジトリへPushする際は、Risolutoの標準配布物以外のファイルが含まれないように注意してください。Risoluto Developersとしては、ソースのリポジトリと動作確認用の環境をはっきり分離することをオススメします。

Risoluto DevelopersではOSSライセンスによりPHPStormの使用許諾を受けており、コアメンバーにはライセンスを無償で提供してます。環境の構築に困ったら既存のメンバーにお声がけいただければサポートいたします。

## PHPUnitによるテストの実行

可能な限りテストを書き、GitHubにPushする前にPHPUnitによるユニットテストを実行しましょう。

```` bash
cd /path/to/dir/risoluto/lib/
sh ./phpunit_run.sh
````

で実行できます。

いくつか「Incomplete」なテストがあります。これらは現状どのようにテストを書けば良いか悩んでいる箇所ですので、スルーしてください（というか、だれかテストを書くかどう書けば良いかポインタだけでもください）。エラーが出ないことを確認すればOKです。

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)