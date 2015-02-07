RecoTw Explorer
===============

[![Build Status](https://travis-ci.org/RecoTwExplorer/RecoTwExplorer.svg?branch=master)](https://travis-ci.org/RecoTwExplorer/RecoTwExplorer)

![](https://github.com/RecoTwExplorer/RecoTwExplorer/raw/master/images/icon-192.png)

RecoTw Explorer は、[@G2U](https://twitter.com/G2U) 氏作成の黒歴史ツイート記録サービス RecoTw の閲覧/登録用の Web アプリケーションです。 RecoTw に登録されているすべての情報について作者（ちとく − [@java_shit](https://twitter.com/java_shit)）は一切関知しません。詳しくはサービスの運営元へお問い合わせください。 また、このアプリケーションを使用することによって発生した損害に対して作者は一切の責任を負いかねます。

**このWikiは自由に編集出来ます。**(***重要***)


### How to contribute

#### Issueを立てよう
*RecoTw Explorer*の問題を見つけましたか？それとも新機能の提案や改善要求など、開発者に伝えたいことがあるかもしれません。  
(GitHubアカウントを所持していない場合はまず取得し、)[ここ](https://github.com/RecoTwExplorer/RecoTwExplorer/issues)から新しいissueを立てましょう。問題点(あるいは提案)は、出来るだけ簡潔、尚且つ具体的であることが好まれます。あなたの想いをぎっしり詰め込んでください！

### Create pull request!
もしあなたが問題を発見し改善版を用意した(できる)のであれば、私達は歓迎しそのコードを受け入れるでしょう。(全てとは言ってない)  
リポジトリをクローンしてPRを送る例を次に示します。

1. まずはリポジトリを[Fork](https://github.com/RecoTwExplorer/RecoTwExplorer/fork)
1. Clone your Repository

    ```sh
    git clone https://github.com/yourAccountName/RecoTeExplorer -b develop
    ```

1. checkout branch

    ```sh
    git checkout -b hoge-issue
    ```

1. Edit codes(`index.html`,under `src` or gulptasks ) and build with gulp

    ```sh
    npm install -g gulp
    npm install
    gulp
    gulp serve #view on Browser, realtime reload!
    ```

1. Commit changes

    ```sh
    git commit -m "commit message here"
    ```

1. Push to your repo.

    ```sh
    git push origin hoge-issue
    ```

1. And create pull request [here](https://github.com/RecoTwExplorer/RecoTwExplorer/pulls) (Base:develop/Head Your-Branch)

また、hubコマンドを利用している場合はコマンドで操作が快適です。

```sh
# clone
hub clone RecoTwExplorer/RecoTwExplorer
#fork
hub fork
#send Pull-request
hub pull-request -b develop
```

hubについては[hub · the command-line wrapper for git](https://hub.github.com/)参照。　　

### build spec
Node.js0.10系でのみビルド確認。0.11/iojsは現状`gulp-sass`とかが未対応なのでnode0.10系を用意してね。
依存パッケージはpackages.json参照。

### リリース履歴
過去の黒歴史もちのアーカイブは[Releases](https://github.com/RecoTwExplorer/RecoTwExplorer/releases)参照

### RecoTwSlack
このアプリケーションやRecoTwにおいてSlackによるチャットを用意しています。[≫RecoTwSlack](https://recotw.slack.com/)  
仕様上現在は招待制を取っていますが、誰でも参加できるので興味がある方は@chitoku-k(Twitter: [@java_shit](https://twitter.com/java_shit))まで連絡してくださいっ！
 
