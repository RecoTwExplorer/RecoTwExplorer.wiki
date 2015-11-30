RecoTw Explorer の開発にご興味をお持ちいただきありがとうございます。  
以下の 2 つの方法で RecoTw Explorer の開発を支援することができます。

## Issue を作成する
新機能の提案や改善要求等の開発者への連絡は [Issues](https://github.com/RecoTwExplorer/RecoTwExplorer/issues) にアクセスして issue を作成してください。問題点ならびにご提案は、出来るだけ簡潔、尚且つ具体的であることが好まれます。あなたの想いをぎっしり詰め込んでください！

## Pull request を送る
このソフトウェアのソースコードを修正してお送りいただくことで、その変更を反映させていただきます。以下の手順でこのリポジトリのコピーを作成、環境を構築し、コードを編集していただいた上で差分をプルリクエストとしてお送りください。

1. リポジトリを [フォーク](https://github.com/RecoTwExplorer/RecoTwExplorer/fork) する

1. リポジトリをローカルにクローンする
    ```sh
    git clone https://github.com/yourAccountName/RecoTwExplorer -b develop
    ```

1. 新しいブランチを作成してそれに切り替える
    ```sh
    git checkout -b hoge-issue
    ```

1. コードを編集し（`index.html`、`src`ディレクトリ以下または `gulpfile.ts`）、gulp を使用してビルドする
    ```sh
    npm install -g gulp
    npm install
    gulp full
    gulp serve #view on Browser, realtime reload!
    ```

1. 変更をコミットする
    ```sh
    git commit -m "commit message here"
    ```

1. リモートへプッシュする
    ```sh
    git push origin hoge-issue
    ```

1. [プルリクエスト](https://github.com/RecoTwExplorer/RecoTwExplorer/pulls) を **`develop`ブランチに対して** 作成する
