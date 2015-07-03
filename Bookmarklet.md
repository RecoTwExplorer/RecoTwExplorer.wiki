RecoTw への登録用ブックマークレットを利用することで、Twitter のページで実行するか、または TweetDeck でツイート詳細を表示させてから、登録が可能です。

1. 現在表示されているページをブックマークに登録します。

1. 登録したブックマークを編集し、URL を次のものに変更します。

```
javascript:(function(){var e;window.open("https://recotw.chitoku.jp/register.html?id="+(((location.href.match(/^https?:\/\/(?:twitter\.com|(?:\w+\.)?favstar\.fm\/users)\/(?:#!\/)?[a-zA-Z0-9_]+\/status(?:es)?\/(\d+)/)||["",""])[1])||((e=document.querySelector(".tweet-detail-wrapper .stream-item"))?e.dataset.key:"")),"RecoTw_register","width=750,height=375,resizable=yes,menubar=no,status=no")}());
```

URL が変更できたらあとは Twitter でツイートを表示させ、登録したブックマークレットをクリックするだけです！！

![プレビュー](https://pbs.twimg.com/media/CGzJvL8VIAAzZOk.png:orig)