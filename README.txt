OSATOU NEWS 公開用ファイル

中身
- index.html  サイト本体（1ファイル）
- logo.png    ロゴ画像
- news-〜.jpg/png  記事の写真（9枚）

GitHub Pagesで公開する手順
1. github.com で無料アカウントを作る
2. 新しいリポジトリを作る（Public）
3. index.html と、画像ファイル（logo.png と news-〜 の9枚）をアップロードする（Add file > Upload files）
4. Settings > Pages で、Branch を main / (root) にして Save
5. 数分後、https://ユーザー名.github.io/リポジトリ名/ で見られる

Cloudflare Pagesで公開する手順
1. cloudflare.com で無料アカウントを作る
2. Workers & Pages > Create > Pages > Upload assets
3. このフォルダの中身をドラッグして Deploy
4. ○○.pages.dev のアドレスで公開される

広告を載せるとき
index.html の中で「広告」と書かれた枠（class="ad"）に、広告サービスから渡されたタグを入れます。
