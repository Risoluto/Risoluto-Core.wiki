[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)

***

# Risolutoのリリース手順

RisolutoではGitHubの機能を使ってリリースファイルを作成しています。このページではRisolutoのリリース手順についてまとめています。

1. リリース日を定め、それに向けて開発を進める（テストコードの整備やドキュメントの整備も合わせて行うこと）
1. リリース1週間前にフリーズを宣言する（以降、原則としてバグフィックス以外の修正は行わない）
1. リリース日になったら問題が無いことを確認し、最新のコミットに対しローカルでタグを付ける（ex. git tag vX.Y.Z）
1. Risolutoのオフィシャルサイトに反映して問題が無いことを再確認する（反映自体はgit pullでOK、conflict発生時は手動対応）
1. タグをリモートにプッシュする（ex. git push --tags origin）
1. [GitHubのreleasesページ](https://github.com/Risoluto/Risoluto-Core/releases)を開き、「Draft a new release」ボタンをクリック
1. 「tag version」のところでリリース対象のタグを指定、「Relese title」は「Risoluto-Core vX.Y.Z」、「Describe this release」のところはリリースの概要を書く
1. 「Publish release」ボタンをクリック
1. リリースが作成されることを確認する
1. [Facebookページ](https://www.facebook.com/pages/Risoluto/184154274969159)と[Twitter](https://twitter.com/risoluto_dev)にて告知を行う

***

[戻る](https://github.com/Risoluto/Risoluto-Core/wiki)