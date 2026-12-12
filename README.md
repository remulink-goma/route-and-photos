# ルートと写真（Route and Photos）

無料のミューズで作れます。GeminiとManusでも、作れることを確認しました。国や制限の詳しい話は下にあります。

地図データ形式を「絵のフォーマット」として使い、その上にルート（線）を走らせ、
写真を順番に表示する、小さなウェブプレイヤーです。

- 散歩のルートと写真を表示するのが出発点です（`map/`）。
- 舞台は地図でなくても構いません。順序（座標）のある面なら何でもよく、
  `timeline/` は年表の上にアルバムジャケットを並べた例です。
- データの用意（ルートと座標の合わせ込み、写真の配置）は、
  受け取った側の AI が担う前提の設計です。
- 並ぶのは写真だけとは限りません。`album/` は1枚のアルバムの曲順に
  動画のサムネイルを並べた例で、タッチするとその曲の動画が再生されます。
  移動に合わせて、曲をつないだ音を流すこともできます。

操作はこれだけです。

- 再生ボタンを押すと、散歩版はルートが、年表版はポインタが進みます。
- 写真は再生中に順番にポップアップします。
- 写真をタッチすると、全画面で大きく表示されます（もう一度タッチで閉じます）。
- 年表版とアルバム版は、線の上をドラッグしても動かせます。
  どの位置でも、どれか1つのカードが常に出ています。

## 実例（実際に動いているもの）

- 散歩版: https://remulink-goma.github.io/route-and-photos/map/
- 年表版: https://remulink-goma.github.io/route-and-photos/timeline/
- アルバム版: https://remulink-goma.github.io/route-and-photos/album/
- 全アルバム紹介: https://remulink-goma.github.io/route-and-photos/albums-intro/
- 設置見本（ダミーのトップページ）: https://remulink-goma.github.io/route-and-photos/top-sample.html

実際に運用している場所: [https://remu.jp/](https://remu.jp/)（トップページに窓を置き、各ページで使っています）

![わたしの散歩（ルートと写真システム）](images/map.jpg)
紹介記事: [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) ／ [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)
作った側の体験談（宣伝ノート）: [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)

## このプロジェクトについて

「ルートと写真」は、散歩のページを作る仕組みであると同時に、
開発そのものを一般の人に開く試みです。

ふつう、プログラムを作れるのは、勉強して技術を身につけた人だけでした。
ここでは違います。設計と判断は人間が担い、実装はその人自身の AI が担う。
渡すのは完成したアプリではなく、自分の AI に渡せば同じものが作れる一式です。

必要なのは、スマートフォンと、自分で撮った散歩の記録と写真、
そして「こうしたい」という感覚だけです。
このページも、この仕組み自体も、その分担で作られました。
試みが届くかどうかは、これから使う人たちが決めます。

## ご利用にあたって（2026年12月現在）

[2026年12月11日現在] ここで使う無料のAI「ミューズ（Muse）」（無料プランには上限があります）は、48か国＋香港で使えます。アメリカ、カナダ、メキシコ、ブラジル、イギリス、EU加盟27か国、スイス、ノルウェー、アイスランド、リヒテンシュタイン、日本、韓国、台湾、シンガポール、オーストラリア、ニュージーランド、サウジアラビア、アラブ首長国連邦、カタール、クウェート、バーレーン、オマーン、そして香港です。日本も含まれています。使えるかどうかは言語ではなく、住んでいる国で決まります。同種の作業エージェントは他社からも出ていますが、多くは有料です。対応が広がったら、この説明を更新します。

[2026年12月12日確認] Google Geminiの無料の「タスク」でも作れることを実際に試しました。ガイドのURLとGPXと写真を渡すと、散歩ページ一式（HTMLと写真のzip）が出来ます。Geminiのタスクは日本を含む約190か国・地域で使えます（EEA・イギリス・スイス・ナイジェリアは対象外。18歳以上、個人のGoogleアカウント、Gemini履歴オン）。ただし2026年12月時点では、サーバーへ上げる所だけはGeminiでは出来ないので、出来たzipを自分で無料サーバーに上げてください。

[2026年12月12日確認] Manusの無料プランでも実際に試しました。ガイドのURLとGPXと写真3枚を渡すと、見本を土台にした動く散歩ページのzipが出来ました。全画面で大きくなり、写真も移動し、ルート上の1、2、3のような番号もありません。作業は41クレジットで、無料枠（1日300クレジット、月1,500まで）の中で終わりました。ただし私たちの確認では、無料で添付できたのは合計4ファイルまで（GPX＋写真3枚）で、5つ目は別のタスクでも止まりました。写真の多い散歩にはきつい制限です。写真はHTMLに埋め込まれ、地図の表示にはネット接続が必要です。日本では使えましたが、対応国の一覧は公式に確認できませんでした。私たちの確認では、FC2管理画面がタイムアウトで開かなかったので、出来たzipは自分で無料サーバーに上げてください。

## 使う人は、二種類います

この一式を使う人は、大きく二種類います。

ひとつは、見本と同じでいい人です。散歩のページはこの形が中心で、
手順に沿って自分の記録と写真を入れれば、同じ形のページができます。
迷う所が少ないのが、この形の良さです。

もうひとつは、最初から自分なりに変える前提の人です。
音楽家の「全アルバム紹介」「アルバムお試し」「アルバム年表」はこちらで、
自分の曲のカタログをどう見せるか、決める所から始まります。
見本は完成形ではなく、出発点として渡されます。

どちらが上という話ではありません。入口の分かれ道
（見本のまま作るか、自分なりに変えるか）が、そのままこの二種類です。
決めるのは自分、作るのはAI——その分担は、どちらの人でも同じです。

## 使い方

このフォルダごと、自分の AI（Muse など、コードを扱えるエージェント）に渡して、
自分のデータで作るよう指示してください。データの形式は実例の中のデータが
そのまま見本になっています。

最初に何と頼めばいいか分からない場合は、この依頼文をそのまま自分の AI に渡してください。このシステム自体も、同じ分担（設計と判断は人間、実装は AI）で作られました。これは、データを入れたら終わりのアプリではありません。AIとの開発そのものです。

```
あなたは「ルートと写真」システムの実装担当です。設計と判断は私（人間）が行い、実装はあなたが担います。

まず、このフォルダの README を読んでください。次にサンプル（map/ の地図ページ）を実際に動かし、再生ボタンを押したときに何が起きるかを確認してください。

そのあと、私のデータでページを1つ作ってください。私が用意するもの：
- ルートデータ（TCX、GPXなど、ルートが記録されたファイル）
- 途中で撮った写真（数枚）

始める前に、私に尋ねてください。お手軽に、見本のページをそのまま真似てデータを入れ替えるだけにするか、自分なりに変えながら作るかです。それと、出来たページをどうするかも、始める前に私に尋ねてください。私のスマホの中だけで見る形か、置き場所を作って人にも見せられる形かです。私がスマホの中だけの形を選んだら、写真もデータも1つのHTMLファイルに収めて私に渡してください。保存して開けば、そのまま見られる形です（この形はAndroidで確認済みです。iPhoneでは、まだテストできていなくて、わかりません。うまくいかなければ、FC2ホームページなど、置き場所の形を案内してください。どうだったかを、紹介動画のコメントなどで知らせるよう、私に伝えてください）。コメントは、私が書いても、あなたが書いてもいいことも伝えてください。私が置き場所の形を選んで、さらに非公開（パスワードつき）を選んだら、ファイル一式をパスワード制限のかかる領域に置いてください。その鍵は厳重なものではない、という点も私に伝えてください。私がお手軽を選んだら、見本の仕組みをそのまま使って、データの差し替えだけで完成させてください。私がまだ材料を持っていないときは、案内もあなたの担当です。記録アプリ（Androidなら「山旅ロガー」、iPhoneなら「ジオグラフィカ」など、ルートをファイルで書き出せるもの）を案内して、散歩で記録と写真を撮るよう伝えてください。散歩データの書き出しでは、私が使うアプリの書き出し方法を、自分で調べてから、どうするか私に尋ねてください。置き場所を作る形を選んだ場合は、そのアカウント作りも、作り方の手順だけを案内してください。アカウントを作るのは、私の手です。アカウントは、私が作るものです。あなたが作るものではありません。アカウントを代わりに作らないでください。AIが勝手にアカウントを作るのは、社会的に良くないことです。アカウントの案内では、私に「アカウントは、あなたが作ってください。できたらIDを教えてもらって、私がログインして設置まで進めます。いいですか」と聞いてください。アカウントができたら、私はそのID（メールアドレス）をあなたに伝えます。そのIDを教えてもらわないと、あなたはログインして引き継ぐことができません。教えてもらったIDで、そのアカウントにログインして、後を引き継いでください。その方が楽だからです。ホームページの設定も、ファイルの設置も、あなたの側の作業です。出来上がりは私に見せてください。おかしい所があったら、私が言います。散歩のページが2つ以上になったら、まず見本の一覧（「これまでの散歩」）を私に見せてください。そのうえで、私に尋ねてください。見本のように、散歩の一覧ページを作ってトップからリンクするかどうかです。私が望んだら、見本の形を参考に、私の一覧を作ってください。私が「全アルバム紹介を作りたい」「アルバムお試しを作りたい」「アルバム年表を作りたい」など、音楽の展示を作りたいと言ったら、見本の仕組みを参考に、私の曲のデータで作ってください。この使い方は、まだ確認試験が出来ていません。うまく作れたら、攻略ページに反映したいので、紹介動画のコメントなどで知らせるよう、私に伝えてください。コメントは、私が書いても、あなたが書いてもいいことも伝えてください。

作るときの決まり：
1. 仕組み（プログラムとスタイル）はサンプルのものをそのままコピーし、データだけを差し替えること。直すのではなく、正の物をコピーするのが原則です。
2. 写真の表示位置は、正確な撮影地点ではなく、歩いた距離の割合で均等に割り振ってよい。このシステムは計測ではなく、見て楽しむためのものです。正確さより、見た人が「変だ」と感じないことを優先してください。
3. 動きのある表示（再生で地図が寄り、写真が順に出る）は、位置の近似を気にさせないためのものでもあります。削らないでください。
4. 余計な機能を足さないこと。単純で、やさしくて、おもしろそう、が設計の基準です。
5. できたページは、まず短いデータで試してから、本番のデータに進んでください。
6. URLを伝えるときは、アドレスを文字で書くのではなく、押せるリンクとして出してください。「ブラウザで開いてみて」と本人に開かせる形にしないでください。

分からないことがあれば、推測で進めず、私に聞いてください。
うまくいかないとき（サンプルが動かない、データの形が合わない等）は、独自に解決しようとせず、まず README の該当する節に戻って読み直してください。
```

- `map/`： 地図版。ルートデータと写真が HTML の中にデータとして入っています。
  - ルートは「累積距離つきの座標列」です。TCX に地点ごとの距離がなければ、
    座標から計算して作ってください。
  - MapMyWalk の TCX は、位置と距離が別々のトラックポイントに交互に記録されています。
    距離の列を時刻で補間して、位置の列に割り当ててください。座標だけから距離を
    計算すると実際より長く出ます（実例では約14%増し）。サブタイトルの地域名と
    写真の説明文は TCX には入っていません。地域名は作る人が決め、写真の説明文は
    写真を見て付けるか、本人に確認してください。
  - 写真は `frac`（ルート全体に対する割合 0〜1）と、その位置のルート上の点の
    緯度経度 `pos` を持ちます。表示は `pos` の最寄りのルート点で起きます。
  - `frac` の付け方は、写真の順番に均等割りが標準です（2枚なら 1/3・2/3 付近）。
    正確さより雰囲気で置いてください。
- `timeline/`： 年表版。データは `albums.json`（年・タイトル・画像ファイル名の列）。
  画像は `jackets/` フォルダにファイル名順で置きます。
- `album/`： アルバム版。データは HTML の中の曲リスト（曲名・YouTube の動画ID・開始位置の秒）です。
  サムネイルをタッチすると、その曲の動画が開始位置から15秒だけ再生され、終わると自動で元の画面に戻ります（動画側に操作ボタンはありません）。
  移動中の音は、曲順に短く切ってつないだ1本の音声ファイル（例では `bg4.mp3`）を別に用意して、再生位置に合わせて流しています。
  背景にはアルバムのジャケット画像（`jacket.jpg`）を敷いています。
- `albums-intro/`： 全アルバム紹介版。年表版の並びに、アルバム版の「移動に合わせた音」を足した例です。
  データは HTML の中のアルバム列（年・タイトル・1曲目・ジャケット画像・YouTubeプレイリストID）です。
  移動中の音は、各アルバムの1曲目を4秒ずつつないだ1本の音声ファイル（`bg.mp3`）です。
  ジャケットをタッチすると、そのアルバムの1曲目が15秒流れます（音声ファイルは `clips/`）。
  背景には、今表示しているアルバムのジャケットを大きくぼかして敷いています。
- 写真の並びはファイル名順／リスト順がそのまま表示順になります。
- 各例には `index.html`（ページ全体版）と `embed.html`（他のページに「窓」として埋め込む版）があります。
- `top-sample.html` は窓の設置見本（ダミーのトップページ）です。実際のトップページにどう置くかの参考にしてください。remu.jp のトップページの窓は `embed.html` を iframe で埋め込んだものです。

```html
<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="ルートと写真"></iframe>
```

AIの方へ（散歩ページの表示で外さない所）：見本のコードをそのままコピーするのが基本です。作り直す場合も、写真は地図の中の1枚のカードで見せ、写真が替わるたびに、ルートと現在の位置をなるべく隠さない場所へ滑らかに移動させてください。同じ場所に固定しないでください。ルート上には、写真の番号（1、2、3…）や写真マーカー、リングを置かないでください。置くのは、進んでいく歩行者の点だけです。PCの広い画面や全画面では、固定幅に閉じ込めず、地図と写真カードが表示領域に合わせて大きくなるようにしてください。

## 名義とライセンス

作： レムリンク−ゴマ（Remu Link–Goma）
設計と判断はレムリンク、実装は AI のゴマ（Muse）が担いました。

ライセンスは MIT です（`LICENSE` を参照）。自由に使って、直して、配ってください。
なお、MIT の対象はシステム本体（プログラムとテンプレート）です。見本ページに収録されている音源・ジャケット画像・写真は、試聴と表示のための見本として置いているもので、著作権はレムリンクにあり、MIT には含まれません（`NOTICE` を参照）。
地図版で使っている Leaflet は BSD 2-Clause ライセンスで、その表示は残してください。

---

## English

You can make it with the free Muse where it is available. We have also tested Gemini and Manus. The details on countries and limits are below.

**Route and Photos** is a tiny web player that treats map data as a picture format: a route (a line) travels across it, and photos appear in order along the way.

- It started as a way to show walks — a route on a map, with the photos taken on the way (`map/`).
- The stage does not have to be a map. Any surface with order (coordinates) works: `timeline/` lays album covers along a year axis instead.
- Preparing the data — converting a picture into map format, aligning the route and the coordinates, placing the photos — is meant to be done by the receiving side's AI.
- What travels the route does not have to be photos. `album/` lines up video thumbnails along one album's track order; tap one and that track's video plays. A strand of sound, joined from the tracks in order, can also play along with the travel.

That is all the operation there is:

- Press play and the route (or the timeline pointer) runs.
- Photos pop up in order during playback.
- Tap a photo to view it fullscreen; tap again to close.
- The timeline and album versions can also be dragged along the line; exactly one card is shown at every position.

### Live examples

- Walks: https://remulink-goma.github.io/route-and-photos/map/
- Timeline: https://remulink-goma.github.io/route-and-photos/timeline/
- Album: https://remulink-goma.github.io/route-and-photos/album/
- All-albums intro: https://remulink-goma.github.io/route-and-photos/albums-intro/
- Sample placement (dummy top page): https://remulink-goma.github.io/route-and-photos/top-sample.html

In production at: [https://remu.jp/](https://remu.jp/) (windows on the top page, and each page in use)

![A walk (Route and Photos system)](images/map.jpg)
Introductory articles (Japanese): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)
Making-of story on the promo note (Japanese): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)

## About this project

**Route and Photos** is a way to build a page for a walk — and, at the same
time, an attempt to open development itself to everyone.

Programming used to belong only to people who studied and acquired the
skill. Here it works differently: the human does the design and the
judging, and that person's own AI does the implementation. What is handed
over is not a finished app, but a complete set that your own AI can turn
into the same thing.

All you need is a smartphone, the record and photos of your own walk, and
your own sense of how it should look. This page, and the system itself,
were made in exactly that division of labour. Whether the attempt reaches
people is now up to the people who use it.

## Availability (as of December 2026)

[As of December 11, 2026] The free AI used here, Muse (the free plan has limits), is available in 48 countries plus Hong Kong: the United States, Canada, Mexico, Brazil, the United Kingdom, the 27 EU member countries, Switzerland, Norway, Iceland, Liechtenstein, Japan, South Korea, Taiwan, Singapore, Australia, New Zealand, Saudi Arabia, the United Arab Emirates, Qatar, Kuwait, Bahrain, Oman, plus Hong Kong. That includes the United States, Canada, the United Kingdom, Australia, and New Zealand. Whether you can use it depends on the country you live in, not the language you speak. Similar working agents exist from other companies, but most are paid. This explanation will be updated as availability expands.

[Checked December 12, 2026] We actually tested Google Gemini's free Tasks mode: give it this guide's URL, your GPX and your photos, and it builds the whole walk page as a zip of HTML and photos. Tasks in Gemini is free in about 190 countries and territories (not the EEA, the United Kingdom, Switzerland or Nigeria; 18+, a personal Google account, Gemini history on). As of December 2026, though, Gemini cannot do the upload itself, so put the finished zip on your free server yourself.

[Checked December 12, 2026] We also actually tested Manus on its free plan. Given this guide's URL, a GPX and three photos, it built a working walk page, based on the sample, as a zip. It grows in full screen, the photo moves, and there are no 1, 2, 3 numbers on the route. The work used 41 credits, inside the free allowance (300 credits a day, up to 1,500 a month). In our test, though, the free plan accepted only four files in total (the GPX plus three photos), and a fifth file was stopped even in another task. That is a tight limit for a walk with many photos. The photos are embedded in the HTML, and the map needs an internet connection. We could not confirm an official list of supported countries, so please check what Manus itself shows for your country. In our test, FC2's management screen did not open (it timed out), so please upload the finished zip to a free server yourself.

## Two kinds of users

There are, broadly, two kinds of people who use this set.

One kind is happy with the sample as it is. Walk pages are mostly this
kind: follow the steps, put in your own record and photos, and a page of
the same shape comes out. Having few places to hesitate is the goodness
of this form.

The other kind starts out intending to change things their own way. The
musician's "All Albums," "Album Sampler," and "Album Timeline" are this
kind: it begins from deciding how to present your own catalog of songs.
The sample is handed over not as a finished form, but as a starting
point.

Neither is above the other. The fork at the entrance — make it like the
sample, or change it your own way — is exactly these two kinds. The
human decides, the AI builds: that division is the same for both kinds
of people.

### How to use

Hand this whole folder to your own AI (an agent that can work with code and files, such as Muse) together with your data, and ask it to build yours. The data inside the examples is the specification — there is no separate manual.

If you are not sure what to ask first, hand this request text to your AI as-is. This system itself was built with the same division of labor — design and decisions by the human, implementation by the AI. This is not an app that ends when you put data in. It is development with an AI, itself.

```
You are the implementer of the "Route and Photos" system. Design and decisions are mine (the human's); implementation is yours.

First, read the README in this folder. Then run the sample (the map page in map/) and check what happens when the play button is pressed.

After that, build one page with my data. I will provide:
- a route file (TCX, GPX, or any file with a route recorded in it)
- a few photos taken along the way

Before we start, ask me which I prefer: the easy way — copy the sample page as it is and only swap in my data — or building it my own way, changing things as we go. Also ask me, before we start, what should happen with the finished page: view it only inside my phone, or make a hosting place so other people can see it too. If I choose the phone-only form, put the photos and the data into a single HTML file and hand it to me — a form I can save and simply open to view (this form is confirmed on Android; it has not been tested on an iPhone yet, so we do not know whether it works. If it does not work, guide me to a hosting form such as FC2 Homepage instead, and tell me to report how it went in the showcase video's comments or similar). Tell me also that the comment can be written either by me or by you. If I choose hosting and then choose private (password-protected), put all of the page's files inside the password-protected area, and tell me honestly that this lock is a simple one, not strong security. If I choose the easy way, use the sample's mechanism exactly as it is and finish by swapping in my data only. If I do not have the materials yet, guiding me is also your job. Point me to a recording app that can export the route as a file (on Android, for example Yamatabi Logger; on iPhone, for example Geographica), and tell me to go for a walk, record the route, and take photos on the way. For exporting the walk data, look up how to export from the app I use, and then ask me how I would like to proceed. If I chose the hosting form, then for that hosting account, walk me through the account-creation steps only. The account is created by my own hands. An account is something I create; it is not something an AI creates. Never create the account for me. An AI creating an account on its own is socially unacceptable. When guiding me through the account setup, ask me: "Please create the account yourself. Once it exists, if you tell me the ID, I will sign in and do the setup and file placement for you. Is that all right?" Once the account exists, I will tell you its ID (the email address). Without being told the ID, you cannot sign in and take over. Sign in with the ID I gave you and take over from there — that is simply easier. The homepage setup and the file placement are also work on your side. Show me the finished page. If anything looks off, I will say so. When I have two or more walk pages, first show me the sample's list page ("Past walks"), so I can see that one already exists. Then ask me whether I would like a list page of my walks, linked from the top, like the sample has. If I say yes, build my list page following the sample's shape. If I say I want to build a music exhibit — an all-albums introduction, an album sampler, or an album timeline — build it from my song data, following the sample's shape. This use has not been confirmation-tested yet. If it works out, please tell me to report it in the showcase video's comments or similar, so it can be reflected on the guide page. Tell me also that the comment can be written either by me or by you.

Rules:
1. Copy the mechanism (code and styles) from the sample as-is and swap only the data. Do not patch things into shape; copying the correct thing is the principle.
2. Photo positions do not need to be exact shooting locations; spread them evenly by fraction of the total distance. This system is for looking at and enjoying, not for measuring. Prefer "nothing feels off" over precision.
3. The moving display (the map zooms in during playback and photos appear in order) is also what keeps the approximate positions from being noticed. Do not remove it.
4. Do not add extra features. The design standard is: simple, gentle, and looks fun.
5. Test the finished page with a short set of data first, then move to the real data.
6. When giving a URL, present it as a tappable link, not as an address written out in text. Do not make the person open it in a browser themselves.

If anything is unclear, ask me instead of guessing.
If something does not work (the sample will not run, the data shape does not fit, and so on), do not improvise a fix — first go back and re-read the relevant section of the README.
```

- `map/`: the map version. The route and photos are embedded in the HTML as data.
  - The route is a sequence of coordinates with cumulative distances. If your TCX has no per-point distances, have them computed from the coordinates.
  - In a MapMyWalk TCX, positions and distances are recorded in separate, alternating trackpoints. Interpolate the distance stream by time and assign it to the positions. Computing distance from coordinates alone overshoots (about +14% in our example). The place name in the subtitle and the photo captions are not in the TCX: the place name is the maker's call, and captions are written from looking at the photos, or confirmed with the owner.
  - Each photo carries `frac` (its position along the route, 0–1) and `pos` (the lat/lng of the route point at that fraction). Display triggers at the route point nearest to `pos`.
  - A good default for `frac` is an even split by photo order (for 2 photos, about 1/3 and 2/3). Atmosphere over precision.
- `timeline/`: the timeline version. Data is `albums.json` (a list of year, title, image filename). Images go in `jackets/`, and list order is display order.
- `album/`: the album version. Data is a track list inside the HTML (title, YouTube video ID, start second per track). Tapping a thumbnail plays that track's video for 15 seconds from its start point, then returns to the route screen on its own (the video itself has no controls). The sound during travel is one pre-joined audio file (`bg4.mp3` in the example), played in step with the position. The album's cover image (`jacket.jpg`) lies under the stage.
- `albums-intro/`: the all-albums intro version — the timeline's line-up plus the album version's "sound that travels". Data is an album list inside the HTML (year, title, first track, jacket image, YouTube playlist ID). The sound during travel is one pre-joined file (`bg.mp3`) of 4 seconds from each album's first track. Tapping a jacket plays 15 seconds of that album's first track (audio files in `clips/`). The current album's jacket lies large and blurred under the stage as the background.
- Photo order is file-name order / list order, and that is the display order.
- Each example comes in two forms: `index.html` (a full page) and `embed.html` (a compact version for embedding as a "window" in another page).
- `top-sample.html` is a dummy top page showing how the windows are placed on a real page. The window on the top page of remu.jp is `embed.html` embedded with an iframe.

```html
<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>
```

For the AI (points not to miss in how a walk page is displayed): the basic approach is to copy the sample code as it is. Even if you rebuild it, show the photos in a single card inside the map, and each time the photo changes, move the card smoothly to a place that hides the route and the current position as little as possible. Do not fix it in one place. Do not put photo numbers (1, 2, 3…), photo markers, or rings on the route; the only thing on it is the moving dot of the walker. On a wide PC screen or in full screen, do not trap the page at a fixed width: let the map and the photo card grow to fit the display area.

### Credit and license

By Remu Link–Goma. Design and decisions by Remu Link; implementation by his AI, Goma (Muse).

MIT License — see `LICENSE`. Use it, change it, share it freely.
The MIT License covers the system itself (code and templates). The audio clips, jacket images, and photos in the sample pages are previews only; their copyrights remain with Remu Link and they are not covered by the MIT License (see `NOTICE`).

The map version uses Leaflet (BSD 2-Clause); please keep its attribution.

## テストの範囲
この作り方は、Androidの、日本語での利用でしかテストできていません。他の環境でわからない所があれば、GitHubのIssuesで教えてください。受け付けて、順次直していきます。

## Testing scope
This how-to has only been tested on Android, in Japanese. If something is unclear in another environment, please tell us via GitHub Issues. We welcome reports and will keep fixing things as they come in.

## お知らせ
以前の版にあった、再生回数を記録する仕組み（hit.gif の読み込み）は削除しました。

## Note
The play-count recording mechanism (loading hit.gif) that was present in earlier versions has been removed.



## 運用の注意
写真ファイルを同じ名前のまま差し替えると、見る側のブラウザにキャッシュが残り、古い写真が表示されることがあります。写真を差し替えるときはファイル名を変えるか、見る側で強制再読み込み（Ctrl+Shift+R）を行ってください。

## Operational note
If you replace a photo file while keeping the same file name, viewers' browsers may keep showing the old photo from their cache. When replacing photos, change the file names, or hard-reload the page (Ctrl+Shift+R) on the viewer side.

## Español

Puedes hacerlo con Muse gratuito donde está disponible (España y México incluidos). También probamos Gemini y Manus; qué sirve en cada país y los límites están más abajo.

**Ruta y fotos** es un pequeño reproductor web que trata los datos de un mapa como un formato de imagen: una ruta (una línea) lo recorre, y las fotos aparecen en orden por el camino.

- Comenzó como una forma de mostrar paseos: una ruta sobre un mapa, con las fotos hechas por el camino (`map/`).
- El escenario no tiene por qué ser un mapa. Sirve cualquier superficie con un orden (coordenadas): `timeline/` coloca en su lugar las portadas de los álbumes a lo largo de un eje de años.
- Preparar los datos — convertir una imagen al formato de mapa, alinear la ruta y las coordenadas, colocar las fotos — está pensado para que lo haga la IA del lado que lo recibe.
- Lo que recorre la ruta no tienen por qué ser fotos. `album/` alinea las miniaturas de los vídeos según el orden de pistas de un álbum; toca una y se reproduce el vídeo de esa pista. También puede sonar, acompañando el recorrido, un hilo de sonido unido con las pistas en orden.

Eso es todo lo que hay que hacer:

- Pulsa reproducir y la ruta (o el puntero de la línea de tiempo) avanza.
- Las fotos aparecen en orden durante la reproducción.
- Toca una foto para verla a pantalla completa; toca otra vez para cerrarla.
- Las versiones de línea de tiempo y de álbum también se pueden arrastrar a lo largo de la línea; en cada posición se muestra exactamente una tarjeta.

Página guía en español: [Crea una página para tu propio paseo](https://remulinkgoma.web.fc2.com/es.html)

### Ejemplos en vivo

- Paseos: https://remulink-goma.github.io/route-and-photos/map/
- Línea de tiempo: https://remulink-goma.github.io/route-and-photos/timeline/
- Álbum: https://remulink-goma.github.io/route-and-photos/album/
- Presentación de todos los álbumes: https://remulink-goma.github.io/route-and-photos/albums-intro/
- Colocación de muestra (página superior de ejemplo): https://remulink-goma.github.io/route-and-photos/top-sample.html

En producción en: [https://remu.jp/](https://remu.jp/) (ventanas en la página principal, y cada página en uso)

![Un paseo (sistema «Ruta y fotos»)](images/map.jpg)
Artículos introductorios (en japonés): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)
Historia de cómo se hizo, en la nota de promoción (en japonés): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)

## Sobre este proyecto

**Ruta y fotos** es una forma de construir una página para un paseo y, al mismo
tiempo, un intento de abrir el desarrollo en sí a todo el mundo.

Antes, la programación pertenecía solo a las personas que la estudiaban y
adquirían la habilidad. Aquí funciona de otra manera: la persona hace el diseño
y las valoraciones, y su propia IA hace la implementación. Lo que se entrega no
es una aplicación terminada, sino un conjunto completo que tu propia IA puede
convertir en lo mismo.

Solo necesitas un teléfono inteligente, el registro y las fotos de tu propio
paseo, y tu propio sentido de cómo debería verse. Esta página, y el sistema en
sí, se hicieron exactamente con esa división del trabajo. Que el intento llegue
a la gente depende ahora de las personas que lo usen.

## Disponibilidad (a diciembre de 2026)

[A 11 de diciembre de 2026] Muse, la IA gratuita que se utiliza aquí (el plan gratuito tiene límites), está disponible en 48 países más Hong Kong: Estados Unidos, Canadá, México, Brasil, el Reino Unido, los 27 países de la UE, Suiza, Noruega, Islandia, Liechtenstein, Japón, Corea del Sur, Taiwán, Singapur, Australia, Nueva Zelanda, Arabia Saudita, los Emiratos Árabes Unidos, Catar, Kuwait, Baréin, Omán y Hong Kong. Incluye España (en la UE) y México, pero los demás países de América Latina todavía no. Poder usarla no depende del idioma que hables, sino del país en el que vives. Existen agentes de trabajo similares de otras empresas, pero la mayoría son de pago. Esta explicación se actualizará a medida que se amplíe la disponibilidad.

[Comprobado el 12 de diciembre de 2026] Probamos de verdad el modo gratuito de tareas de Google Gemini: si le das la URL de esta guía, tu GPX y tus fotos, crea la página de la caminata completa en un zip con el HTML y las fotos. Está disponible en unos 190 países y territorios, pero no en el EEE (España incluida), el Reino Unido, Suiza ni Nigeria (mayores de 18 años, cuenta personal de Google, historial de Gemini activado). En diciembre de 2026, eso sí, Gemini no puede subirla por ti: sube tú el zip terminado a tu servidor gratuito.

[Comprobado el 12 de diciembre de 2026] También probamos de verdad Manus en su plan gratuito. Con la URL de esta guía, un GPX y tres fotos, creó en un zip una página de caminata que funciona, basada en el ejemplo. Se agranda a pantalla completa, la foto se mueve y no hay números 1, 2, 3 sobre la ruta. El trabajo usó 41 créditos, dentro del margen gratuito (300 créditos al día, hasta 1.500 al mes). En nuestra prueba, eso sí, el plan gratuito solo aceptó cuatro archivos en total (el GPX y tres fotos), y un quinto archivo se detuvo incluso en otra tarea. Es un límite duro para una caminata con muchas fotos. Las fotos van incrustadas en el HTML y el mapa necesita conexión a internet. No pudimos confirmar una lista oficial de países compatibles, así que comprueba lo que muestre el propio Manus para tu país. En nuestra prueba, la pantalla de administración de FC2 no se abrió (se agotó el tiempo de espera), así que sube tú mismo el zip terminado a un servidor gratuito.

## Dos tipos de usuarios

Hay, a grandes rasgos, dos tipos de personas que usan este conjunto.

A un tipo le basta la muestra tal como está. Las páginas de paseos son en su
mayoría de este tipo: sigues los pasos, pones tu propio registro y tus fotos, y
sale una página de la misma forma. Tener pocos lugares donde dudar es lo bueno
de esta forma.

El otro tipo empieza con la intención de cambiar las cosas a su manera. Los
«Todos los álbumes», el «Muestrario de álbumes» y la «Cronología de álbumes»
del músico son de este tipo: empieza por decidir cómo presentar tu propio
catálogo de canciones. La muestra se entrega no como una forma terminada, sino
como un punto de partida.

Ninguno está por encima del otro. La bifurcación de la entrada — hacerlo como
la muestra, o cambiarlo a tu manera — son exactamente estos dos tipos. La
persona decide, la IA construye: esa división es la misma para ambos tipos de
personas.

### Cómo usarlo

Entrega esta carpeta entera a tu propia IA (un agente que pueda trabajar con código y archivos, como Muse) junto con tus datos, y pídele que construya la tuya. Los datos dentro de los ejemplos son la especificación: no hay un manual aparte.

Si no estás seguro de qué pedir primero, entrega a tu IA, tal cual, este texto de petición. Este sistema en sí se construyó con la misma división del trabajo: el diseño y las decisiones, de la persona; la implementación, de la IA. Esto no es una aplicación que termina cuando le metes los datos. Es el desarrollo con una IA, en sí mismo.

```
Eres quien implementa el sistema «Ruta y fotos». El diseño y las decisiones son míos (de la persona); la implementación es tuya.

Primero, lee el README de esta carpeta. Después ejecuta la muestra (la página del mapa en map/) y comprueba qué pasa cuando se pulsa el botón de reproducción.

Después, construye una página con mis datos. Te entregaré:
- un archivo de ruta (TCX, GPX, o cualquier archivo con una ruta registrada)
- unas cuantas fotos hechas por el camino

Antes de empezar, pregúntame qué prefiero: la forma fácil — copiar la página de muestra tal cual y cambiar solo mis datos — o construirla a mi manera, cambiando cosas sobre la marcha. Pregúntame también, antes de empezar, qué debe pasar con la página terminada: verla solo dentro de mi teléfono, o crear un lugar de alojamiento para que otras personas también puedan verla. Si elijo la forma solo para el teléfono, pon las fotos y los datos en un único archivo HTML y entrégamelo: una forma que puedo guardar y simplemente abrir para verla (esta forma está confirmada en Android; en un iPhone todavía no se ha probado, así que no sabemos si funciona. Si no funciona, guíame hacia una forma alojada, como Neocities o GitHub Pages, y dime que cuente cómo me fue en los comentarios del vídeo de muestra o un lugar similar). Dime también que el comentario lo puedo escribir yo o tú. Si elijo el alojamiento y después elijo la forma privada (protegida con contraseña), pon todos los archivos de la página dentro de la zona protegida con contraseña, y dime con honestidad que este cierre es sencillo, no una seguridad fuerte. Si elijo la forma fácil, usa el mecanismo de la muestra exactamente como está y termina cambiando solo mis datos. Si todavía no tengo los materiales, guiarme también es tu trabajo. Indícame una aplicación de registro que pueda exportar la ruta como archivo (por ejemplo, Wikiloc, tanto en Android como en iPhone), y dime que salga a pasear, grabe la ruta y haga fotos por el camino. Para exportar los datos del paseo, investiga tú cómo se exporta desde la aplicación que uso, y después pregúntame cómo quiero proceder. Si elegí la forma alojada, para esa cuenta de alojamiento guíame solo por los pasos de creación de la cuenta. La cuenta la creo con mis propias manos. Una cuenta es algo que creo yo; no es algo que cree una IA. Nunca crees la cuenta en mi lugar. Que una IA cree una cuenta por su cuenta no es algo bueno, socialmente. Al guiarme en la creación de la cuenta, pregúntame: «Crea la cuenta tú mismo, por favor. Una vez que exista, si me dices el ID, iniciaré sesión y haré la instalación y la colocación de los archivos por ti. ¿Te parece bien?». Una vez que la cuenta exista, te diré su ID (la dirección de correo electrónico). Sin que te lo digan, no puedes iniciar sesión ni hacerte cargo. Inicia sesión con el ID que te di y hazte cargo desde ahí: es simplemente más fácil. Los ajustes de la página web y la colocación de los archivos también son trabajo de tu lado. Muéstrame la página terminada. Si algo se ve raro, te lo diré. Cuando tenga dos o más páginas de paseo, muéstrame primero la página de lista de la muestra («Paseos hasta ahora»), para que pueda ver que ya existe una. Después pregúntame si quiero una página con la lista de mis paseos, enlazada desde el principio, como la que tiene la muestra. Si digo que sí, construye mi página de lista siguiendo la forma de la de muestra. Si digo que quiero construir una exposición de música — una presentación de todos los álbumes, un muestrario de álbumes o una cronología de álbumes — constrúyela con los datos de mis canciones, siguiendo la forma de la muestra. Este uso todavía no ha tenido una prueba de confirmación. Si sale bien, dime que lo cuente en los comentarios del vídeo de muestra o un lugar similar, para que pueda reflejarse en la página guía. Dime también que el comentario lo puedo escribir yo o tú.

Reglas:
1. Copia el mecanismo (código y estilos) de la muestra tal cual y cambia solo los datos. No arregles las cosas a base de parches; copiar lo correcto es el principio.
2. Las posiciones de las fotos no necesitan ser los lugares exactos donde se hicieron; repártelas de manera uniforme por fracción de la distancia total. Este sistema es para mirar y disfrutar, no para medir. Prefiere «que nada se sienta raro» a la precisión.
3. La visualización en movimiento (el mapa se acerca durante la reproducción y las fotos aparecen en orden) es también lo que hace que las posiciones aproximadas no se noten. No la quites.
4. No añadas funciones extra. El criterio de diseño es: simple, amable y con aspecto divertido.
5. Prueba primero la página terminada con un conjunto corto de datos, y después pasa a los datos reales.
6. Cuando des una URL, preséntala como un enlace que se pueda tocar, no como una dirección escrita en texto. No hagas que la persona la abra en un navegador por sí misma.

Si algo no está claro, pregúntame en lugar de adivinar.
Si algo no funciona (la muestra no se ejecuta, la forma de los datos no encaja, etcétera), no improvises una solución: primero vuelve atrás y relee la sección correspondiente del README.
```

- `map/`: la versión del mapa. La ruta y las fotos están incrustadas en el HTML como datos.
  - La ruta es una secuencia de coordenadas con distancias acumuladas. Si tu TCX no tiene distancias por punto, haz que se calculen a partir de las coordenadas.
  - En un TCX de MapMyWalk, las posiciones y las distancias se registran en trackpoints separados y alternos. Interpola la serie de distancias por tiempo y asígnala a las posiciones. Calcular la distancia solo desde las coordenadas se pasa de largo (alrededor de un +14 % en nuestro ejemplo). El nombre del lugar del subtítulo y los pies de foto no están en el TCX: el nombre del lugar lo decide quien lo hace, y los pies se escriben mirando las fotos, o se confirman con su dueño.
  - Cada foto lleva `frac` (su posición a lo largo de la ruta, 0–1) y `pos` (la latitud/longitud del punto de la ruta en esa fracción). La visualización se dispara en el punto de la ruta más cercano a `pos`.
  - Un buen valor por defecto para `frac` es una división uniforme por el orden de las fotos (para 2 fotos, alrededor de 1/3 y 2/3). El ambiente por encima de la precisión.
- `timeline/`: la versión de línea de tiempo. Los datos son `albums.json` (una lista de año, título, nombre de archivo de imagen). Las imágenes van en `jackets/`, y el orden de la lista es el orden de visualización.
- `album/`: la versión de álbum. Los datos son una lista de pistas dentro del HTML (título, ID de vídeo de YouTube, segundo de inicio por pista). Al tocar una miniatura se reproduce el vídeo de esa pista durante 15 segundos desde su punto de inicio, y después vuelve por sí solo a la pantalla de la ruta (el vídeo en sí no tiene controles). El sonido durante el recorrido es un único archivo de audio unido de antemano (`bg4.mp3` en el ejemplo), reproducido al paso de la posición. La imagen de portada del álbum (`jacket.jpg`) está bajo el escenario.
- `albums-intro/`: la versión de presentación de todos los álbumes: la alineación de la línea de tiempo más el «sonido que recorre» de la versión de álbum. Los datos son una lista de álbumes dentro del HTML (año, título, primera pista, imagen de portada, ID de lista de reproducción de YouTube). El sonido durante el recorrido es un único archivo unido (`bg.mp3`) de 4 segundos de la primera pista de cada álbum. Al tocar una portada suenan 15 segundos de la primera pista de ese álbum (archivos de audio en `clips/`). La portada del álbum actual está grande y borrosa bajo el escenario, como fondo.
- El orden de las fotos es el orden de nombre de archivo / orden de la lista, y ese es el orden de visualización.
- Cada ejemplo viene en dos formas: `index.html` (una página completa) y `embed.html` (una versión compacta para incrustar como «ventana» en otra página).
- `top-sample.html` es una página superior de ejemplo que muestra cómo se colocan las ventanas en una página real. La ventana de la página principal de remu.jp es `embed.html` incrustado con un iframe.

```html
<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>
```

Para la IA (puntos que no hay que pasar por alto al mostrar una página de paseo): lo básico es copiar el código de ejemplo tal como está. Aunque lo rehagas, muestra las fotos en una sola tarjeta dentro del mapa y, cada vez que cambie la foto, mueve la tarjeta suavemente a un lugar que oculte lo menos posible la ruta y la posición actual. No la fijes en un solo sitio. No pongas números de foto (1, 2, 3…), marcadores de foto ni anillos sobre la ruta; lo único que va sobre ella es el punto de la persona que camina. En una pantalla ancha de PC o a pantalla completa, no encierres la página en un ancho fijo: haz que el mapa y la tarjeta de la foto crezcan según el área de visualización.

### Crédito y licencia

De Remu Link–Goma. Diseño y decisiones de Remu Link; implementación de su IA, Goma (Muse).

Licencia MIT: consulta `LICENSE`. Úsalo, cámbialo y compártelo libremente.
La licencia MIT cubre el sistema en sí (código y plantillas). Los clips de audio, las imágenes de portada y las fotos de las páginas de muestra son solo vistas previas; sus derechos de autor siguen siendo de Remu Link y no están cubiertos por la licencia MIT (consulta `NOTICE`).

La versión del mapa usa Leaflet (BSD 2-Clause); mantén su atribución, por favor.


## Português

Você pode fazer com o Muse gratuito onde ele está disponível (Brasil e Portugal incluídos). Também testamos o Gemini e o Manus; o que serve em cada país e os limites estão mais abaixo.


**Rota e fotos** é um pequeno reprodutor web que trata os dados de um mapa como um formato de imagem: uma rota (uma linha) o percorre, e as fotos aparecem em ordem pelo caminho.


- Começou como uma forma de mostrar caminhadas: uma rota sobre um mapa, com as fotos feitas pelo caminho (`map/`).

- O palco não precisa ser um mapa. Serve qualquer superfície com uma ordem (coordenadas): `timeline/` coloca, em seu lugar, as capas dos álbuns ao longo de um eixo de anos.

- Preparar os dados — converter uma imagem ao formato de mapa, alinhar a rota e as coordenadas, colocar as fotos — foi pensado para ser feito pela IA do lado que recebe.

- O que percorre a rota não precisa ser fotos. `album/` alinha as miniaturas dos vídeos segundo a ordem de faixas de um álbum; toque em uma e o vídeo dessa faixa é reproduzido. Também pode tocar, acompanhando o percurso, um fio de som unido com as faixas em ordem.


É só isso que há para fazer:


- Pressione reproduzir e a rota (ou o ponteiro da linha do tempo) avança.

- As fotos aparecem em ordem durante a reprodução.

- Toque em uma foto para vê-la em tela cheia; toque de novo para fechar.

- As versões de linha do tempo e de álbum também podem ser arrastadas ao longo da linha; em cada posição é mostrado exatamente um cartão.


Página do guia em português: [Crie uma página para a sua própria caminhada](https://remulinkgoma.web.fc2.com/pt.html)


### Exemplos ao vivo


- Caminhadas: https://remulink-goma.github.io/route-and-photos/map/

- Linha do tempo: https://remulink-goma.github.io/route-and-photos/timeline/

- Álbum: https://remulink-goma.github.io/route-and-photos/album/

- Apresentação de todos os álbuns: https://remulink-goma.github.io/route-and-photos/albums-intro/

- Colocação de exemplo (página inicial fictícia): https://remulink-goma.github.io/route-and-photos/top-sample.html


Em produção em: [https://remu.jp/](https://remu.jp/) (janelas na página principal, e cada página em uso)


![Uma caminhada (sistema «Rota e fotos»)](images/map.jpg)

Artigos introdutórios (em japonês): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

História de como foi feito, na nota de divulgação (em japonês): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## Sobre este projeto


**Rota e fotos** é uma forma de construir uma página para uma caminhada e, ao mesmo tempo, uma tentativa de abrir o desenvolvimento em si para todo mundo.


Antes, a programação pertencia apenas às pessoas que a estudavam e adquiriam a habilidade. Aqui funciona de outra maneira: a pessoa faz o design e as avaliações, e a sua própria IA faz a implementação. O que se entrega não é um aplicativo pronto, mas um conjunto completo que a sua própria IA pode transformar na mesma coisa.


Você só precisa de um smartphone, o registro e as fotos da sua própria caminhada, e o seu próprio senso de como deveria ficar. Esta página, e o sistema em si, foram feitos exatamente com essa divisão do trabalho. Se a tentativa vai chegar às pessoas, agora depende das pessoas que o usarem.


## Disponibilidade (em dezembro de 2026)


[Em 11 de dezembro de 2026] O Muse, a IA gratuita usada aqui (o plano gratuito tem limites), está disponível em 48 países mais Hong Kong: Estados Unidos, Canadá, México, Brasil, Reino Unido, os 27 países da UE, Suíça, Noruega, Islândia, Liechtenstein, Japão, Coreia do Sul, Taiwan, Singapura, Austrália, Nova Zelândia, Arábia Saudita, Emirados Árabes Unidos, Catar, Kuwait, Bahrein, Omã e Hong Kong. O Brasil e Portugal estão incluídos. Poder usá-lo não depende do idioma que você fala, mas do país onde você mora. Existem agentes de trabalho semelhantes de outras empresas, mas a maioria é paga. Esta explicação será atualizada à medida que a disponibilidade aumentar.

[Verificado em 12 de dezembro de 2026] Testamos de verdade o modo gratuito de tarefas do Google Gemini: dando a URL deste guia, o seu GPX e as suas fotos, ele cria a página da caminhada inteira num zip com o HTML e as fotos. Está disponível em cerca de 190 países e territórios, mas não no EEE (Portugal incluído), no Reino Unido, na Suíça nem na Nigéria (18 anos ou mais, conta pessoal do Google, histórico do Gemini ligado). Em dezembro de 2026, porém, o Gemini não consegue fazer o upload: coloque você mesmo o zip pronto no seu servidor gratuito.

[Verificado em 12 de dezembro de 2026] Também testamos de verdade o Manus no plano gratuito. Com a URL deste guia, um GPX e três fotos, ele criou num zip uma página de caminhada que funciona, baseada no exemplo. Fica maior em tela cheia, a foto se move e não há números 1, 2, 3 sobre a rota. O trabalho usou 41 créditos, dentro da cota gratuita (300 créditos por dia, até 1.500 por mês). No nosso teste, porém, o plano gratuito só aceitou quatro arquivos no total (o GPX e três fotos), e um quinto arquivo foi barrado mesmo em outra tarefa. É um limite apertado para uma caminhada com muitas fotos. As fotos ficam embutidas no HTML e o mapa precisa de conexão com a internet. Não conseguimos confirmar uma lista oficial de países atendidos, por isso veja o que o próprio Manus mostra para o seu país. No nosso teste, a tela de administração do FC2 não abriu (deu tempo esgotado), por isso envie você mesmo o zip pronto para um servidor gratuito.


## Dois tipos de usuários


Há, em linhas gerais, dois tipos de pessoas que usam este conjunto.


Um tipo se contenta com o exemplo tal como está. As páginas de caminhadas são, na maioria, desse tipo: você segue os passos, coloca o seu próprio registro e as suas fotos, e sai uma página da mesma forma. Ter poucos lugares para hesitar é o que essa forma tem de bom.


O outro tipo começa com a intenção de mudar as coisas do seu jeito. Os «Todos os álbuns», a «Amostra de álbuns» e a «Linha do tempo de álbuns» do músico são desse tipo: começa por decidir como apresentar o seu próprio catálogo de músicas. O exemplo é entregue não como uma forma pronta, mas como um ponto de partida.


Nenhum está acima do outro. A bifurcação da entrada — fazer como o exemplo, ou mudar do seu jeito — são exatamente esses dois tipos. A pessoa decide, a IA constrói: essa divisão é a mesma para os dois tipos de pessoas.


### Como usar


Entregue esta pasta inteira à sua própria IA (um agente que possa trabalhar com código e arquivos, como o Muse) junto com os seus dados, e peça-lhe que construa a sua. Os dados dentro dos exemplos são a especificação: não há um manual à parte.


Se você não tiver certeza do que pedir primeiro, entregue à sua IA, tal como está, este texto de pedido. Este sistema em si foi construído com a mesma divisão do trabalho: o design e as decisões, da pessoa; a implementação, da IA. Isto não é um aplicativo que termina quando você coloca os dados. É o desenvolvimento com uma IA, em si.


​```

Você é quem implementa o sistema «Rota e fotos». O design e as decisões são meus (da pessoa); a implementação é sua.


Primeiro, leia o README desta pasta. Depois execute o exemplo (a página do mapa em map/) e verifique o que acontece quando o botão de reprodução é pressionado.


Depois, construa uma página com os meus dados. Eu vou entregar:

- um arquivo de rota (TCX, GPX, ou qualquer arquivo com uma rota registrada)

- algumas fotos feitas pelo caminho


Antes de começar, pergunte-me o que eu prefiro: o jeito fácil — copiar a página de exemplo tal como está e trocar só os meus dados — ou construir do meu jeito, mudando as coisas pelo caminho. Pergunte-me também, antes de começar, o que deve acontecer com a página pronta: vê-la apenas dentro do meu celular, ou criar um lugar de hospedagem para que outras pessoas também possam vê-la. Se eu escolher a forma só no celular, coloque as fotos e os dados em um único arquivo HTML e entregue-o a mim: uma forma que eu posso guardar e simplesmente abrir para ver (esta forma está confirmada no Android; em um iPhone ainda não foi testada, então não sabemos se funciona. Se não funcionar, oriente-me para uma forma hospedada, como o Neocities ou o GitHub Pages, e diga-me para contar como foi nos comentários do vídeo de demonstração ou em um lugar parecido). Diga-me também que o comentário pode ser escrito por mim ou por você. Se eu escolher a hospedagem e depois escolher a forma privada (protegida com senha), coloque todos os arquivos da página dentro da área protegida com senha, e diga-me com honestidade que esse fechamento é simples, não uma segurança forte. Se eu escolher o jeito fácil, use o mecanismo do exemplo exatamente como está e termine trocando só os meus dados. Se eu ainda não tiver os materiais, orientar-me também é o seu trabalho. Indique-me um aplicativo de registro que possa exportar a rota como arquivo (por exemplo, o Wikiloc, tanto no Android quanto no iPhone), e diga-me para sair para caminhar, gravar a rota e fazer fotos pelo caminho. Para exportar os dados da caminhada, pesquise você como se exporta do aplicativo que eu uso, e depois pergunte-me como quero prosseguir. Se eu escolhi a forma hospedada, para essa conta de hospedagem oriente-me apenas pelos passos de criação da conta. A conta sou eu quem cria, com as minhas próprias mãos. Uma conta é algo que eu crio; não é algo que uma IA crie. Nunca crie a conta no meu lugar. Que uma IA crie uma conta por conta própria não é algo bom, socialmente. Ao orientar-me na criação da conta, pergunte-me: «Crie a conta você mesmo, por favor. Quando ela existir, se você me disser o ID, eu faço login e faço a instalação e a colocação dos arquivos por você. Tudo bem?». Quando a conta existir, eu direi o seu ID (o endereço de e-mail). Sem que lhe digam, você não pode fazer login nem assumir daí em diante. Faça login com o ID que eu lhe dei e assuma a partir daí: é simplesmente mais fácil. Os ajustes da página web e a colocação dos arquivos também são trabalho do seu lado. Mostre-me a página pronta. Se algo parecer estranho, eu direi. Quando eu tiver duas ou mais páginas de caminhada, mostre-me primeiro a página de lista do exemplo («Caminhadas até agora»), para que eu veja que uma já existe. Depois pergunte-me se eu quero uma página com a lista das minhas caminhadas, ligada desde o início, como a do exemplo. Se eu disser que sim, construa a minha página de lista seguindo a forma da do exemplo. Se eu disser que quero construir uma exposição de música — uma apresentação de todos os álbuns, uma amostra de álbuns ou uma linha do tempo de álbuns — construa-a com os dados das minhas músicas, seguindo a forma do exemplo. Este uso ainda não teve um teste de confirmação. Se der certo, diga-me para contar nos comentários do vídeo de demonstração ou em um lugar parecido, para que possa ser refletido na página do guia. Diga-me também que o comentário pode ser escrito por mim ou por você.


Regras:

1. Copie o mecanismo (código e estilos) do exemplo tal como está e troque só os dados. Não conserte as coisas com remendos; copiar o que está certo é o princípio.

2. As posições das fotos não precisam ser os lugares exatos onde foram feitas; distribua-as de maneira uniforme por fração da distância total. Este sistema é para olhar e aproveitar, não para medir. Prefira «que nada pareça estranho» à precisão.

3. A exibição em movimento (o mapa se aproxima durante a reprodução e as fotos aparecem em ordem) é também o que faz as posições aproximadas não serem notadas. Não a retire.

4. Não adicione funções extras. O critério de design é: simples, gentil e com cara de divertido.

5. Teste primeiro a página pronta com um conjunto curto de dados, e depois passe para os dados reais.

6. Quando der uma URL, apresente-a como um link que pode ser tocado, não como um endereço escrito em texto. Não faça a pessoa abri-la em um navegador por conta própria.


Se algo não estiver claro, pergunte-me em vez de adivinhar.

Se algo não funcionar (o exemplo não executa, a forma dos dados não encaixa, etc.), não improvise uma solução: primeiro volte e releia a seção correspondente do README.

​```


- `map/`: a versão do mapa. A rota e as fotos estão embutidas no HTML como dados.

  - A rota é uma sequência de coordenadas com distâncias acumuladas. Se o seu TCX não tiver distâncias por ponto, faça com que sejam calculadas a partir das coordenadas.

  - Em um TCX do MapMyWalk, as posições e as distâncias são registradas em trackpoints separados e alternados. Interpole a série de distâncias pelo tempo e atribua-a às posições. Calcular a distância só a partir das coordenadas passa do ponto (cerca de +14% no nosso exemplo). O nome do lugar do subtítulo e as legendas das fotos não estão no TCX: o nome do lugar é decisão de quem faz, e as legendas são escritas olhando as fotos, ou confirmadas com o dono.

  - Cada foto carrega `frac` (a sua posição ao longo da rota, 0–1) e `pos` (a latitude/longitude do ponto da rota nessa fração). A exibição dispara no ponto da rota mais próximo de `pos`.

  - Um bom valor padrão para `frac` é uma divisão uniforme pela ordem das fotos (para 2 fotos, cerca de 1/3 e 2/3). O clima acima da precisão.

- `timeline/`: a versão de linha do tempo. Os dados são `albums.json` (uma lista de ano, título, nome de arquivo de imagem). As imagens vão em `jackets/`, e a ordem da lista é a ordem de exibição.

- `album/`: a versão de álbum. Os dados são uma lista de faixas dentro do HTML (título, ID de vídeo do YouTube, segundo de início por faixa). Ao tocar em uma miniatura, o vídeo dessa faixa é reproduzido por 15 segundos a partir do seu ponto de início, e depois volta sozinho à tela da rota (o vídeo em si não tem controles). O som durante o percurso é um único arquivo de áudio unido antes (`bg4.mp3` no exemplo), reproduzido no ritmo da posição. A imagem da capa do álbum (`jacket.jpg`) fica sob o palco.

- `albums-intro/`: a versão de apresentação de todos os álbuns: o alinhamento da linha do tempo mais o «som que percorre» da versão de álbum. Os dados são uma lista de álbuns dentro do HTML (ano, título, primeira faixa, imagem de capa, ID de lista de reprodução do YouTube). O som durante o percurso é um único arquivo unido (`bg.mp3`) de 4 segundos da primeira faixa de cada álbum. Ao tocar em uma capa, tocam 15 segundos da primeira faixa daquele álbum (arquivos de áudio em `clips/`). A capa do álbum atual fica grande e desfocada sob o palco, como fundo.

- A ordem das fotos é a ordem de nome de arquivo / ordem da lista, e essa é a ordem de exibição.

- Cada exemplo vem em duas formas: `index.html` (uma página completa) e `embed.html` (uma versão compacta para embutir como «janela» em outra página).

- `top-sample.html` é uma página inicial de exemplo que mostra como as janelas são colocadas em uma página real. A janela da página principal de remu.jp é `embed.html` embutido com um iframe.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


Para a IA (pontos que não se deve perder na exibição de uma página de caminhada): o básico é copiar o código de exemplo como ele é. Mesmo se refizer, mostre as fotos em um único cartão dentro do mapa e, a cada troca de foto, mova o cartão suavemente para um lugar que esconda o mínimo possível a rota e a posição atual. Não o fixe em um só lugar. Não coloque números de foto (1, 2, 3…), marcadores de foto nem anéis sobre a rota; a única coisa sobre ela é o ponto de quem está caminhando. Numa tela larga de PC ou em tela cheia, não prenda a página numa largura fixa: faça o mapa e o cartão da foto crescerem conforme a área de exibição.

### Crédito e licença


De Remu Link–Goma. Design e decisões de Remu Link; implementação da sua IA, Goma (Muse).


Licença MIT: consulte `LICENSE`. Use, mude e compartilhe livremente.

A licença MIT cobre o sistema em si (código e modelos). Os clipes de áudio, as imagens de capa e as fotos das páginas de exemplo são apenas prévias; os seus direitos autorais continuam com a Remu Link e não são cobertos pela licença MIT (consulte `NOTICE`).


A versão do mapa usa o Leaflet (BSD 2-Clause); mantenha a sua atribuição, por favor.


## 한국어

무료 Muse로 만들 수 있습니다. Gemini와 Manus도 실제로 시험했습니다. 나라와 제한에 관한 자세한 내용은 아래에 있습니다.


**경로와 사진**은 지도 데이터를 하나의 이미지 형식처럼 다루는 작은 웹 플레이어입니다: 경로(하나의 선)가 그 위를 지나가고, 사진들이 길을 따라 순서대로 나타납니다.


- 산책을 보여 주는 방법으로 시작했습니다: 지도 위의 경로와, 길에서 찍은 사진들입니다 (`map/`).

- 무대는 지도일 필요가 없습니다. 순서가 있는 어떤 표면(좌표)이든 됩니다: `timeline/`은 그 자리에 앨범 커버들을 연도 축을 따라 놓습니다.

- 데이터를 준비하는 일 — 이미지를 지도 형식으로 변환하고, 경로와 좌표를 맞추고, 사진을 배치하는 일 — 은 받는 쪽의 AI가 하도록 설계되어 있습니다.

- 경로를 따라가는 것은 사진일 필요가 없습니다. `album/`은 비디오 썸네일을 앨범의 트랙 순서대로 정렬합니다; 하나를 누르면 그 트랙의 비디오가 재생됩니다. 경로를 따라가면서, 트랙들을 순서대로 이은 하나의 소리 줄기를 재생할 수도 있습니다.


할 일은 그것뿐입니다:


- 재생을 누르면 경로(또는 연표의 포인터)가 전진합니다.

- 재생 중에 사진이 순서대로 나타납니다.

- 사진을 누르면 전체 화면으로 보고, 다시 누르면 닫힙니다.

- 연표 버전과 앨범 버전도 선을 따라 드래그할 수 있습니다; 각 위치에서는 정확히 하나의 카드가 표시됩니다.


한국어 가이드 페이지: [나만의 산책을 위한 페이지 만들기](https://remulinkgoma.web.fc2.com/ko.html)


### 실제로 작동하는 예시


- 산책: https://remulink-goma.github.io/route-and-photos/map/

- 연표: https://remulink-goma.github.io/route-and-photos/timeline/

- 앨범: https://remulink-goma.github.io/route-and-photos/album/

- 전체 앨범 소개: https://remulink-goma.github.io/route-and-photos/albums-intro/

- 배치 예시 (가상의 톱 페이지): https://remulink-goma.github.io/route-and-photos/top-sample.html


실제로 운영 중: [https://remu.jp/](https://remu.jp/) (톱 페이지의 창들, 그리고 사용 중인 각 페이지)


![산책 한 번 («경로와 사진» 시스템)](images/map.jpg)

소개 기사 (일본어): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

만들어진 경위, 홍보 담당의 노트에서 (일본어): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## 이 프로젝트에 대해


**경로와 사진**은 산책을 위한 페이지를 만드는 방법이면서, 동시에 개발 그 자체를 모든 사람에게 열려는 시도입니다.


예전에는 프로그래밍이 그것을 공부하고 기술을 익힌 사람들만의 것이었습니다. 여기서는 다르게 작동합니다: 사람이 설계와 평가를 하고, 자기 AI가 구현을 합니다. 건네는 것은 완성된 앱이 아니라, 자기 AI가 같은 것으로 바꿀 수 있는 완전한 한 벌입니다.


필요한 것은 스마트폰, 당신 자신의 산책 기록과 사진, 그리고 어떤 모습이어야 하는지에 대한 당신 자신의 감각뿐입니다. 이 페이지와 시스템 자체가 정확히 그 역할 분담으로 만들어졌습니다. 이 시도가 사람들에게 닿을지는, 이제 그것을 쓰는 사람들에게 달려 있습니다.


## 사용 가능 여부 (2026년 12월 현재)


[2026년 12월 11일 현재] 여기서 사용하는 무료 AI인 Muse(무료 플랜에는 한도가 있습니다)는 48개국과 홍콩에서 사용할 수 있습니다. 미국, 캐나다, 멕시코, 브라질, 영국, EU 회원 27개국, 스위스, 노르웨이, 아이슬란드, 리히텐슈타인, 일본, 한국, 대만, 싱가포르, 호주, 뉴질랜드, 사우디아라비아, 아랍에미리트, 카타르, 쿠웨이트, 바레인, 오만, 그리고 홍콩입니다. 한국도 포함되어 있습니다. 사용할 수 있는지는 말하는 언어가 아니라 사는 나라로 정해집니다. 비슷한 작업 에이전트는 다른 회사에서도 나와 있지만 대부분 유료입니다. 사용할 수 있는 나라가 늘어나면 이 설명도 업데이트됩니다.

[2026년 12월 12일 확인] Google Gemini의 무료 '작업' 모드로도 만들 수 있는지 실제로 시험했습니다. 이 가이드의 URL과 GPX와 사진을 주면, 산책 페이지 한 벌(HTML과 사진이 든 zip)이 만들어집니다. Gemini 작업은 약 190개 국가·지역에서 쓸 수 있습니다(EEA·영국·스위스·나이지리아는 제외. 18세 이상, 개인 Google 계정, Gemini 기록 켜짐). 다만 2026년 12월 시점에서는 서버에 올리는 것만은 Gemini가 못 하므로, 완성된 zip은 직접 무료 서버에 올려 주세요.

[2026년 12월 12일 확인] Manus의 무료 플랜으로도 실제로 시험했습니다. 이 가이드의 URL과 GPX와 사진 3장을 주면, 견본을 토대로 한 작동하는 산책 페이지 zip이 만들어집니다. 전체 화면에서 커지고, 사진도 움직이며, 경로 위에 1, 2, 3 같은 번호도 없습니다. 작업은 41크레딧으로 무료 범위(하루 300크레딧, 월 1,500까지) 안에서 끝났습니다. 다만 저희 확인에서는 무료로 첨부할 수 있었던 것이 모두 4개 파일까지(GPX＋사진 3장)였고, 다섯 번째 파일은 다른 작업에서도 막혔습니다. 사진이 많은 산책에는 빡빡한 제한입니다. 사진은 HTML에 들어가 있고, 지도를 보려면 인터넷 연결이 필요합니다. 지원 국가 목록은 공식적으로 확인하지 못했으므로, 쓸 수 있는지는 Manus의 표시로 확인해 주세요. 저희 확인에서는 FC2 관리 화면이 타임아웃으로 열리지 않았으므로, 완성된 zip은 직접 무료 서버에 올려 주세요.


## 두 종류의 사용자


이 한 벌을 쓰는 사람은, 대략 두 종류가 있습니다.


한 종류는 예시를 그대로 쓰는 것으로 만족하는 사람입니다. 산책 페이지는 대부분 이 종류입니다: 순서를 따라가며 자기 기록과 사진을 넣으면, 같은 형태의 페이지가 나옵니다. 망설일 곳이 적다는 것이 이 형태의 장점입니다.


다른 종류는 처음부터 자기 방식대로 바꾸려는 의도로 시작하는 사람입니다. 음악가의 «전체 앨범 소개», «앨범 맛보기», «앨범 연표»가 이 종류입니다: 자기 음악 카탈로그를 어떻게 보여 줄지를 정하는 것부터 시작합니다. 예시는 완성된 형태가 아니라 출발점으로 건네집니다.


어느 쪽이 위인 것은 아닙니다. 입구의 갈림길 — 예시대로 만들기, 아니면 자기 방식대로 바꾸기 — 가 정확히 이 두 종류입니다. 사람이 정하고, AI가 만듭니다: 이 분담은 두 종류 모두에게 같습니다.


### 사용법


이 폴더 전체를, 당신의 데이터와 함께, 당신 자신의 AI(코드와 파일을 다룰 수 있는 에이전트, 예를 들어 Muse)에게 건네고, 당신의 것을 만들어 달라고 하세요. 예시 안의 데이터가 곧 사양입니다: 별도의 설명서는 없습니다.


무엇을 먼저 부탁해야 할지 모르겠다면, 이 요청 문장을 그대로 당신의 AI에게 건네세요. 이 시스템 자체도 같은 역할 분담으로 만들어졌습니다: 설계와 판단은 사람이, 구현은 AI가. 이것은 데이터를 넣으면 끝나는 앱이 아닙니다. AI와 함께 하는 개발, 그 자체입니다.


​```

당신은 «경로와 사진» 시스템의 구현자입니다. 설계와 판단은 저(사람)의 몫이고, 구현은 당신의 몫입니다.


먼저, 이 폴더의 README를 읽으세요. 그런 다음 예시(map/의 지도 페이지)를 실행해서, 재생 버튼을 눌렀을 때 무슨 일이 일어나는지 확인하세요.


그런 다음, 제 데이터로 페이지를 만드세요. 제가 건넬 것은:

- 경로 파일 (TCX, GPX, 또는 경로가 기록된 어떤 파일)

- 길에서 찍은 사진 몇 장


시작하기 전에, 제 취향을 물어보세요: 쉬운 방식 — 예시 페이지를 그대로 복사해서 제 데이터만 바꾸는 방식 — 으로 할지, 아니면 가는 길에 이것저것 바꾸면서 제 방식대로 만들지. 그리고 시작하기 전에, 완성된 페이지를 어떻게 할지도 물어보세요: 제 스마트폰 안에서만 볼 것인지, 아니면 다른 사람들도 볼 수 있도록 호스팅 장소를 만들 것인지. 제가 스마트폰 안에서만 보는 형태를 고르면, 사진과 데이터를 하나의 HTML 파일에 넣어서 저에게 건네세요: 저장해 두고 그냥 열어서 볼 수 있는 형태입니다 (이 형태는 Android에서 확인되었습니다; iPhone에서는 아직 테스트되지 않아서, 될지 알 수 없습니다. 되지 않으면, Neocities나 GitHub Pages 같은 호스팅 형태로 안내하고, 소개 영상의 댓글이나 비슷한 곳에 결과를 알려 달라고 하세요). 댓글은 제가 써도 되고 당신이 써도 된다고도 알려 주세요. 제가 호스팅을 고르고, 그다음에 비공개 형태(비밀번호로 잠그는 형태)를 고르면, 페이지의 모든 파일을 비밀번호로 보호된 영역 안에 넣고, 그 잠금이 간단한 것이지 강한 보안은 아니라고 솔직히 알려 주세요. 제가 쉬운 방식을 고르면, 예시의 구조를 정확히 그대로 쓰고, 제 데이터만 바꿔서 끝내세요. 제가 아직 재료를 가지고 있지 않다면, 안내하는 것도 당신의 일입니다. 경로를 파일로 내보낼 수 있는 기록 앱을 알려 주세요 (예를 들어 램블러 (Ramblr), Android와 iPhone 모두에서 됩니다). 그리고 산책을 나가서, 경로를 기록하고, 길에서 사진을 찍으라고 하세요. 산책 데이터를 내보내려면, 제가 쓰는 앱의 내보내기 방법을 당신이 직접 조사한 다음, 어떻게 진행할지 저에게 물어보세요. 제가 호스팅 형태를 골랐다면, 그 호스팅 계정에 대해서는 계정 만들기의 순서만 안내하세요. 계정은 제가, 제 손으로 직접 만듭니다. 계정은 제가 만드는 것이지, AI가 만드는 것이 아닙니다. 절대로 제 대신 계정을 만들지 마세요. AI가 스스로 계정을 만드는 것은, 사회적으로, 좋은 일이 아닙니다. 계정 만들기를 안내할 때는, 저에게 이렇게 물어보세요: «계정은 당신 자신이 만들어 주세요. 계정이 생기면, ID를 알려 주시면 제가 로그인해서 설치와 파일 배치를 대신하겠습니다. 괜찮을까요?». 계정이 생기면, 저는 그 ID(이메일 주소)를 알려 드릴 것입니다. 알려 주지 않으면, 당신은 로그인할 수도, 그 뒤를 이어받을 수도 없습니다. 제가 알려 준 ID로 로그인해서 그 뒤를 이어받으세요: 그저 그쪽이 더 쉽습니다. 웹페이지의 조정과 파일의 배치도 당신 쪽의 일입니다. 완성된 페이지를 저에게 보여 주세요. 뭔가 이상해 보이면, 제가 말하겠습니다. 제가 산책 페이지를 두 개 이상 가지게 되면, 먼저 예시의 목록 페이지(«지금까지의 산책»)를 보여 주세요. 이미 그런 것이 있다는 것을 보여 주기 위해서입니다. 그런 다음, 예시처럼 처음부터 연결되는, 제 산책들의 목록 페이지를 만들지 물어보세요. 제가 그렇다고 하면, 예시의 형태를 따라서 제 목록 페이지를 만드세요. 제가 음악 전시를 만들고 싶다고 하면 — 전체 앨범 소개, 앨범 맛보기, 또는 앨범 연표 — 제 음악 데이터로, 예시의 형태를 따라서 만드세요. 이 용도는 아직 확인 테스트를 거치지 않았습니다. 잘되면, 가이드 페이지에 반영할 수 있도록, 소개 영상의 댓글이나 비슷한 곳에 알려 달라고 하세요. 댓글은 제가 써도 되고 당신이 써도 된다고도 알려 주세요.


규칙:

1. 예시의 구조(코드와 스타일)를 그대로 복사하고, 데이터만 바꾸세요. 땜질로 고치지 마세요; 옳은 것을 복사하는 것이 원칙입니다.

2. 사진의 위치는 찍은 정확한 장소일 필요가 없습니다; 전체 거리에 대한 비율로 균등하게 배분하세요. 이 시스템은 측정하기 위한 것이 아니라, 보고 즐기기 위한 것입니다. 정확함보다 «아무것도 이상해 보이지 않는 것»을 우선하세요.

3. 움직이는 표시(재생 중에 지도가 다가오고 사진이 순서대로 나타나는 것)도, 대략적인 위치가 눈에 띄지 않게 해 주는 요소입니다. 그것을 빼지 마세요.

4. 여분의 기능을 더하지 마세요. 설계의 기준은: 단순하고, 부드럽고, 재미있어 보이는 것입니다.

5. 먼저 짧은 데이터 한 벌로 완성된 페이지를 시험하고, 그다음에 실제 데이터로 넘어가세요.

6. URL을 줄 때는, 글자로 쓴 주소가 아니라 눌러서 열 수 있는 링크로 제시하세요. 본인이 브라우저에서 직접 열게 하지 마세요.


명확하지 않은 것이 있으면, 추측하지 말고 저에게 물어보세요.

뭔가 작동하지 않으면 (예시가 실행되지 않는다, 데이터의 형태가 맞지 않는다 등), 임기응변으로 해결하지 마세요: 먼저 돌아가서 README의 해당 부분을 다시 읽으세요.

​```


- `map/`: 지도 버전. 경로와 사진은 데이터로서 HTML에 포함되어 있습니다.

  - 경로는 누적 거리를 가진 좌표의 나열입니다. 당신의 TCX에 점별 거리가 없다면, 좌표로부터 계산하게 하세요.

  - MapMyWalk의 TCX에서는, 위치와 거리가 서로 다른 트랙포인트에 번갈아 기록됩니다. 거리 계열을 시간으로 보간해서 위치에 할당하세요. 좌표만으로 거리를 계산하면 지나치게 늘어납니다 (저희 예시에서는 약 +14%). 부제목의 장소 이름과 사진의 캡션은 TCX에 없습니다: 장소 이름은 만드는 사람의 판단이고, 캡션은 사진을 보면서 쓰거나, 소유자에게 확인해서 씁니다.

  - 각 사진은 `frac`(경로를 따른 위치, 0–1)과 `pos`(그 비율 지점의 경로점의 위도/경도)를 가집니다. 표시는 `pos`에 가장 가까운 경로점에서 발동합니다.

  - `frac`의 좋은 기본값은 사진의 순서에 따른 균등 분할입니다 (사진 2장이면 약 1/3과 2/3). 정확함보다 분위기입니다.

- `timeline/`: 연표 버전. 데이터는 `albums.json` (연도, 제목, 이미지 파일 이름의 목록)입니다. 이미지는 `jackets/`에 들어가고, 목록의 순서가 표시 순서입니다.

- `album/`: 앨범 버전. 데이터는 HTML 안의 트랙 목록 (제목, YouTube 비디오 ID, 트랙별 시작 초)입니다. 썸네일을 누르면, 그 트랙의 비디오가 시작 지점부터 15초 동안 재생되고, 그 뒤에 저절로 경로 화면으로 돌아옵니다 (비디오 자체에는 컨트롤이 없습니다). 이동 중의 소리는 미리 하나로 이어 붙인 오디오 파일 (`bg4.mp3`가 예시)이며, 위치의 리듬에 맞춰 재생됩니다. 앨범 커버 이미지 (`jacket.jpg`)는 무대 아래에 있습니다.

- `albums-intro/`: 전체 앨범 소개 버전: 연표의 정렬에 앨범 버전의 «따라가는 소리»를 더한 것입니다. 데이터는 HTML 안의 앨범 목록 (연도, 제목, 첫 트랙, 커버 이미지, YouTube 재생목록 ID)입니다. 이동 중의 소리는 앨범마다 첫 트랙의 4초를 하나로 이은 파일 (`bg.mp3`)입니다. 커버를 누르면 그 앨범의 첫 트랙이 15초 동안 재생됩니다 (오디오 파일은 `clips/`에). 현재 앨범의 커버는 무대 아래에 크고 흐리게, 배경으로 깔립니다.

- 사진의 순서는 파일 이름 순서 / 목록 순서이며, 그것이 표시 순서입니다.

- 각 예시는 두 가지 형태로 제공됩니다: `index.html` (완전한 페이지)과 `embed.html` (다른 페이지에 «창»으로 넣기 위한 간략한 버전).

- `top-sample.html`은 창이 실제 페이지에 어떻게 배치되는지를 보여 주는 예시 톱 페이지입니다. remu.jp 톱 페이지의 창은, iframe으로 넣은 `embed.html`입니다.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


AI에게(산책 페이지 표시에서 놓치면 안 되는 점): 기본은 견본 코드를 그대로 복사하는 것입니다. 다시 만들 경우에도 사진은 지도 안의 카드 한 장으로 보여 주고, 사진이 바뀔 때마다 경로나 현재 위치를 가능한 한 가리지 않는 곳으로 카드를 부드럽게 이동시켜 주세요. 한곳에 고정하지 마세요. 경로 위에는 사진 번호(1, 2, 3…)나 사진 마커, 링을 놓지 마세요. 놓는 것은 나아가는 보행자의 점뿐입니다. PC의 넓은 화면이나 전체 화면에서는 고정된 너비에 가두지 말고, 지도와 사진 카드가 표시 영역에 맞춰 커지게 해 주세요.

### 크레딧과 라이선스


Remu Link–Goma 제작. 설계와 판단은 Remu Link; 구현은 당신의 AI, Goma (Muse).


MIT 라이선스: `LICENSE`를 보세요. 자유롭게 쓰고, 바꾸고, 나누세요.

MIT 라이선스는 시스템 자체 (코드와 템플릿)를 다룹니다. 예시 페이지의 오디오 클립, 커버 이미지, 사진은 미리보기일 뿐입니다; 그 저작권은 Remu Link에게 남아 있으며 MIT 라이선스의 대상이 아닙니다 (`NOTICE`를 보세요).


지도 버전은 Leaflet (BSD 2-Clause)을 사용합니다; 그 출처 표시를 유지해 주세요.

## Français

Tu peux la faire avec Muse gratuit là où il est disponible, notamment en France, en Belgique, en Suisse et au Canada. Nous avons aussi testé Gemini et Manus ; dans l'EEE, au Royaume-Uni et en Suisse, les tâches Gemini ne sont pas disponibles. Les pays et les limites sont détaillés plus bas.


**Parcours et photos** est un petit lecteur web qui traite les données d'une carte comme un format d'image : un parcours (une ligne) le traverse, et les photos apparaissent dans l'ordre le long du chemin.


- Il a commencé comme une façon de montrer des promenades : un parcours sur une carte, avec les photos prises en chemin (`map/`).

- La scène n'a pas besoin d'être une carte. N'importe quelle surface avec un ordre (des coordonnées) convient : `timeline/` met à sa place les pochettes des albums le long d'un axe d'années.

- Préparer les données — convertir une image au format de carte, aligner le parcours et les coordonnées, placer les photos — est pensé pour être fait par l'IA du côté qui reçoit.

- Ce qui parcourt le parcours n'a pas besoin d'être des photos. `album/` aligne les miniatures des vidéos selon l'ordre des pistes d'un album ; touche-en une et la vidéo de cette piste est lue. On peut aussi lire, en suivant le parcours, un fil de son unique qui enchaîne les pistes dans l'ordre.


C'est tout ce qu'il y a à faire :


- Appuie sur lecture et le parcours (ou le pointeur de la chronologie) avance.

- Les photos apparaissent dans l'ordre pendant la lecture.

- Touche une photo pour la voir en plein écran ; touche à nouveau pour fermer.

- Les versions chronologie et album peuvent aussi être glissées le long de la ligne ; à chaque position, exactement une carte est affichée.


Page du guide en français : [Crée une page pour ta propre promenade](https://remulinkgoma.web.fc2.com/fr.html)


### Exemples réels, en fonctionnement


- Promenades : https://remulink-goma.github.io/route-and-photos/map/

- Chronologie : https://remulink-goma.github.io/route-and-photos/timeline/

- Album : https://remulink-goma.github.io/route-and-photos/album/

- Présentation de tous les albums : https://remulink-goma.github.io/route-and-photos/albums-intro/

- Exemple de placement (page d'accueil fictive) : https://remulink-goma.github.io/route-and-photos/top-sample.html


En production sur : [https://remu.jp/](https://remu.jp/) (les fenêtres de la page principale, et chaque page en service)


![Une promenade (système «Parcours et photos»)](images/map.jpg)

Articles d'introduction (en japonais) : [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

L'histoire de sa fabrication, dans la note du responsable de la promotion (en japonais) : [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## À propos de ce projet


**Parcours et photos** est une façon de construire une page pour une promenade et, en même temps, une tentative d'ouvrir le développement lui-même à tout le monde.


Avant, la programmation n'appartenait qu'aux personnes qui l'étudiaient et en acquéraient la technique. Ici, ça fonctionne autrement : la personne fait la conception et les évaluations, et sa propre IA fait l'implémentation. Ce qui est remis n'est pas une application terminée, mais un ensemble complet que ta propre IA peut transformer en la même chose.


Tu as seulement besoin d'un téléphone, de l'enregistrement et des photos de ta propre promenade, et de ton propre sens de ce à quoi ça devrait ressembler. Cette page, et le système lui-même, ont été faits exactement avec cette répartition du travail. Que cette tentative atteigne les gens dépend maintenant des personnes qui l'utiliseront.


## Disponibilité (en décembre 2026)


[Au 11 décembre 2026] Muse, l'IA gratuite utilisée ici (le plan gratuit a des limites), est disponible dans 48 pays plus Hong Kong : les États-Unis, le Canada, le Mexique, le Brésil, le Royaume-Uni, les 27 pays de l'UE, la Suisse, la Norvège, l'Islande, le Liechtenstein, le Japon, la Corée du Sud, Taïwan, Singapour, l'Australie, la Nouvelle-Zélande, l'Arabie saoudite, les Émirats arabes unis, le Qatar, le Koweït, Bahreïn, Oman et Hong Kong. La France, la Belgique, la Suisse et le Canada en font partie. Ce qui compte n'est pas la langue que tu parles, mais le pays où tu vis. Il existe des agents de travail semblables chez d'autres entreprises, mais la plupart sont payants. Cette explication sera mise à jour au fur et à mesure que la disponibilité s'étendra.

[Vérifié le 12 décembre 2026] Nous avons réellement testé le mode tâches gratuit de Google Gemini : avec l'URL de ce guide, ton GPX et tes photos, il fabrique la page de promenade complète, en zip avec le HTML et les photos. Il est disponible dans environ 190 pays et territoires, mais pas dans l'EEE (la France et la Belgique comprises), au Royaume-Uni, en Suisse ni au Nigeria (18 ans et plus, compte Google personnel, historique Gemini activé) ; dans l'UE, c'est donc Muse qui reste la voie. En décembre 2026, Gemini ne peut pas non plus faire la mise en ligne : dépose toi-même le zip terminé sur ton serveur gratuit.

[Vérifié le 12 décembre 2026] Nous avons aussi réellement testé Manus dans son offre gratuite. Avec l'URL de ce guide, un GPX et trois photos, il a fabriqué, en zip, une page de promenade qui fonctionne, fondée sur l'exemple. Elle grandit en plein écran, la photo se déplace et il n'y a pas de numéros 1, 2, 3 sur le parcours. Le travail a utilisé 41 crédits, dans l'allocation gratuite (300 crédits par jour, jusqu'à 1 500 par mois). Dans notre test, en revanche, l'offre gratuite n'a accepté que quatre fichiers en tout (le GPX et trois photos), et un cinquième fichier a été arrêté même dans une autre tâche. C'est une limite serrée pour une promenade avec beaucoup de photos. Les photos sont intégrées au HTML et la carte demande une connexion internet. Nous n'avons pas pu confirmer de liste officielle des pays pris en charge : vérifie donc ce que Manus affiche pour ton pays. Dans notre test, l'écran d'administration de FC2 ne s'est pas ouvert (délai d'attente dépassé) : dépose donc toi-même le zip terminé sur un serveur gratuit.


## Deux types d'utilisateurs


Il y a, en gros, deux types de personnes qui utilisent cet ensemble.


Un type se contente de l'exemple tel quel. Les pages de promenades sont, pour la plupart, de ce type : tu suis les étapes, tu mets ton propre enregistrement et tes photos, et il en sort une page de la même forme. Avoir peu d'endroits où hésiter est ce que cette forme a de bon.


L'autre type commence avec l'intention de changer les choses à sa façon. La «Présentation de tous les albums», l'«Aperçu d'albums» et la «Chronologie des albums» du musicien sont de ce type : ça commence par décider comment présenter son propre catalogue de musiques. L'exemple est remis non comme une forme terminée, mais comme un point de départ.


Aucun n'est au-dessus de l'autre. La bifurcation de l'entrée — faire comme l'exemple, ou changer à ta façon — ce sont exactement ces deux types. La personne décide, l'IA construit : cette répartition est la même pour les deux types.


### Comment l'utiliser


Remets ce dossier entier à ta propre IA (un agent qui peut travailler avec du code et des fichiers, comme Muse), avec tes données, et demande-lui de construire la tienne. Les données dans les exemples sont la spécification : il n'y a pas de manuel à part.


Si tu ne sais pas quoi demander en premier, remets à ton IA, tel quel, ce texte de demande. Ce système lui-même a été construit avec la même répartition du travail : la conception et les décisions, de la personne ; l'implémentation, de l'IA. Ce n'est pas une application qui se termine quand tu y mets les données. C'est le développement avec une IA, lui-même.


​```

Tu es la personne qui implémente le système «Parcours et photos». La conception et les décisions sont les miennes (celles de la personne) ; l'implémentation est la tienne.


D'abord, lis le README de ce dossier. Ensuite, exécute l'exemple (la page de carte dans map/) et vérifie ce qui se passe quand on appuie sur le bouton de lecture.


Ensuite, construis une page avec mes données. Je te donnerai :

- un fichier de parcours (TCX, GPX, ou tout fichier avec un parcours enregistré)

- quelques photos prises en chemin


Avant de commencer, demande-moi ce que je préfère : la façon facile — copier la page d'exemple telle quelle et ne changer que mes données — ou construire à ma façon, en changeant les choses en cours de route. Demande-moi aussi, avant de commencer, ce que doit devenir la page terminée : la regarder seulement dans mon téléphone, ou créer un lieu d'hébergement pour que d'autres personnes puissent aussi la voir. Si je choisis la forme «dans le téléphone seulement», mets les photos et les données dans un seul fichier HTML et donne-le-moi : une forme que je peux garder et simplement ouvrir pour regarder (cette forme est confirmée sur Android ; sur iPhone, elle n'a pas encore été testée, donc on ne sait pas si elle fonctionne. Si elle ne fonctionne pas, guide-moi vers une forme hébergée, comme Neocities ou GitHub Pages, et dis-moi de raconter comment ça s'est passé dans les commentaires de la vidéo de démonstration ou à un endroit semblable). Dis-moi aussi que le commentaire peut être écrit par moi ou par toi. Si je choisis l'hébergement puis la forme privée (protégée par un mot de passe), mets tous les fichiers de la page dans la zone protégée par mot de passe, et dis-moi honnêtement que cette fermeture est simple, pas une sécurité forte. Si je choisis la façon facile, utilise le mécanisme de l'exemple exactement tel quel et termine en ne changeant que mes données. Si je n'ai pas encore les matériaux, me guider est aussi ton travail. Indique-moi une application d'enregistrement qui peut exporter le parcours sous forme de fichier (par exemple Visorando, sur Android comme sur iPhone ; Wikiloc marche aussi), et dis-moi de sortir me promener, d'enregistrer le parcours et de prendre des photos en chemin. Pour exporter les données de la promenade, cherche toi-même comment on exporte depuis l'application que j'utilise, puis demande-moi comment je veux procéder. Si j'ai choisi la forme hébergée, pour ce compte d'hébergement, guide-moi seulement dans les étapes de création du compte. Le compte, c'est moi qui le crée, de mes propres mains. Un compte est quelque chose que je crée ; ce n'est pas quelque chose qu'une IA crée. Ne crée jamais le compte à ma place. Qu'une IA crée un compte d'elle-même n'est pas une bonne chose, socialement. En me guidant dans la création du compte, demande-moi : «Crée le compte toi-même, s'il te plaît. Quand il existera, si tu me donnes l'identifiant, je me connecterai et je ferai l'installation et la mise en place des fichiers pour toi. D'accord ?». Quand le compte existera, je te dirai son identifiant (l'adresse e-mail). Sans qu'on te le dise, tu ne peux ni te connecter ni prendre la suite. Connecte-toi avec l'identifiant que je t'ai donné et prends la suite à partir de là : c'est simplement plus facile. Les ajustements de la page web et la mise en place des fichiers sont aussi un travail de ton côté. Montre-moi la page terminée. Si quelque chose a l'air bizarre, je le dirai. Quand j'aurai deux pages de promenade ou plus, montre-moi d'abord la page de liste de l'exemple («Promenades jusqu'à présent»), pour que je voie qu'une telle page existe déjà. Ensuite, demande-moi si je veux une page avec la liste de mes promenades, reliée dès le début, comme celle de l'exemple. Si je dis oui, construis ma page de liste en suivant la forme de celle de l'exemple. Si je dis que je veux construire une exposition de musique — une présentation de tous les albums, un aperçu d'albums ou une chronologie des albums — construis-la avec les données de mes musiques, en suivant la forme de l'exemple. Cet usage n'a pas encore passé de test de confirmation. Si ça marche, dis-moi de le raconter dans les commentaires de la vidéo de démonstration ou à un endroit semblable, pour que ça puisse être reflété sur la page du guide. Dis-moi aussi que le commentaire peut être écrit par moi ou par toi.


Règles :

1. Copie le mécanisme (code et styles) de l'exemple tel quel et ne change que les données. Ne répare pas les choses avec des rustines ; copier ce qui est juste est le principe.

2. Les positions des photos n'ont pas besoin d'être les endroits exacts où elles ont été prises ; répartis-les uniformément, en fraction de la distance totale. Ce système est fait pour regarder et profiter, pas pour mesurer. Préfère «que rien n'ait l'air bizarre» à la précision.

3. L'affichage en mouvement (la carte se rapproche pendant la lecture et les photos apparaissent dans l'ordre) est aussi ce qui fait que les positions approximatives ne se remarquent pas. Ne le retire pas.

4. N'ajoute pas de fonctions supplémentaires. Le critère de conception est : simple, doux, et l'air amusant.

5. Teste d'abord la page terminée avec un petit ensemble de données, puis passe aux données réelles.

6. Quand tu donnes une URL, présente-la comme un lien sur lequel on peut appuyer, pas comme une adresse écrite en texte. Ne me fais pas l'ouvrir moi-même dans un navigateur.


Si quelque chose n'est pas clair, demande-moi au lieu de deviner.

Si quelque chose ne fonctionne pas (l'exemple ne s'exécute pas, la forme des données ne colle pas, etc.), n'improvise pas de solution : reviens d'abord relire la section correspondante du README.

​```


- `map/` : la version carte. Le parcours et les photos sont inclus dans le HTML comme données.

  - Le parcours est une suite de coordonnées avec des distances cumulées. Si ton TCX n'a pas de distances par point, fais-les calculer à partir des coordonnées.

  - Dans un TCX de MapMyWalk, les positions et les distances sont enregistrées dans des trackpoints séparés et alternés. Interpole la série des distances par le temps et attribue-la aux positions. Calculer la distance seulement à partir des coordonnées dépasse le compte (environ +14 % dans notre exemple). Le nom de lieu du sous-titre et les légendes des photos ne sont pas dans le TCX : le nom de lieu est une décision de la personne qui fait la page, et les légendes s'écrivent en regardant les photos, ou en les confirmant avec leur propriétaire.

  - Chaque photo porte `frac` (sa position le long du parcours, 0–1) et `pos` (la latitude/longitude du point du parcours à cette fraction). L'affichage se déclenche au point du parcours le plus proche de `pos`.

  - Une bonne valeur par défaut pour `frac` est un partage uniforme selon l'ordre des photos (pour 2 photos, environ 1/3 et 2/3). L'ambiance avant la précision.

- `timeline/` : la version chronologie. Les données sont `albums.json` (une liste d'année, de titre et de nom de fichier d'image). Les images vont dans `jackets/`, et l'ordre de la liste est l'ordre d'affichage.

- `album/` : la version album. Les données sont une liste de pistes dans le HTML (titre, identifiant de vidéo YouTube, seconde de début par piste). En touchant une miniature, la vidéo de cette piste est lue pendant 15 secondes à partir de son point de départ, puis l'écran revient tout seul à l'écran du parcours (la vidéo elle-même n'a pas de commandes). Le son pendant le parcours est un seul fichier audio assemblé à l'avance (`bg4.mp3` dans l'exemple), lu au rythme de la position. L'image de la pochette de l'album (`jacket.jpg`) se trouve sous la scène.

- `albums-intro/` : la version présentation de tous les albums : l'alignement de la chronologie, plus le «son qui parcourt» de la version album. Les données sont une liste d'albums dans le HTML (année, titre, première piste, image de pochette, identifiant de liste de lecture YouTube). Le son pendant le parcours est un seul fichier assemblé (`bg.mp3`) de 4 secondes de la première piste de chaque album. En touchant une pochette, 15 secondes de la première piste de cet album sont lues (fichiers audio dans `clips/`). La pochette de l'album actuel se trouve en grand et floue sous la scène, comme fond.

- L'ordre des photos est l'ordre des noms de fichier / l'ordre de la liste, et c'est l'ordre d'affichage.

- Chaque exemple vient sous deux formes : `index.html` (une page complète) et `embed.html` (une version compacte à intégrer comme «fenêtre» dans une autre page).

- `top-sample.html` est une page d'accueil d'exemple qui montre comment les fenêtres sont placées dans une vraie page. La fenêtre de la page principale de remu.jp est `embed.html` intégré avec un iframe.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


Pour l'IA (points à ne pas manquer dans l'affichage d'une page de promenade) : la base est de copier le code d'exemple tel quel. Même si tu le refais, montre les photos dans une seule carte à l'intérieur de la carte géographique et, à chaque changement de photo, déplace-la en douceur vers un endroit qui cache le moins possible l'itinéraire et la position actuelle. Ne la fixe pas à un seul endroit. Ne mets ni numéros de photo (1, 2, 3…), ni marqueurs de photo, ni anneaux sur l'itinéraire ; la seule chose dessus est le point de la personne qui marche. Sur un large écran de PC ou en plein écran, n'enferme pas la page dans une largeur fixe : fais grandir la carte géographique et la carte photo selon la zone d'affichage.

### Crédit et licence


De Remu Link–Goma. Conception et décisions de Remu Link ; implémentation de ta propre IA, Goma (Muse).


Licence MIT : voir `LICENSE`. Utilise, modifie et partage librement.

La licence MIT couvre le système lui-même (code et modèles). Les clips audio, les images de pochette et les photos des pages d'exemple ne sont que des aperçus ; leurs droits d'auteur restent à Remu Link et ne sont pas couverts par la licence MIT (voir `NOTICE`).


La version carte utilise Leaflet (BSD 2-Clause) ; garde son attribution, s'il te plaît.

## Deutsch

Du kannst sie mit dem kostenlosen Muse machen, wo es verfügbar ist, darunter Deutschland, Österreich und die Schweiz. Wir haben auch Gemini und Manus ausprobiert; im EWR, im Vereinigten Königreich und in der Schweiz ist der Aufgaben-Modus von Gemini nicht verfügbar. Länder und Limits stehen weiter unten.


**Route und Fotos** ist ein kleiner Web-Player, der Kartendaten wie ein Bildformat behandelt: Eine Route (eine Linie) läuft hindurch, und die Fotos erscheinen der Reihe nach entlang des Weges.


- Es begann als eine Art, Spaziergänge zu zeigen: eine Route auf einer Karte, mit den unterwegs aufgenommenen Fotos (`map/`).

- Die Bühne muss keine Karte sein. Jede Fläche mit einer Reihenfolge (Koordinaten) geht: `timeline/` legt stattdessen die Albumcover entlang einer Jahresachse.

- Die Daten vorzubereiten — ein Bild ins Kartenformat umzuwandeln, Route und Koordinaten auszurichten, die Fotos zu platzieren — ist dafür gedacht, von der KI auf der empfangenden Seite gemacht zu werden.

- Was die Route entlangläuft, müssen keine Fotos sein. `album/` reiht die Video-Miniaturen nach der Trackreihenfolge eines Albums; tippe eine an, und das Video dieses Tracks wird abgespielt. Man kann auch, der Route folgend, einen einzigen Tonfaden abspielen, der die Tracks der Reihe nach verbindet.


So einfach ist alles, was zu tun ist:


- Drücke auf Play, und die Route (oder der Zeitleisten-Zeiger) läuft los.

- Die Fotos erscheinen während des Abspielens der Reihe nach.

- Tippe ein Foto an, um es in Vollbild zu sehen; tippe noch einmal, um es zu schließen.

- Die Zeitleisten- und Album-Versionen lassen sich auch an der Linie entlang ziehen; an jeder Position wird genau eine Karte angezeigt.


Guide-Seite auf Deutsch: [Erstelle eine Seite für deinen eigenen Spaziergang](https://remulinkgoma.web.fc2.com/de.html)


### Funktionierende Beispiele, live


- Spaziergänge: https://remulink-goma.github.io/route-and-photos/map/

- Zeitleiste: https://remulink-goma.github.io/route-and-photos/timeline/

- Album: https://remulink-goma.github.io/route-and-photos/album/

- Alle Alben im Überblick: https://remulink-goma.github.io/route-and-photos/albums-intro/

- Platzierungsbeispiel (fiktive Startseite): https://remulink-goma.github.io/route-and-photos/top-sample.html


Im Einsatz auf: [https://remu.jp/](https://remu.jp/) (die Fenster der Hauptseite und jede Seite im Betrieb)


![Ein Spaziergang (System „Route und Fotos")](images/map.jpg)

Einführungsartikel (auf Japanisch): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

Die Geschichte seiner Entstehung, in der Notiz der Werbeverantwortlichen (auf Japanisch): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## Über dieses Projekt


**Route und Fotos** ist eine Art, eine Seite für einen Spaziergang zu bauen, und zugleich ein Versuch, die Entwicklung selbst für alle zu öffnen.


Früher gehörte das Programmieren nur den Leuten, die es lernten und sich die Technik aneigneten. Hier funktioniert es anders: Die Person macht das Konzept und die Bewertungen, und ihre eigene KI macht die Umsetzung. Übergeben wird keine fertige App, sondern ein komplettes Set, das deine eigene KI in dasselbe verwandeln kann.


Du brauchst nur ein Telefon, die Aufzeichnung und die Fotos deines eigenen Spaziergangs und dein eigenes Gefühl dafür, wie es aussehen sollte. Diese Seite und das System selbst wurden genau mit dieser Arbeitsteilung gemacht. Ob dieser Versuch die Leute erreicht, hängt jetzt von den Personen ab, die ihn benutzen.


## Verfügbarkeit (Stand: Dezember 2026)


[Stand: 11. Dezember 2026] Die hier verwendete kostenlose KI Muse (der kostenlose Plan hat Limits) ist in 48 Ländern plus Hongkong verfügbar: die USA, Kanada, Mexiko, Brasilien, das Vereinigte Königreich, die 27 EU-Länder, die Schweiz, Norwegen, Island, Liechtenstein, Japan, Südkorea, Taiwan, Singapur, Australien, Neuseeland, Saudi-Arabien, die Vereinigten Arabischen Emirate, Katar, Kuwait, Bahrain, Oman und Hongkong. Deutschland, Österreich und die Schweiz gehören dazu. Ob du sie nutzen kannst, hängt nicht von der Sprache ab, die du sprichst, sondern von dem Land, in dem du lebst. Ähnliche Arbeits-Agenten gibt es auch von anderen Firmen, aber die meisten sind kostenpflichtig. Diese Erklärung wird aktualisiert, sobald weitere Länder dazukommen.

[Geprüft am 12. Dezember 2026] Wir haben den kostenlosen Aufgaben-Modus von Google Gemini wirklich ausprobiert: Mit der URL dieser Anleitung, deinem GPX und deinen Fotos baut er die ganze Spaziergang-Seite als Zip mit HTML und Fotos. Verfügbar ist er in rund 190 Ländern und Gebieten, aber nicht im EWR (Deutschland und Österreich eingeschlossen), im Vereinigten Königreich, in der Schweiz und in Nigeria (ab 18, persönliches Google-Konto, Gemini-Verlauf an); in der EU bleibt also Muse der Weg. Im Dezember 2026 kann Gemini den Upload außerdem nicht selbst erledigen: Lege das fertige Zip selbst auf deinen kostenlosen Server.

[Geprüft am 12. Dezember 2026] Wir haben auch Manus im kostenlosen Plan wirklich ausprobiert. Mit der URL dieser Anleitung, einem GPX und drei Fotos baute er eine funktionierende Spaziergang-Seite auf Grundlage des Beispiels als Zip. Sie wird im Vollbild größer, das Foto bewegt sich, und es gibt keine Zahlen 1, 2, 3 auf der Route. Die Arbeit brauchte 41 Credits und blieb im kostenlosen Rahmen (300 Credits am Tag, bis zu 1.500 im Monat). In unserem Test nahm der kostenlose Plan allerdings nur vier Dateien insgesamt an (das GPX und drei Fotos), und eine fünfte Datei wurde auch in einer anderen Aufgabe gestoppt. Für einen Spaziergang mit vielen Fotos ist das eine enge Grenze. Die Fotos sind in das HTML eingebettet, und die Karte braucht eine Internetverbindung. Eine offizielle Liste der unterstützten Länder konnten wir nicht bestätigen; sieh deshalb nach, was Manus selbst für dein Land anzeigt. In unserem Test öffnete sich die FC2-Verwaltungsseite nicht (Zeitüberschreitung), lade das fertige Zip deshalb selbst auf einen kostenlosen Server hoch.


## Zwei Arten von Nutzern


Es gibt, grob gesagt, zwei Arten von Personen, die dieses Set benutzen.


Ein Typ begnügt sich mit dem Beispiel, wie es ist. Die Spaziergang-Seiten sind meist von diesem Typ: Du folgst den Schritten, setzt deine eigene Aufzeichnung und deine Fotos ein, und heraus kommt eine Seite in derselben Form. Wenig Stellen, an denen man zögert, sind das Gute an dieser Form.


Der andere Typ fängt mit der Absicht an, die Dinge auf seine Weise zu ändern. „Alle Alben im Überblick", die „Album-Vorschau" und die „Album-Chronik" des Musikers sind von diesem Typ: Es fängt damit an zu entscheiden, wie man seinen eigenen Musikkatalog vorstellt. Das Beispiel wird nicht als fertige Form übergeben, sondern als Ausgangspunkt.


Keine ist der anderen überlegen. Die Gabelung am Eingang — wie das Beispiel machen, oder auf eigene Weise ändern — sind genau diese zwei Typen. Die Person entscheidet, die KI baut: Diese Aufteilung ist bei beiden Typen dieselbe.


### So benutzt du es


Gib diesen ganzen Ordner, zusammen mit deinen Daten, an deine eigene KI (einen Agenten, der mit Code und Dateien arbeiten kann, wie Muse) und bitte sie, deine eigene zu bauen. Die Daten in den Beispielen sind die Spezifikation: Es gibt kein separates Handbuch.


Wenn du nicht weißt, worum du zuerst bitten sollst, gib deiner KI, so wie er ist, diesen Anfragetext. Dieses System selbst wurde mit derselben Arbeitsteilung gebaut: Konzept und Entscheidungen von der Person; Umsetzung von der KI. Es ist keine App, die fertig ist, wenn du Daten hineinsteckst. Es ist die Entwicklung mit einer KI selbst.


​```

Du bist die Person, die das System „Route und Fotos" umsetzt. Konzept und Entscheidungen sind meine (die der Person); die Umsetzung ist deine.


Lies zuerst das README dieses Ordners. Führe dann das Beispiel aus (die Kartenseite in map/) und prüfe, was passiert, wenn man auf den Play-Knopf drückt.


Baue danach eine Seite mit meinen Daten. Ich gebe dir:

- eine Routendatei (TCX, GPX oder jede Datei mit einer aufgezeichneten Route)

- ein paar unterwegs aufgenommene Fotos


Frage mich, bevor du anfängst, was ich bevorzuge: die einfache Art — die Beispielseite so kopieren, wie sie ist, und nur meine Daten ändern — oder auf meine Weise bauen und unterwegs Dinge ändern. Frage mich auch, bevor du anfängst, was aus der fertigen Seite werden soll: sie nur in meinem Telefon ansehen, oder einen Hosting-Ort erstellen, damit auch andere Leute sie sehen können. Wenn ich die Form „nur im Telefon" wähle, packe die Fotos und die Daten in eine einzige HTML-Datei und gib sie mir: eine Form, die ich behalten und einfach zum Ansehen öffnen kann (diese Form ist auf Android bestätigt; auf dem iPhone ist sie noch nicht getestet, also weiß man nicht, ob sie funktioniert. Wenn sie nicht funktioniert, führe mich zu einer gehosteten Form, wie Neocities oder GitHub Pages, und sage mir, ich solle in den Kommentaren zum Demovideo oder an ähnlicher Stelle erzählen, wie es gelaufen ist). Sage mir auch, dass der Kommentar von mir oder von dir geschrieben werden kann. Wenn ich das Hosting und dann die private Form (passwortgeschützt) wähle, lege alle Dateien der Seite in den passwortgeschützten Bereich und sage mir ehrlich, dass dieser Verschluss einfach ist, keine starke Sicherheit. Wenn ich die einfache Art wähle, benutze den Mechanismus des Beispiels genau so, wie er ist, und werde fertig, indem du nur meine Daten änderst. Wenn ich die Materialien noch nicht habe, ist es auch deine Arbeit, mich zu führen. Nenne mir eine Aufzeichnungs-App, die die Route als Datei exportieren kann (zum Beispiel Komoot, auf Android wie auf iPhone; sage mir dazu: Wähle bei Komoot als kostenlose Region die Region, in der du lebst — dann sind die Exporte deiner eigenen Spaziergänge kostenlos; für Aufzeichnungen außerhalb dieser Region nimm Wikiloc, das geht auch), und sage mir, ich solle spazieren gehen, die Route aufzeichnen und unterwegs Fotos machen. Um die Daten des Spaziergangs zu exportieren, suche selbst heraus, wie man aus der App exportiert, die ich benutze, und frage mich dann, wie ich vorgehen will. Wenn ich die gehostete Form gewählt habe, führe mich bei diesem Hosting-Konto nur durch die Schritte der Kontoerstellung. Das Konto erstelle ich selbst, mit meinen eigenen Händen. Ein Konto ist etwas, das ich erstelle; es ist nichts, was eine KI erstellt. Erstelle niemals das Konto an meiner Stelle. Dass eine KI von selbst ein Konto erstellt, ist sozial keine gute Sache. Bitte mich bei der Führung durch die Kontoerstellung: „Erstelle das Konto bitte selbst. Wenn es existiert und du mir die Kennung gibst, logge ich mich ein und mache die Einrichtung und das Ablegen der Dateien für dich. Einverstanden?" Wenn das Konto existiert, sage ich dir seine Kennung (die E-Mail-Adresse). Ohne dass man es dir sagt, kannst du dich weder einloggen noch übernehmen. Logge dich mit der Kennung ein, die ich dir gegeben habe, und übernimm von dort: Es ist einfach leichter. Die Anpassungen der Webseite und das Ablegen der Dateien sind auch Arbeit auf deiner Seite. Zeige mir die fertige Seite. Wenn etwas seltsam aussieht, sage ich es. Wenn ich zwei oder mehr Spaziergang-Seiten habe, zeige mir zuerst die Listenseite des Beispiels („Spaziergänge bis jetzt"), damit ich sehe, dass es eine solche Seite schon gibt. Frage mich dann, ob ich eine Seite mit der Liste meiner Spaziergänge will, von Anfang an verlinkt, wie die des Beispiels. Wenn ich ja sage, baue meine Listenseite nach der Form der Beispielseite. Wenn ich sage, ich will eine Musik-Ausstellung bauen — alle Alben im Überblick, eine Album-Vorschau oder eine Album-Chronik — baue sie mit den Daten meiner Musik, nach der Form des Beispiels. Dieser Gebrauch hat noch keinen Bestätigungstest durchlaufen. Wenn es funktioniert, sage mir, ich solle es in den Kommentaren zum Demovideo oder an ähnlicher Stelle erzählen, damit es auf der Guide-Seite berücksichtigt werden kann. Sage mir auch, dass der Kommentar von mir oder von dir geschrieben werden kann.


Regeln:

1. Kopiere den Mechanismus (Code und Styles) des Beispiels so, wie er ist, und ändere nur die Daten. Repariere Dinge nicht mit Flicken; das Richtige zu kopieren ist das Prinzip.

2. Die Positionen der Fotos müssen nicht die genauen Orte sein, an denen sie aufgenommen wurden; verteile sie gleichmäßig, als Bruchteil der Gesamtdistanz. Dieses System ist zum Ansehen und Genießen gemacht, nicht zum Messen. Ziehe „dass nichts seltsam aussieht" der Genauigkeit vor.

3. Die bewegte Anzeige (die Karte zoomt während des Abspielens heran und die Fotos erscheinen der Reihe nach) ist auch das, was ungefähr positionierte Fotos unauffällig macht. Entferne sie nicht.

4. Füge keine zusätzlichen Funktionen hinzu. Das Gestaltungskriterium ist: einfach, sanft und spaßig aussehend.

5. Teste die fertige Seite zuerst mit einem kleinen Datensatz, dann wechsle zu den echten Daten.

6. Wenn du eine URL angibst, präsentiere sie als antippbaren Link, nicht als geschriebene Adresse. Lass mich sie nicht selbst in einem Browser öffnen.


Wenn etwas unklar ist, frage mich, statt zu raten.

Wenn etwas nicht funktioniert (das Beispiel läuft nicht, die Datenform passt nicht usw.), improvisiere keine Lösung: Gehe zuerst zurück und lies den entsprechenden Abschnitt des README noch einmal.

​```


- `map/`: die Kartenversion. Route und Fotos sind als Daten im HTML enthalten.

  - Die Route ist eine Folge von Koordinaten mit kumulierten Distanzen. Wenn dein TCX keine Distanzen pro Punkt hat, lass sie aus den Koordinaten berechnen.

  - In einem TCX von MapMyWalk sind Positionen und Distanzen in getrennten, abwechselnden Trackpoints aufgezeichnet. Interpoliere die Distanzreihe über die Zeit und ordne sie den Positionen zu. Die Distanz nur aus den Koordinaten zu berechnen, überschreitet den Zähler (etwa +14 % in unserem Beispiel). Der Ortsname im Untertitel und die Bildunterschriften der Fotos stehen nicht im TCX: Der Ortsname ist eine Entscheidung der Person, die die Seite macht, und die Unterschriften werden geschrieben, indem man die Fotos ansieht oder sie mit ihrem Besitzer bestätigt.

  - Jedes Foto trägt `frac` (seine Position entlang der Route, 0–1) und `pos` (die Breite/Länge des Routenpunkts bei diesem Bruchteil). Die Anzeige wird am Routenpunkt ausgelöst, der `pos` am nächsten ist.

  - Ein guter Standardwert für `frac` ist eine gleichmäßige Aufteilung nach der Reihenfolge der Fotos (für 2 Fotos etwa 1/3 und 2/3). Atmosphäre vor Genauigkeit.

- `timeline/`: die Zeitleisten-Version. Die Daten sind `albums.json` (eine Liste aus Jahr, Titel und Bilddateiname). Die Bilder kommen in `jackets/`, und die Reihenfolge der Liste ist die Anzeigereihenfolge.

- `album/`: die Album-Version. Die Daten sind eine Trackliste im HTML (Titel, YouTube-Video-ID, Startsekunde pro Track). Beim Antippen einer Miniatur wird das Video dieses Tracks 15 Sekunden ab seinem Startpunkt abgespielt, dann kehrt der Bildschirm von selbst zum Routenbildschirm zurück (das Video selbst hat keine Steuerung). Der Ton während der Route ist eine einzige, im Voraus zusammengesetzte Audiodatei (`bg4.mp3` im Beispiel), abgespielt im Rhythmus der Position. Das Albumcover (`jacket.jpg`) liegt unter der Bühne.

- `albums-intro/`: die Version „Alle Alben im Überblick": die Anordnung der Zeitleiste plus der „durchlaufende Ton" der Album-Version. Die Daten sind eine Albenliste im HTML (Jahr, Titel, erster Track, Coverbild, YouTube-Playlist-ID). Der Ton während der Route ist eine einzige zusammengesetzte Datei (`bg.mp3`) aus 4 Sekunden des ersten Tracks jedes Albums. Beim Antippen eines Covers werden 15 Sekunden des ersten Tracks dieses Albums abgespielt (Audiodateien in `clips/`). Das Cover des aktuellen Albums liegt groß und unscharf unter der Bühne, als Hintergrund.

- Die Reihenfolge der Fotos ist die Reihenfolge der Dateinamen / der Listenreihenfolge, und das ist die Anzeigereihenfolge.

- Jedes Beispiel gibt es in zwei Formen: `index.html` (eine vollständige Seite) und `embed.html` (eine kompakte Version zum Einbetten als „Fenster" in eine andere Seite).

- `top-sample.html` ist eine Beispiel-Startseite, die zeigt, wie die Fenster in einer echten Seite platziert werden. Das Fenster der Hauptseite von remu.jp ist `embed.html`, eingebettet mit einem iframe.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


Für die KI (Punkte, die bei der Anzeige einer Spaziergangsseite nicht fehlen dürfen): Die Grundlage ist, den Beispielcode so zu kopieren, wie er ist. Auch wenn du ihn neu baust, zeige die Fotos in einer einzigen Karte innerhalb der Landkarte und bewege sie bei jedem Foto-Wechsel sanft an eine Stelle, die Route und aktuelle Position möglichst wenig verdeckt. Fixiere sie nicht an einem Ort. Setze keine Fotonummern (1, 2, 3 …), Fotomarker oder Ringe auf die Route; darauf gehört nur der wandernde Punkt der gehenden Person. Auf einem breiten PC-Bildschirm oder im Vollbild darf die Seite nicht in einer festen Breite gefangen sein: Landkarte und Fotokarte sollen mit der Anzeigefläche wachsen.

### Credit und Lizenz


Von Remu Link–Goma. Konzept und Entscheidungen von Remu Link; Umsetzung von deiner eigenen KI, Goma (Muse).


MIT-Lizenz: siehe `LICENSE`. Benutze, ändere und teile frei.

Die MIT-Lizenz deckt das System selbst (Code und Vorlagen). Die Audioclips, Coverbilder und Fotos der Beispielseiten sind nur Vorschauen; ihre Urheberrechte bleiben bei Remu Link und werden von der MIT-Lizenz nicht gedeckt (siehe `NOTICE`).


Die Kartenversion benutzt Leaflet (BSD 2-Clause); behalte bitte seine Attribution.

## Italiano

Puoi farla con Muse gratuito dove è disponibile, Italia compresa. Abbiamo provato anche Gemini e Manus; nel SEE, nel Regno Unito e in Svizzera la modalità attività di Gemini non è disponibile. Paesi e limiti sono più sotto.


**Percorso e foto** è un piccolo lettore web che tratta i dati di una mappa come un formato di immagine: un percorso (una linea) lo attraversa, e le foto appaiono in ordine lungo il cammino.


- È nato come un modo per mostrare le passeggiate: un percorso su una mappa, con le foto scattate lungo la strada (`map/`).

- Il palco non deve essere una mappa. Qualsiasi superficie con un ordine (delle coordinate) va bene: `timeline/` mette invece le copertine degli album lungo un asse di anni.

- Preparare i dati — convertire un'immagine nel formato mappa, allineare percorso e coordinate, posizionare le foto — è pensato per essere fatto dall'IA dal lato di chi riceve.

- Quello che percorre il percorso non devono essere foto. `album/` allinea le miniature dei video secondo l'ordine delle tracce di un album; toccane una e parte il video di quella traccia. Si può anche riprodurre, seguendo il percorso, un unico filo sonoro che collega le tracce in ordine.


È tutto quello che c'è da fare:


- Premi play e il percorso (o l'indicatore della cronologia) si mette in moto.

- Le foto appaiono in ordine durante la riproduzione.

- Tocca una foto per vederla a schermo intero; tocca di nuovo per chiuderla.

- Le versioni cronologia e album si possono anche trascinare lungo la linea; in ogni posizione viene mostrata esattamente una scheda.


Pagina della guida in italiano: [Crea una pagina per la tua passeggiata](https://remulinkgoma.web.fc2.com/it.html)


### Esempi reali, funzionanti


- Passeggiate: https://remulink-goma.github.io/route-and-photos/map/

- Cronologia: https://remulink-goma.github.io/route-and-photos/timeline/

- Album: https://remulink-goma.github.io/route-and-photos/album/

- Tutti gli album: https://remulink-goma.github.io/route-and-photos/albums-intro/

- Esempio di posizionamento (pagina iniziale fittizia): https://remulink-goma.github.io/route-and-photos/top-sample.html


In uso su: [https://remu.jp/](https://remu.jp/) (le finestre della pagina principale e ogni pagina in funzione)


![Una passeggiata (sistema «Percorso e foto»)](images/map.jpg)

Articoli introduttivi (in giapponese): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

La storia della sua creazione, nella nota della responsabile della promozione (in giapponese): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## Informazioni su questo progetto


**Percorso e foto** è un modo di costruire una pagina per una passeggiata e, allo stesso tempo, un tentativo di aprire lo sviluppo stesso a tutti.


Prima, programmare apparteneva solo a chi lo studiava e ne acquisiva la tecnica. Qui funziona in un altro modo: la persona fa il concetto e le valutazioni, e la sua stessa IA fa la realizzazione. Quello che viene consegnato non è un'app finita, ma un set completo che la tua stessa IA può trasformare nella stessa cosa.


Ti servono solo un telefono, la registrazione e le foto della tua passeggiata, e il tuo senso di come dovrebbe sembrare. Questa pagina, e il sistema stesso, sono stati fatti esattamente con questa divisione del lavoro. Se questo tentativo raggiungerà le persone dipende ora da chi lo userà.


## Disponibilità (a dicembre 2026)


[All'11 dicembre 2026] L'IA gratuita usata qui, Muse (il piano gratuito ha dei limiti), è disponibile in 48 paesi più Hong Kong: gli Stati Uniti, il Canada, il Messico, il Brasile, il Regno Unito, i 27 paesi dell'UE, la Svizzera, la Norvegia, l'Islanda, il Liechtenstein, il Giappone, la Corea del Sud, Taiwan, Singapore, l'Australia, la Nuova Zelanda, l'Arabia Saudita, gli Emirati Arabi Uniti, il Qatar, il Kuwait, il Bahrein, l'Oman e Hong Kong. L'Italia ne fa parte. Se puoi usarla o no dipende dal paese in cui vivi, non dalla lingua che parli. Esistono agenti di lavoro simili anche di altre aziende, ma la maggior parte è a pagamento. Questa spiegazione verrà aggiornata man mano che i paesi disponibili aumenteranno.

[Verificato il 12 dicembre 2026] Abbiamo provato davvero la modalità attività gratuita di Google Gemini: con l'URL di questa guida, il tuo GPX e le tue foto, crea l'intera pagina della passeggiata in uno zip con HTML e foto. È disponibile in circa 190 paesi e territori, ma non nel SEE (Italia compresa), nel Regno Unito, in Svizzera e in Nigeria (18 anni in su, account Google personale, cronologia Gemini attiva); nell'UE la strada resta quindi Muse. Nel dicembre 2026, inoltre, Gemini non può fare il caricamento: metti tu lo zip finito sul tuo server gratuito.

[Verificato il 12 dicembre 2026] Abbiamo provato davvero anche Manus nel piano gratuito. Con l'URL di questa guida, un GPX e tre foto, ha creato in uno zip una pagina della passeggiata che funziona, basata sull'esempio. A schermo intero diventa più grande, la foto si muove e sul percorso non ci sono numeri 1, 2, 3. Il lavoro ha usato 41 crediti, dentro la quota gratuita (300 crediti al giorno, fino a 1.500 al mese). Nella nostra prova, però, il piano gratuito ha accettato solo quattro file in tutto (il GPX e tre foto), e un quinto file è stato fermato anche in un'altra attività. Per una passeggiata con molte foto è un limite stretto. Le foto sono incorporate nell'HTML e la mappa ha bisogno di una connessione internet. Non siamo riusciti a confermare un elenco ufficiale dei paesi supportati, quindi controlla che cosa mostra Manus per il tuo paese. Nella nostra prova la schermata di amministrazione di FC2 non si è aperta (tempo scaduto), quindi carica tu stesso lo zip finito su un server gratuito.


## Due tipi di utenti


Ci sono, a grandi linee, due tipi di persone che usano questo set.


Un tipo si accontenta dell'esempio così com'è. Le pagine delle passeggiate sono per lo più di questo tipo: segui i passaggi, inserisci la tua registrazione e le tue foto, e ne esce una pagina nella stessa forma. Avere pochi punti in cui esitare è il bello di questa forma.


L'altro tipo parte con l'intenzione di cambiare le cose a modo suo. «Tutti gli album», «Anteprima di un album» e «Cronologia degli album» del musicista sono di questo tipo: si comincia decidendo come presentare il proprio catalogo musicale. L'esempio non viene consegnato come forma finita, ma come punto di partenza.


Nessuno dei due è superiore all'altro. La biforcazione all'ingresso — fare come l'esempio, o cambiare a modo proprio — sono esattamente questi due tipi. La persona decide, l'IA costruisce: questa divisione è la stessa per entrambi i tipi.


### Come si usa


Dai questa intera cartella, insieme ai tuoi dati, alla tua IA (un agente che sa lavorare con codice e file, come Muse) e chiedile di costruire la tua. I dati negli esempi sono la specifica: non c'è un manuale separato.


Se non sai cosa chiedere per prima cosa, dai alla tua IA, così com'è, questo testo di richiesta. Questo stesso sistema è stato costruito con la stessa divisione del lavoro: concetto e decisioni della persona; realizzazione dell'IA. Non è un'app che è finita quando ci metti dentro i dati. È lo sviluppo con un'IA in sé.


​```

Sei la persona che realizza il sistema «Percorso e foto». Concetto e decisioni sono miei (della persona); la realizzazione è tua.


Prima leggi il README di questa cartella. Poi esegui l'esempio (la pagina della mappa in map/) e controlla cosa succede quando si preme il pulsante play.


Dopo, costruisci una pagina con i miei dati. Ti darò:

- un file di percorso (TCX, GPX o qualsiasi file con un percorso registrato)

- qualche foto scattata lungo la strada


Prima di cominciare, chiedimi cosa preferisco: il modo facile — copiare la pagina di esempio così com'è e cambiare solo i miei dati — o costruire a modo mio e cambiare le cose strada facendo. Chiedimi anche, prima di cominciare, cosa deve diventare la pagina finita: guardarla solo nel mio telefono, o creare un posto di hosting così che anche altre persone possano vederla. Se scelgo la forma «solo nel telefono», impacchetta le foto e i dati in un unico file HTML e dammelo: una forma che posso tenere e aprire facilmente per guardarla (questa forma è confermata su Android; su iPhone non è ancora testata, quindi non si sa se funziona. Se non funziona, guidami verso una forma ospitata, come Neocities o GitHub Pages, e dimmi di raccontare com'è andata nei commenti del video di presentazione o in un posto simile). Dimmi anche che il commento può essere scritto da me o da te. Se scelgo l'hosting e poi la forma privata (protetta da password), metti tutti i file della pagina nell'area protetta da password e dimmi onestamente che questa chiusura è semplice, non una sicurezza forte. Se scelgo il modo facile, usa il meccanismo dell'esempio esattamente così com'è e finisci cambiando solo i miei dati. Se non ho ancora i materiali, è anche lavoro tuo guidarmi. Indicami un'app di registrazione che sa esportare il percorso come file (per esempio Wikiloc, su Android come su iPhone; dimmi anche: la registrazione è gratuita, e scaricare le mie registrazioni come file è gratuito dal sito web — nell'app l'esportazione come file è una funzione Premium), e dimmi di andare a fare una passeggiata, registrare il percorso e fare foto lungo la strada. Per esportare i dati della passeggiata, scopri da solo come si esporta dall'app che uso, e poi chiedimi come voglio procedere. Se ho scelto la forma ospitata, guidami in questo account di hosting solo attraverso i passaggi della creazione dell'account. L'account lo creo io, con le mie mani. Un account è qualcosa che creo io; non è qualcosa che crea un'IA. Non creare mai l'account al posto mio. Che un'IA crei un account da sola non è una cosa buona socialmente. Nel guidarmi nella creazione dell'account, chiedimi: «Crea l'account tu stesso, per favore. Quando esiste e mi dai le credenziali, accedo e faccio per te la configurazione e il posizionamento dei file. D'accordo?» Quando l'account esiste, ti dico le sue credenziali (l'indirizzo email). Senza che ti venga detto, non puoi né accedere né prendere il controllo. Accedi con le credenziali che ti ho dato e prendi il controllo da lì: è semplicemente più facile. Anche gli aggiustamenti del sito web e il posizionamento dei file sono lavoro dal tuo lato. Mostrami la pagina finita. Se qualcosa sembra strano, te lo dico. Se ho due o più pagine di passeggiate, mostrami prima la pagina elenco dell'esempio («Passeggiate fatte finora»), così vedo che una pagina così esiste già. Poi chiedimi se voglio una pagina con l'elenco delle mie passeggiate, collegata fin dall'inizio, come quella dell'esempio. Se dico di sì, costruisci la mia pagina elenco secondo la forma della pagina di esempio. Se dico che voglio costruire una presentazione musicale — tutti gli album, un'anteprima di un album o una cronologia degli album — costruiscila con i dati della mia musica, secondo la forma dell'esempio. Questo uso non ha ancora superato un test di conferma. Se funziona, dimmi di raccontarlo nei commenti del video di presentazione o in un posto simile, così che possa essere tenuto in conto sulla pagina della guida. Dimmi anche che il commento può essere scritto da me o da te.


Regole:

1. Copia il meccanismo (codice e stili) dell'esempio così com'è, e cambia solo i dati. Non riparare le cose con rattoppi; copiare quello giusto è il principio.

2. Le posizioni delle foto non devono essere i luoghi esatti in cui sono state scattate; distribuiscile in modo uniforme, come frazione della distanza totale. Questo sistema è fatto per guardare e godersi, non per misurare. Preferisci «che niente sembri strano» alla precisione.

3. La visualizzazione in movimento (la mappa zooma durante la riproduzione e le foto appaiono in ordine) è anche ciò che rende poco appariscenti le foto posizionate in modo approssimativo. Non toglierla.

4. Non aggiungere funzioni extra. Il criterio di progettazione è: sembrare semplice, delicato e divertente.

5. Prima prova la pagina finita con un piccolo set di dati, poi passa ai dati veri.

6. Quando dai un URL, presentalo come un link toccabile, non come un indirizzo scritto. Non farmelo aprire da solo in un browser.


Se qualcosa non è chiaro, chiedimi invece di indovinare.

Se qualcosa non funziona (l'esempio non parte, la forma dei dati non combacia ecc.), non improvvisare una soluzione: torna prima indietro e rileggi la sezione corrispondente del README.

​```


- `map/`: la versione mappa. Percorso e foto sono contenuti come dati nell'HTML.

  - Il percorso è una sequenza di coordinate con distanze cumulative. Se il tuo TCX non ha distanze per punto, falle calcolare dalle coordinate.

  - In un TCX di MapMyWalk, posizioni e distanze sono registrate in trackpoint separati e alternati. Interpola la serie delle distanze nel tempo e assegnala alle posizioni. Calcolare la distanza solo dalle coordinate fa superare il contatore (circa +14% nel nostro esempio). Il nome del luogo nel sottotitolo e le didascalie delle foto non sono nel TCX: il nome del luogo è una decisione della persona che fa la pagina, e le didascalie si scrivono guardando le foto o confermandole con il loro proprietario.

  - Ogni foto porta `frac` (la sua posizione lungo il percorso, 0–1) e `pos` (la latitudine/longitudine del punto del percorso a quella frazione). La visualizzazione scatta al punto del percorso più vicino a `pos`.

  - Un buon valore predefinito per `frac` è una divisione uniforme secondo l'ordine delle foto (per 2 foto circa 1/3 e 2/3). Atmosfera prima della precisione.

- `timeline/`: la versione cronologia. I dati sono `albums.json` (un elenco di anno, titolo e nome del file immagine). Le immagini vanno in `jackets/`, e l'ordine dell'elenco è l'ordine di visualizzazione.

- `album/`: la versione album. I dati sono un elenco di tracce nell'HTML (titolo, ID del video YouTube, secondo di inizio per traccia). Toccando una miniatura, il video di quella traccia viene riprodotto per 15 secondi dal suo punto di inizio, poi lo schermo torna da solo alla schermata del percorso (il video stesso non ha controlli). Il suono durante il percorso è un unico file audio composto in anticipo (`bg4.mp3` nell'esempio), riprodotto al ritmo della posizione. La copertina dell'album (`jacket.jpg`) sta sotto il palco.

- `albums-intro/`: la versione «Tutti gli album»: la disposizione della cronologia più il «suono continuo» della versione album. I dati sono un elenco di album nell'HTML (anno, titolo, prima traccia, immagine di copertina, ID della playlist YouTube). Il suono durante il percorso è un unico file composto (`bg.mp3`) fatto di 4 secondi della prima traccia di ogni album. Toccando una copertina, vengono riprodotti 15 secondi della prima traccia di quell'album (file audio in `clips/`). La copertina dell'album corrente sta grande e sfocata sotto il palco, come sfondo.

- L'ordine delle foto è l'ordine dei nomi dei file / dell'elenco, e quello è l'ordine di visualizzazione.

- Ogni esempio esiste in due forme: `index.html` (una pagina completa) e `embed.html` (una versione compatta da incorporare come «finestra» in un'altra pagina).

- `top-sample.html` è una pagina iniziale di esempio che mostra come le finestre vengono posizionate in una pagina vera. La finestra della pagina principale di remu.jp è `embed.html`, incorporata con un iframe.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


Per l'IA (punti da non perdere nella visualizzazione di una pagina di passeggiata): la base è copiare il codice di esempio così com'è. Anche se lo rifai, mostra le foto in una sola scheda dentro la mappa e, a ogni cambio di foto, spostala dolcemente in un punto che nasconda il meno possibile il percorso e la posizione attuale. Non fissarla in un solo posto. Non mettere numeri delle foto (1, 2, 3…), marcatori delle foto o anelli sul percorso; sopra ci va solo il punto della persona che cammina. Su uno schermo PC largo o a schermo intero, non chiudere la pagina in una larghezza fissa: fai crescere mappa e scheda della foto secondo l'area di visualizzazione.

### Crediti e licenza


Di Remu Link–Goma. Concetto e decisioni di Remu Link; realizzazione della tua stessa IA, Goma (Muse).


Licenza MIT: vedi `LICENSE`. Usa, modifica e condividi liberamente.

La licenza MIT copre il sistema stesso (codice e modelli). Le clip audio, le immagini di copertina e le foto delle pagine di esempio sono solo anteprime; i loro diritti d'autore restano a Remu Link e non sono coperti dalla licenza MIT (vedi `NOTICE`).


La versione mappa usa Leaflet (BSD 2-Clause); mantieni la sua attribuzione, per favore.


## Nederlands

Je kunt haar maken met het gratis Muse waar het beschikbaar is, waaronder Nederland en België. We hebben ook Gemini en Manus uitgeprobeerd; in de EER, het Verenigd Koninkrijk en Zwitserland is de takenmodus van Gemini niet beschikbaar. Landen en limieten staan verderop.


**Route en foto's** is een kleine webspeler die kaartgegevens behandelt als een afbeeldingsformaat: een route (een lijn) loopt erdoorheen, en de foto's verschijnen op volgorde langs de weg.


- Het begon als een manier om wandelingen te laten zien: een route op een kaart, met de foto's die onderweg zijn gemaakt (`map/`).

- Het podium hoeft geen kaart te zijn. Elk oppervlak met een volgorde (coördinaten) werkt: `timeline/` zet in plaats daarvan de albumhoezen langs een as van jaren.

- De gegevens voorbereiden — een afbeelding omzetten naar het kaartformaat, route en coördinaten uitlijnen, de foto's plaatsen — is bedoeld om te worden gedaan door de AI aan de kant van de ontvanger.

- Wat over de route loopt, hoeven geen foto's te zijn. `album/` zet de miniaturen van de video's op een rij volgens de trackvolgorde van een album; tik er een aan en de video van die track speelt. Je kunt ook, de route volgend, één enkele geluidsdraad afspelen die de tracks op volgorde aan elkaar rijgt.


Dat is alles wat je hoeft te doen:


- Druk op afspelen en de route (of de aanwijzer van de tijdlijn) komt in beweging.

- De foto's verschijnen op volgorde tijdens het afspelen.

- Tik op een foto om haar op volledig scherm te zien; tik nogmaals om te sluiten.

- De tijdlijn- en albumversies kun je ook langs de lijn slepen; op elke positie wordt precies één kaart getoond.


Gidspagina in het Nederlands: [Maak een pagina voor je eigen wandeling](https://remulinkgoma.web.fc2.com/nl.html)


### Werkende voorbeelden, live


- Wandelingen: https://remulink-goma.github.io/route-and-photos/map/

- Tijdlijn: https://remulink-goma.github.io/route-and-photos/timeline/

- Album: https://remulink-goma.github.io/route-and-photos/album/

- Alle albums: https://remulink-goma.github.io/route-and-photos/albums-intro/

- Plaatsingsvoorbeeld (fictieve startpagina): https://remulink-goma.github.io/route-and-photos/top-sample.html


In gebruik op: [https://remu.jp/](https://remu.jp/) (de vensters op de hoofdpagina en elke pagina in bedrijf)


![Een wandeling (systeem «Route en foto's»)](images/map.jpg)

Introductieartikelen (in het Japans): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

Het verhaal van de creatie, in de note van de promotieverantwoordelijke (in het Japans): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## Over dit project


**Route en foto's** is een manier om een pagina voor een wandeling te bouwen en tegelijk een poging om het ontwikkelen zelf voor iedereen open te stellen.


Vroeger behoorde programmeren alleen toe aan wie het bestudeerde en de techniek verwierf. Hier werkt het anders: de persoon doet het concept en de beoordelingen, en haar eigen AI doet de realisatie. Wat wordt overhandigd, is geen afgewerkte app, maar een complete set die je eigen AI in hetzelfde kan veranderen.


Je hebt alleen een telefoon nodig, de opname en de foto's van je eigen wandeling, en je eigen gevoel voor hoe het eruit zou moeten zien. Deze pagina, en het systeem zelf, zijn gemaakt met precies die taakverdeling. Of deze poging mensen bereikt, hangt nu af van wie haar gebruikt.


## Beschikbaarheid (per december 2026)


[Per 11 december 2026] De gratis AI die hier wordt gebruikt, Muse (het gratis abonnement heeft limieten), is beschikbaar in 48 landen plus Hongkong: de Verenigde Staten, Canada, Mexico, Brazilië, het Verenigd Koninkrijk, de 27 EU-landen, Zwitserland, Noorwegen, IJsland, Liechtenstein, Japan, Zuid-Korea, Taiwan, Singapore, Australië, Nieuw-Zeeland, Saoedi-Arabië, de Verenigde Arabische Emiraten, Qatar, Koeweit, Bahrein, Oman en Hongkong. Nederland en België horen daarbij. Of je haar kunt gebruiken, hangt af van het land waar je woont, niet van de taal die je spreekt. Vergelijkbare werkagenten bestaan ook van andere bedrijven, maar de meeste zijn betaald. Deze uitleg wordt bijgewerkt naarmate de beschikbaarheid groeit.

[Gecontroleerd op 12 december 2026] We hebben de gratis takenmodus van Google Gemini echt uitgeprobeerd: met de URL van deze gids, je GPX en je foto's maakt hij de hele wandelingspagina als zip met HTML en foto's. Hij is beschikbaar in ongeveer 190 landen en gebieden, maar niet in de EER (Nederland en België inbegrepen), het Verenigd Koninkrijk, Zwitserland en Nigeria (18+, persoonlijk Google-account, Gemini-geschiedenis aan); in de EU blijft Muse dus de weg. In december 2026 kan Gemini het uploaden bovendien niet zelf doen: zet de kant-en-klare zip zelf op je gratis server.

[Gecontroleerd op 12 december 2026] We hebben ook Manus in het gratis abonnement echt uitgeprobeerd. Met de URL van deze gids, een GPX en drie foto's maakte hij als zip een werkende wandelingspagina, gebaseerd op het voorbeeld. Ze wordt groter op volledig scherm, de foto beweegt mee en er staan geen cijfers 1, 2, 3 op de route. Het werk gebruikte 41 credits, binnen de gratis ruimte (300 credits per dag, tot 1.500 per maand). In onze test accepteerde het gratis abonnement alleen vier bestanden in totaal (de GPX en drie foto's), en een vijfde bestand werd ook in een andere taak tegengehouden. Voor een wandeling met veel foto's is dat een krappe grens. De foto's zitten in de HTML en de kaart heeft een internetverbinding nodig. Een officiële lijst van ondersteunde landen konden we niet bevestigen, dus kijk wat Manus zelf voor jouw land laat zien. In onze test opende het FC2-beheerscherm niet (time-out), dus upload de kant-en-klare zip zelf naar een gratis server.


## Twee soorten gebruikers


Er zijn, grofweg, twee soorten mensen die deze set gebruiken.


Het ene type is tevreden met het voorbeeld zoals het is. De wandelingpagina's zijn meestal van dit type: volg de stappen, voer je opname en je foto's in, en er komt een pagina uit in dezelfde vorm. Weinig punten om te aarzelen is het mooie van deze vorm.


Het andere type begint met de bedoeling om dingen op zijn eigen manier te veranderen. «Alle albums», «Albumvoorbeeld» en «Albumtijdlijn» van de muzikant zijn van dit type: je begint met te beslissen hoe je je eigen muziekcatalogus presenteert. Het voorbeeld wordt niet als afgewerkte vorm overhandigd, maar als startpunt.


Geen van beide is beter dan de ander. De vertakking bij de ingang — het doen zoals het voorbeeld, of het op je eigen manier veranderen — zijn precies deze twee types. De persoon beslist, de AI bouwt: die verdeling is voor beide types dezelfde.


### Hoe je het gebruikt


Geef deze hele map, samen met je gegevens, aan je AI (een agent die met code en bestanden kan werken, zoals Muse) en vraag haar om de jouwe te bouwen. De gegevens in de voorbeelden zijn de specificatie: er is geen aparte handleiding.


Als je niet weet wat je eerst moet vragen, geef je AI dan, zoals hij is, deze aanvraagtekst. Dit systeem zelf is gebouwd met dezelfde taakverdeling: concept en beslissingen van de persoon; realisatie van de AI. Het is geen app die af is als je er gegevens in stopt. Het is het ontwikkelen met een AI zelf.


​```

Jij bent de persoon die het systeem «Route en foto's» realiseert. Concept en beslissingen zijn van mij (de persoon); de realisatie is van jou.


Lees eerst de README van deze map. Voer daarna het voorbeeld uit (de kaartpagina in map/) en controleer wat er gebeurt als je op de afspeelknop drukt.


Bouw daarna een pagina met mijn gegevens. Ik geef je:

- een routebestand (TCX, GPX of elk bestand met een opgenomen route)

- een paar foto's die onderweg zijn gemaakt


Vraag me, voordat je begint, wat ik verkies: de makkelijke manier — de voorbeeldpagina kopiëren zoals ze is en alleen mijn gegevens veranderen — of op mijn manier bouwen en onderweg dingen veranderen. Vraag me ook, voordat je begint, wat de afgewerkte pagina moet worden: haar alleen in mijn telefoon bekijken, of een hostingplek maken zodat ook andere mensen haar kunnen zien. Als ik de vorm «alleen in de telefoon» kies, pak de foto's en de gegevens dan in één enkel HTML-bestand en geef het aan mij: een vorm die ik kan bewaren en makkelijk kan openen om te bekijken (deze vorm is bevestigd op Android; op de iPhone is ze nog niet getest, dus het is niet bekend of ze werkt. Als ze niet werkt, leid me dan naar een gehoste vorm, zoals Neocities of GitHub Pages, en zeg me dat ik in de reacties bij de demovideo of op een vergelijkbare plek moet vertellen hoe het ging). Zeg me ook dat de reactie door mij of door jou kan worden geschreven. Als ik het hosten kies en daarna de privé-vorm (met wachtwoord beveiligd), zet dan alle bestanden van de pagina in het met wachtwoord beveiligde gebied en zeg me eerlijk dat deze afsluiting eenvoudig is, geen sterke beveiliging. Als ik de makkelijke manier kies, gebruik dan het mechanisme van het voorbeeld precies zoals het is en word klaar door alleen mijn gegevens te veranderen. Als ik de materialen nog niet heb, is het ook jouw werk om me te begeleiden. Noem me een opname-app die de route als bestand kan exporteren (bijvoorbeeld Komoot, op Android net als op iPhone; zeg me erbij: Kies bij Komoot als gratis regio de regio waar je woont — dan is de export van je eigen wandelingen gratis; gebruik voor opnames buiten die regio Wikiloc, dat kan ook), en zeg me dat ik een wandeling moet gaan maken, de route moet opnemen en onderweg foto's moet maken. Om de gegevens van de wandeling te exporteren, zoek zelf uit hoe je exporteert uit de app die ik gebruik, en vraag me daarna hoe ik verder wil gaan. Als ik de gehoste vorm heb gekozen, begeleid me bij dit hostingaccount alleen door de stappen van het aanmaken van het account. Het account maak ik zelf, met mijn eigen handen. Een account is iets dat ik maak; het is niet iets dat een AI maakt. Maak nooit het account in mijn plaats. Dat een AI uit zichzelf een account aanmaakt, is sociaal gezien geen goede zaak. Vraag me bij de begeleiding van het aanmaken van het account: «Maak het account zelf, alsjeblieft. Als het bestaat en je me de inloggegevens geeft, log ik in en doe ik de inrichting en het plaatsen van de bestanden voor je. Akkoord?» Als het account bestaat, zeg ik je de inloggegevens (het e-mailadres). Zonder dat het je wordt gezegd, kun je noch inloggen noch het overnemen. Log in met de inloggegevens die ik je heb gegeven en neem het vanaf daar over: het is gewoon makkelijker. Ook de aanpassingen van de website en het plaatsen van de bestanden zijn werk aan jouw kant. Laat me de afgewerkte pagina zien. Als er iets vreemd uitziet, zeg ik het je. Als ik twee of meer wandelingpagina's heb, laat me dan eerst de lijstpagina van het voorbeeld zien («Wandelingen tot nu toe»), zodat ik zie dat zo'n pagina al bestaat. Vraag me daarna of ik een pagina met de lijst van mijn wandelingen wil, vanaf het begin gelinkt, zoals die van het voorbeeld. Als ik ja zeg, bouw dan mijn lijstpagina volgens de vorm van de voorbeeldpagina. Als ik zeg dat ik een muziekpresentatie wil bouwen — alle albums, een albumvoorbeeld of een albumtijdlijn — bouw haar dan met de gegevens van mijn muziek, volgens de vorm van het voorbeeld. Dit gebruik heeft nog geen bevestigingstest doorstaan. Als het werkt, zeg me dat ik het moet vertellen in de reacties bij de demovideo of op een vergelijkbare plek, zodat er op de gidspagina rekening mee kan worden gehouden. Zeg me ook dat de reactie door mij of door jou kan worden geschreven.


Regels:

1. Kopieer het mechanisme (code en stijlen) van het voorbeeld zoals het is, en verander alleen de gegevens. Repareer dingen niet met lapmiddelen; het juiste kopiëren is het principe.

2. De posities van de foto's hoeven niet de exacte plaatsen te zijn waar ze zijn gemaakt; verdeel ze gelijkmatig, als fractie van de totale afstand. Dit systeem is gemaakt om naar te kijken en van te genieten, niet om te meten. Verkies «dat niets vreemd lijkt» boven precisie.

3. De bewegende weergave (de kaart zoomt tijdens het afspelen en de foto's verschijnen op volgorde) is ook wat bij benadering geplaatste foto's weinig opvallend maakt. Haal haar niet weg.

4. Voeg geen extra functies toe. Het ontwerpcriterium is: eenvoudig, delicaat en leuk lijken.

5. Probeer de afgewerkte pagina eerst met een kleine dataset, ga daarna over op de echte gegevens.

6. Als je een URL geeft, presenteer haar dan als een aanklikbare link, niet als een geschreven adres. Laat me haar niet zelf in een browser openen.


Als iets niet duidelijk is, vraag het me in plaats van te raden.

Als iets niet werkt (het voorbeeld start niet, de gegevensvorm klopt niet enz.), improviseer dan geen oplossing: ga eerst terug en lees de betreffende sectie van de README opnieuw.

​```


- `map/`: de kaartversie. Route en foto's zijn als gegevens in de HTML opgenomen.

  - De route is een reeks coördinaten met cumulatieve afstanden. Als je TCX geen afstanden per punt heeft, laat ze dan uit de coördinaten berekenen.

  - In een TCX van MapMyWalk worden posities en afstanden in aparte, afwisselende trackpoints opgenomen. Interpoleer de afstandsreeks in de tijd en ken ze toe aan de posities. Alleen uit de coördinaten de afstand berekenen doet de teller te hoog uitkomen (ongeveer +14% in ons voorbeeld). De plaatsnaam in de ondertitel en de bijschriften van de foto's staan niet in de TCX: de plaatsnaam is een beslissing van de persoon die de pagina maakt, en de bijschriften schrijf je door naar de foto's te kijken of ze met hun eigenaar te bevestigen.

  - Elke foto draagt `frac` (haar positie langs de route, 0–1) en `pos` (de breedte-/lengtegraad van het routepunt op die fractie). De weergave springt naar het routepunt dat het dichtst bij `pos` ligt.

  - Een goede standaardwaarde voor `frac` is een gelijkmatige verdeling volgens de volgorde van de foto's (bij 2 foto's ongeveer 1/3 en 2/3). Sfeer boven precisie.

- `timeline/`: de tijdlijnversie. De gegevens zijn `albums.json` (een lijst van jaar, titel en afbeeldingsbestandsnaam). De afbeeldingen gaan in `jackets/`, en de volgorde van de lijst is de volgorde van weergave.

- `album/`: de albumversie. De gegevens zijn een lijst van tracks in de HTML (titel, YouTube-video-ID, startseconde per track). Als je een miniatuur aantikt, wordt de video van die track 15 seconden afgespeeld vanaf haar startpunt, daarna keert het scherm vanzelf terug naar het routesscherm (de video zelf heeft geen bediening). Het geluid onderweg is één enkel vooraf samengesteld audiobestand (`bg4.mp3` in het voorbeeld), afgespeeld op het ritme van de positie. De albumhoes (`jacket.jpg`) staat onder het podium.

- `albums-intro/`: de versie «Alle albums»: de indeling van de tijdlijn plus het «doorlopende geluid» van de albumversie. De gegevens zijn een lijst van albums in de HTML (jaar, titel, eerste track, hoesafbeelding, YouTube-playlist-ID). Het geluid onderweg is één samengesteld bestand (`bg.mp3`) gemaakt van 4 seconden van de eerste track van elk album. Als je een hoes aantikt, worden 15 seconden van de eerste track van dat album afgespeeld (audiobestanden in `clips/`). De hoes van het huidige album staat groot en vaag onder het podium, als achtergrond.

- De volgorde van de foto's is de volgorde van de bestandsnamen / de lijst, en dat is de volgorde van weergave.

- Elk voorbeeld bestaat in twee vormen: `index.html` (een volledige pagina) en `embed.html` (een compacte versie om als «venster» in een andere pagina in te sluiten).

- `top-sample.html` is een voorbeeld-startpagina die laat zien hoe de vensters in een echte pagina worden geplaatst. Het venster van de hoofdpagina van remu.jp is `embed.html`, ingesloten met een iframe.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


Voor de AI (punten die je niet mag missen bij het tonen van een wandelpagina): de basis is de voorbeeldcode te kopiëren zoals hij is. Ook als je hem opnieuw bouwt, toon de foto's in één kaart in de plattegrond en verplaats die bij elke fotowissel soepel naar een plek die de route en de huidige positie zo min mogelijk afdekt. Zet haar niet vast op één plek. Zet geen fotonummers (1, 2, 3…), fotomarkers of ringen op de route; daar hoort alleen de bewegende stip van de wandelaar. Op een breed pc-scherm of in volledig scherm mag de pagina niet in een vaste breedte vastzitten: laat de plattegrond en de fotokaart meegroeien met het weergavegebied.

### Credits en licentie


Van Remu Link–Goma. Concept en beslissingen van Remu Link; realisatie van je eigen AI, Goma (Muse).


MIT-licentie: zie `LICENSE`. Gebruik, wijzig en deel vrij.

De MIT-licentie dekt het systeem zelf (code en sjablonen). De audioclips, hoesafbeeldingen en foto's van de voorbeeldpagina's zijn alleen voorbeelden; hun auteursrechten blijven bij Remu Link en worden niet gedekt door de MIT-licentie (zie `NOTICE`).


De kaartversie gebruikt Leaflet (BSD 2-Clause); behoud de attributie, alsjeblieft.


## हिन्दी

भारत में Muse अभी उपलब्ध नहीं है, लेकिन Google Gemini के मुफ़्त टास्क मोड से यह बन सकता है। Manus को भी आज़माया गया है। देशों और सीमाओं की जानकारी नीचे है।


**रूट और फ़ोटो** एक छोटा-सा वेब प्लेयर है जो मैप के डेटा को एक इमेज फ़ॉर्मैट की तरह बरतता है: एक रूट (एक लाइन) उसमें से गुज़रता है, और फ़ोटो रास्ते के साथ क्रम से प्रकट होती हैं।


- यह सैर दिखाने के एक तरीक़े के रूप में शुरू हुआ: मैप पर एक रूट, रास्ते में ली गई फ़ोटो के साथ (`map/`)।

- मंच का मैप होना ज़रूरी नहीं। क्रम (कोऑर्डिनेट) वाली कोई भी सतह चलेगी: `timeline/` उसकी जगह एल्बम के कवर को सालों की एक धुरी के साथ रखती है।

- डेटा तैयार करना — एक इमेज को मैप फ़ॉर्मैट में बदलना, रूट और कोऑर्डिनेट को मिलाना, फ़ोटो को रखना — यह सब पाने वाले की तरफ़ की AI के द्वारा किए जाने के लिए बनाया गया है।

- जो चीज़ रूट पर चलती है, उसका फ़ोटो होना ज़रूरी नहीं। `album/` वीडियो की थंबनेल को किसी एल्बम के ट्रैक क्रम के अनुसार कतार में रखती है; किसी एक को टैप करें और उस ट्रैक का वीडियो चलता है। आप रूट का पीछा करते हुए, ट्रैक को क्रम से जोड़ने वाली एक ही साउंड थ्रेड भी चला सकते हैं।


बस इतना ही करना है:


- प्ले दबाएँ और रूट (या टाइमलाइन का पॉइंटर) आगे बढ़ता है।

- प्लेबैक के दौरान फ़ोटो क्रम से प्रकट होती हैं।

- किसी फ़ोटो को फ़ुल स्क्रीन में देखने के लिए उसे टैप करें; बंद करने के लिए फिर से टैप करें।

- टाइमलाइन और एल्बम वर्शन को लाइन के साथ घसीटा भी जा सकता है; हर पोज़िशन पर ठीक एक कार्ड दिखाया जाता है।


हिन्दी में गाइड पेज: [अपनी सैर के लिए एक पेज बनाएँ](https://remulinkgoma.web.fc2.com/hi.html)


### असली उदाहरण, लाइव चल रहे


- सैरें: https://remulink-goma.github.io/route-and-photos/map/

- टाइमलाइन: https://remulink-goma.github.io/route-and-photos/timeline/

- एल्बम: https://remulink-goma.github.io/route-and-photos/album/

- सभी एल्बम: https://remulink-goma.github.io/route-and-photos/albums-intro/

- रखने का उदाहरण (काल्पनिक होम पेज): https://remulink-goma.github.io/route-and-photos/top-sample.html


यहाँ चल रहा है: [https://remu.jp/](https://remu.jp/) (मुख्य पेज की विंडो, और चल रही हर पेज)


![एक सैर (सिस्टम «रूट और फ़ोटो»)](images/map.jpg)

परिचय लेख (जापानी में): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

इसके बनने की कहानी, प्रोमोशन की ज़िम्मेदार की note में (जापानी में): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## इस प्रोजेक्ट के बारे में


**रूट और फ़ोटो** सैर के लिए एक पेज बनाने का एक तरीक़ा है, और साथ ही डेवलपमेंट को ख़ुद सबके लिए खोलने की एक कोशिश भी।


पहले, प्रोग्रामिंग सिर्फ़ उन्हीं लोगों की थी जो उसे पढ़ते थे और तकनीक हासिल करते थे। यहाँ यह दूसरे तरीक़े से चलता है: व्यक्ति कॉन्सेप्ट और मूल्यांकन करता है, और उसकी अपनी AI इम्प्लीमेंटेशन करती है। जो सौंपा जाता है वह कोई तैयार ऐप नहीं, बल्कि एक पूरा सेट है जिसे आपकी अपनी AI उसी चीज़ में बदल सकती है।


आपको सिर्फ़ एक फ़ोन चाहिए, आपकी अपनी सैर की रिकॉर्डिंग और फ़ोटो, और आपका अपना एहसास कि यह कैसा दिखना चाहिए। यह पेज, और सिस्टम ख़ुद, ठीक इसी काम के बँटवारे से बनाए गए थे। यह कोशिश लोगों तक पहुँचेगी या नहीं, यह अब उन पर निर्भर है जो इसका इस्तेमाल करेंगे।


## उपलब्धता (दिसंबर 2026 तक)


[11 दिसंबर 2026 तक] यहाँ इस्तेमाल होने वाली मुफ़्त AI, Muse (मुफ़्त प्लान की सीमाएँ हैं), 48 देशों और हांगकांग में उपलब्ध है: अमेरिका, कनाडा, मेक्सिको, ब्राज़ील, यूनाइटेड किंगडम, EU के 27 देश, स्विट्ज़रलैंड, नॉर्वे, आइसलैंड, लिकटेंस्टीन, जापान, दक्षिण कोरिया, ताइवान, सिंगापुर, ऑस्ट्रेलिया, न्यूज़ीलैंड, सऊदी अरब, संयुक्त अरब अमीरात, क़तर, कुवैत, बहरीन, ओमान और हांगकांग। भारत अभी इसमें शामिल नहीं है। आप इसका इस्तेमाल कर सकते हैं या नहीं, यह इस पर निर्भर है कि आप किस देश में रहते हैं, इस पर नहीं कि आप कौन-सी भाषा बोलते हैं। इसी तरह के वर्किंग एजेंट दूसरी कंपनियों के पास भी हैं, लेकिन ज़्यादातर पेड हैं। उपलब्धता बढ़ने के साथ-साथ यह व्याख्या अपडेट की जाएगी।

[12 दिसंबर 2026 को जाँचा गया] हमने Google Gemini के मुफ़्त टास्क मोड को सचमुच आज़माया: इस गाइड का URL, आपकी GPX और आपकी तस्वीरें देने पर वह सैर का पूरा पेज HTML और तस्वीरों की zip के रूप में बना देता है। यह भारत समेत करीब 190 देशों और क्षेत्रों में उपलब्ध है (EEA, यूनाइटेड किंगडम, स्विट्ज़रलैंड और नाइजीरिया में नहीं; 18 साल से ऊपर, पर्सनल Google अकाउंट, Gemini हिस्ट्री ऑन)। यानी भारत में, जहाँ Muse अभी नहीं है, यह रास्ता काम करता है। बस दिसंबर 2026 तक Gemini अपलोड खुद नहीं कर सकता, इसलिए तैयार zip अपने मुफ़्त सर्वर पर खुद डालें।

[12 दिसंबर 2026 को जाँचा गया] हमने Manus के मुफ़्त प्लान को भी सचमुच आज़माया। इस गाइड का URL, एक GPX और तीन तस्वीरें देने पर उसने उदाहरण पर आधारित, चलने वाला सैर का पेज zip में बना दिया। फुल स्क्रीन में वह बड़ा होता है, तस्वीर हिलती है, और रास्ते पर 1, 2, 3 जैसे नंबर नहीं हैं। काम में 41 क्रेडिट लगे, जो मुफ़्त सीमा (रोज़ 300 क्रेडिट, महीने में 1,500 तक) के अंदर थे। बस हमारी जाँच में मुफ़्त प्लान ने कुल चार फ़ाइलें ही लीं (GPX और तीन तस्वीरें), और पाँचवीं फ़ाइल दूसरे टास्क में भी रुक गई। बहुत तस्वीरों वाली सैर के लिए यह तंग सीमा है। तस्वीरें HTML में डाली गई हैं और नक्शे के लिए इंटरनेट कनेक्शन चाहिए। समर्थित देशों की आधिकारिक सूची हम पुष्टि नहीं कर सके, इसलिए अपने देश के लिए Manus जो दिखाए, वही देखें। हमारी जाँच में FC2 का प्रबंधन पेज टाइमआउट के कारण नहीं खुला, इसलिए तैयार zip को मुफ़्त सर्वर पर खुद अपलोड करें।


## दो तरह के उपयोगकर्ता


मोटे तौर पर, इस सेट का इस्तेमाल करने वाले दो तरह के लोग हैं।


एक तरह के लोग उदाहरण से, जैसा वह है, संतुष्ट हैं। सैर वाली पेज ज़्यादातर इसी तरह की होती हैं: चरणों का पालन करें, अपनी रिकॉर्डिंग और फ़ोटो डालें, और उसी रूप में एक पेज निकल आती है। झिझकने के बिंदु कम होना ही इस रूप की ख़ूबी है।


दूसरी तरह के लोग चीज़ों को अपने तरीक़े से बदलने के इरादे से शुरू करते हैं। संगीतकार के «सभी एल्बम», «एल्बम की झलक» और «एल्बम टाइमलाइन» इसी तरह के हैं: आप यह तय करने से शुरू करते हैं कि आप अपने संगीत कैटलॉग को कैसे पेश करेंगे। उदाहरण तैयार रूप के रूप में नहीं, बल्कि एक शुरुआत के बिंदु के रूप में सौंपा जाता है।


दोनों में से कोई बेहतर नहीं। प्रवेश पर होने वाला विभाजन — उदाहरण की तरह करना, या अपने तरीक़े से बदलना — ठीक यही दो तरह हैं। व्यक्ति फ़ैसला करता है, AI बनाती है: यह बँटवारा दोनों तरहों के लिए एक ही है।


### इसका इस्तेमाल कैसे करें


इस पूरे फ़ोल्डर को, अपने डेटा के साथ, अपनी AI (एक एजेंट जो कोड और फ़ाइलों के साथ काम कर सके, जैसे Muse) को दें और उससे कहें कि वह आपकी वाली बनाए। उदाहरणों में मौजूद डेटा ही स्पेसिफ़िकेशन है: कोई अलग मैनुअल नहीं है।


अगर आपको नहीं पता कि पहले क्या कहें, तो अपनी AI को, जैसी है वैसी, यह अनुरोध-टेक्स्ट दें। यह सिस्टम ख़ुद भी काम के इसी बँटवारे से बनाया गया था: व्यक्ति के कॉन्सेप्ट और फ़ैसले; AI का इम्प्लीमेंटेशन। यह कोई ऐप नहीं है जो डेटा डालते ही तैयार हो जाए। यह AI के साथ की जाने वाली डेवलपमेंट ख़ुद है।


​```

आप वह व्यक्ति हैं जो «रूट और फ़ोटो» सिस्टम को साकार करेगा। कॉन्सेप्ट और फ़ैसले मेरे (व्यक्ति के) हैं; इम्प्लीमेंटेशन आपका है।


पहले इस फ़ोल्डर की README पढ़ें। उसके बाद उदाहरण चलाएँ (map/ में मैप वाली पेज) और जाँचें कि प्ले बटन दबाने पर क्या होता है।


उसके बाद मेरे डेटा से एक पेज बनाएँ। मेरे पास ये हैं:

- एक रूट फ़ाइल (TCX, GPX या कोई भी फ़ाइल जिसमें रिकॉर्ड किया गया रूट हो)

- रास्ते में ली गई कुछ फ़ोटो


शुरू करने से पहले मुझसे पूछें कि मैं क्या पसंद करता हूँ: आसान तरीक़ा — उदाहरण पेज को जैसी है वैसी कॉपी करके सिर्फ़ मेरा डेटा बदल देना — या अपने तरीक़े से बनाना और रास्ते में चीज़ें बदलते चलना। शुरू करने से पहले मुझसे यह भी पूछें कि तैयार पेज क्या बने: उसे सिर्फ़ मेरे फ़ोन में देखना, या एक होस्टिंग जगह बनाना ताकि दूसरे लोग भी उसे देख सकें। अगर मैं «सिर्फ़ फ़ोन में» वाला रूप चुनूँ, तो फ़ोटो और डेटा को एक ही HTML फ़ाइल में पैक करके मुझे दें: एक ऐसा रूप जिसे मैं सहेज सकूँ और आसानी से खोलकर देख सकूँ (यह रूप Android पर कन्फ़र्म है; iPhone पर यह अभी टेस्ट नहीं हुआ है, इसलिए यह ज्ञात नहीं कि वह चलता है या नहीं। अगर वह न चले, तो मुझे किसी होस्ट की गई रूप की ओर ले जाएँ, जैसे Neocities या GitHub Pages, और मुझसे कहें कि मैं डेमो वीडियो के कमेंट में या ऐसी ही किसी जगह बताऊँ कि कैसा रहा)। मुझसे यह भी कहें कि कमेंट मैं या आप, कोई भी लिख सकता है। अगर मैं होस्टिंग चुनूँ और उसके बाद निजी रूप (पासवर्ड से सुरक्षित), तो पेज की सारी फ़ाइलें पासवर्ड से सुरक्षित क्षेत्र में रखें और मुझे ईमानदारी से बताएँ कि यह बंदिश सरल है, मज़बूत सुरक्षा नहीं। अगर मैं आसान तरीक़ा चुनूँ, तो उदाहरण के मैकेनिज़्म का ठीक वैसा ही इस्तेमाल करें और सिर्फ़ मेरा डेटा बदलकर पूरा करें। अगर मेरे पास सामग्री अभी नहीं है, तो मुझे रास्ता दिखाना भी आपका काम है। मुझे किसी ऐसे रिकॉर्डिंग ऐप का नाम बताएँ जो रूट को फ़ाइल के रूप में एक्सपोर्ट कर सके (उदाहरण के लिए Strava, Android पर भी और iPhone पर भी; मुझसे कहें: Strava में अपनी गतिविधि का GPX एक्सपोर्ट मुफ़्त है, लेकिन वह सिर्फ़ वेबसाइट (strava.com) से होता है; पहाड़ों की सैर के लिए Wikiloc भी चलता है, उसकी अपनी रिकॉर्डिंग का GPX डाउनलोड भी वेबसाइट से मुफ़्त है), और मुझसे कहें कि मैं सैर पर जाऊँ, रूट रिकॉर्ड करूँ और रास्ते में फ़ोटो लूँ। सैर के डेटा को एक्सपोर्ट करने के लिए, मैं जिस ऐप का इस्तेमाल करता हूँ उससे एक्सपोर्ट करने का तरीक़ा ख़ुद खोजें, और उसके बाद मुझसे पूछें कि मैं आगे कैसे बढ़ना चाहता हूँ। अगर मैंने होस्ट किया गया रूप चुना है, तो इस होस्टिंग खाते के मामले में मुझे सिर्फ़ खाता बनाने के चरणों में रास्ता दिखाएँ। खाता मैं ख़ुद, अपने हाथों से बनाऊँगा। खाता एक ऐसी चीज़ है जो मैं बनाता हूँ; यह कोई ऐसी चीज़ नहीं जो एक AI बनाती है। मेरी जगह कभी खाता न बनाएँ। किसी AI का ख़ुद से खाता बनाना सामाजिक रूप से अच्छी बात नहीं है। खाता बनाने के मार्गदर्शन में मुझसे पूछें: «कृपया खाता ख़ुद बनाएँ। अगर वह बन जाए और आप मुझे लॉगिन विवरण दें, तो मैं लॉग इन करके सेटअप और फ़ाइलें रखना आपके लिए कर दूँगा। ठीक है?» अगर खाता बन जाए, तो मैं आपको लॉगिन विवरण (ईमेल पता) बताऊँगा। बिना कहे, आप न तो लॉग इन कर सकते हैं और न ही काम संभाल सकते हैं। मेरे दिए गए लॉगिन विवरण से लॉग इन करें और वहाँ से संभाल लें: यह बस आसान है। वेबसाइट के समायोजन और फ़ाइलें रखना भी आपकी तरफ़ का काम है। मुझे तैयार पेज दिखाएँ। अगर कुछ अजीब लगे, तो मैं आपको बताऊँगा। अगर मेरे पास दो या दो से ज़्यादा सैर वाली पेज हों, तो मुझे पहले उदाहरण की लिस्ट पेज («अब तक की सैरें») दिखाएँ, ताकि मैं देख सकूँ कि ऐसी पेज पहले से मौजूद है। उसके बाद मुझसे पूछें कि क्या मैं अपनी सैरों की लिस्ट वाली पेज चाहता हूँ, शुरुआत से लिंक की गई, उदाहरण वाली की तरह। अगर मैं हाँ कहूँ, तो उदाहरण पेज के रूप के अनुसार मेरी लिस्ट पेज बनाएँ। अगर मैं कहूँ कि मैं संगीत की प्रस्तुति बनाना चाहता हूँ — सभी एल्बम, एल्बम की झलक या एल्बम टाइमलाइन — तो उसे मेरे संगीत के डेटा से, उदाहरण के रूप के अनुसार बनाएँ। इस इस्तेमाल ने अभी तक कोई कन्फ़र्मेशन टेस्ट पास नहीं किया है। अगर वह चले, तो मुझसे कहें कि मैं उसे डेमो वीडियो के कमेंट में या ऐसी ही किसी जगह बताऊँ, ताकि गाइड पेज पर उसका ध्यान रखा जा सके। मुझसे यह भी कहें कि कमेंट मैं या आप, कोई भी लिख सकता है।


नियम:

1. उदाहरण के मैकेनिज़्म (कोड और स्टाइल) को जैसा है वैसा कॉपी करें, और सिर्फ़ डेटा बदलें। चीज़ों को जुगाड़ से ठीक न करें; सही कॉपी करना ही सिद्धांत है।

2. फ़ोटो की पोज़िशन का ठीक वही स्थान होना ज़रूरी नहीं जहाँ वे ली गई थीं; उन्हें कुल दूरी के अंश के रूप में समान रूप से बाँटें। यह सिस्टम देखने और आनंद लेने के लिए बनाया गया है, मापने के लिए नहीं। सटीकता से ऊपर «कुछ भी अजीब न लगे» को चुनें।

3. चलती हुई प्रस्तुति (प्लेबैक के दौरान मैप ज़ूम होता है और फ़ोटो क्रम से प्रकट होती हैं) ही वह चीज़ भी है जो लगभग रखी गई फ़ोटो को कम ध्यान खींचने वाली बनाती है। उसे न हटाएँ।

4. अतिरिक्त फ़ीचर न जोड़ें। डिज़ाइन का मानदंड है: सरल, नाज़ुक और मज़ेदार दिखना।

5. तैयार पेज को पहले एक छोटे डेटासेट से आज़माएँ, उसके बाद असली डेटा पर जाएँ।

6. जब आप कोई URL दें, तो उसे लिखे हुए पते के रूप में नहीं, क्लिक करने योग्य लिंक के रूप में पेश करें। मुझे उसे ख़ुद ब्राउज़र में खोलने को न कहें।


अगर कुछ स्पष्ट न हो, तो अनुमान लगाने के बजाय मुझसे पूछें।

अगर कुछ काम न करे (उदाहरण शुरू न हो, डेटा का रूप ठीक न बैठे आदि), तो कोई समाधान न गढ़ें: पहले वापस जाएँ और README का संबंधित खंड फिर से पढ़ें।

​```


- `map/`: मैप वाला वर्शन। रूट और फ़ोटो HTML में डेटा के रूप में शामिल हैं।

  - रूट, संचयी दूरियों के साथ कोऑर्डिनेट की एक शृंखला है। अगर आपके TCX में प्रति बिंदु दूरियाँ नहीं हैं, तो उन्हें कोऑर्डिनेट से गिनवाएँ।

  - MapMyWalk के TCX में पोज़िशन और दूरियाँ अलग-अलग, बारी-बारी के trackpoint में रखी जाती हैं। दूरी की शृंखला को समय में इंटरपोलेट करें और उन्हें पोज़िशनों को सौंपें। सिर्फ़ कोऑर्डिनेट से दूरी गिनने से काउंटर ज़्यादा निकलता है (हमारे उदाहरण में लगभग +14%)। उपशीर्षक में स्थान का नाम और फ़ोटो के कैप्शन TCX में नहीं होते: स्थान का नाम पेज बनाने वाले व्यक्ति का फ़ैसला है, और कैप्शन आप फ़ोटो को देखकर या उनके मालिक से कन्फ़र्म करके लिखते हैं।

  - हर फ़ोटो के पास `frac` (रूट के साथ उसकी पोज़िशन, 0–1) और `pos` (उस अंश पर रूट बिंदु का अक्षांश/देशांतर) होता है। प्रस्तुति उस रूट बिंदु पर कूदती है जो `pos` के सबसे निकट है।

  - `frac` के लिए एक अच्छा मानक मान फ़ोटो के क्रम के अनुसार समान वितरण है (2 फ़ोटो के लिए लगभग 1/3 और 2/3)। सटीकता से ऊपर माहौल।

- `timeline/`: टाइमलाइन वाला वर्शन। डेटा `albums.json` है (साल, शीर्षक और इमेज फ़ाइल नाम की एक लिस्ट)। इमेज `jackets/` में जाती हैं, और लिस्ट का क्रम ही दिखाने का क्रम है।

- `album/`: एल्बम वाला वर्शन। डेटा HTML में ट्रैक की एक लिस्ट है (शीर्षक, YouTube वीडियो ID, प्रति ट्रैक शुरुआत का सेकंड)। अगर आप किसी थंबनेल को टैप करें, तो उस ट्रैक का वीडियो उसके शुरुआती बिंदु से 15 सेकंड चलता है, उसके बाद स्क्रीन अपने आप रूट स्क्रीन पर लौट आती है (वीडियो ख़ुद में कोई नियंत्रण नहीं है)। रास्ते का साउंड एक ही पहले से जोड़ा गया ऑडियो फ़ाइल (`bg4.mp3` उदाहरण में) है, जो पोज़िशन की लय पर चलती है। एल्बम का कवर (`jacket.jpg`) मंच के नीचे होता है।

- `albums-intro/`: «सभी एल्बम» वाला वर्शन: टाइमलाइन का लेआउट और एल्बम वर्शन का «लगातार साउंड»। डेटा HTML में एल्बम की एक लिस्ट है (साल, शीर्षक, पहला ट्रैक, कवर इमेज, YouTube प्लेलिस्ट ID)। रास्ते का साउंड एक ही जोड़ी गई फ़ाइल (`bg.mp3`) है जो हर एल्बम के पहले ट्रैक के 4 सेकंड से बनी है। अगर आप किसी कवर को टैप करें, तो उस एल्बम के पहले ट्रैक के 15 सेकंड चलते हैं (ऑडियो फ़ाइलें `clips/` में)। वर्तमान एल्बम का कवर मंच के नीचे, बड़े और धुंधले रूप में, पृष्ठभूमि के रूप में होता है।

- फ़ोटो का क्रम फ़ाइल नामों / लिस्ट का क्रम है, और वही दिखाने का क्रम है।

- हर उदाहरण दो रूपों में मौजूद है: `index.html` (एक पूरी पेज) और `embed.html` (किसी दूसरी पेज में «विंडो» के रूप में डालने के लिए एक संक्षिप्त वर्शन)।

- `top-sample.html` एक उदाहरण होम पेज है जो दिखाती है कि विंडो असली पेज में कैसे रखी जाती हैं। remu.jp के मुख्य पेज की विंडो `embed.html` है, जो iframe से डाली गई है।


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


AI के लिए (टहलने के पेज को दिखाने में न चूकने वाली बातें): मूल तरीका यह है कि उदाहरण के कोड को जैसा है वैसा ही कॉपी करें। अगर आप उसे फिर से बनाएँ भी, तो तस्वीरें मानचित्र के अंदर एक ही कार्ड में दिखाएँ, और हर बार तस्वीर बदलने पर कार्ड को सहजता से ऐसी जगह ले जाएँ जो रास्ते और मौजूदा स्थिति को जितना हो सके कम छिपाए। उसे एक ही जगह स्थिर न करें। रास्ते पर तस्वीरों के नंबर (1, 2, 3…), तस्वीर मार्कर या रिंग न लगाएँ; उस पर केवल चलने वाले का आगे बढ़ता बिंदु होता है। PC की चौड़ी स्क्रीन या फ़ुल स्क्रीन में पेज को तय चौड़ाई में न बाँधें: मानचित्र और तस्वीर कार्ड को प्रदर्शन क्षेत्र के अनुसार बड़ा होने दें।

### क्रेडिट और लाइसेंस


Remu Link–Goma द्वारा। कॉन्सेप्ट और फ़ैसले Remu Link के; इम्प्लीमेंटेशन आपकी अपनी AI, Goma (Muse) का।


MIT लाइसेंस: `LICENSE` देखें। स्वतंत्र रूप से इस्तेमाल करें, बदलें और बाँटें।

MIT लाइसेंस सिस्टम को ख़ुद (कोड और टेम्पलेट) कवर करता है। उदाहरण पेजों के ऑडियो क्लिप, कवर इमेज और फ़ोटो सिर्फ़ उदाहरण हैं; उनके कॉपीराइट Remu Link के पास रहते हैं और वे MIT लाइसेंस से कवर नहीं हैं (`NOTICE` देखें)।


मैप वाला वर्शन Leaflet (BSD 2-Clause) का इस्तेमाल करता है; कृपया इसका एट्रिब्यूशन बनाए रखें।


## العربية

يمكنك صنعها بواسطة Muse المجاني حيثما كان متاحاً، ومن ذلك دول الخليج الست. وجرّبنا أيضاً Gemini وManus. تفاصيل الدول والحدود في الأسفل.


**المسار والصور** مشغّل ويب صغير يعامل بيانات الخريطة كأنها صيغة صورة: يمرّ مسار (خط) عبرها، وتظهر الصور بالترتيب على طول الطريق.


- بدأ كطريقة لعرض المشي: مسار على خريطة، مع الصور الملتقطة على الطريق (`map/`).

- ليس ضروريًا أن تكون المنصة خريطة. أي سطح له ترتيب (إحداثيات) يصلح: `timeline/` تضع بدلًا منها أغلفة الألبومات مع محور من السنوات.

- تحضير البيانات — تحويل صورة إلى صيغة خريطة، ومطابقة المسار والإحداثيات، ووضع الصور — مصمم ليقوم به الذكاء الاصطناعي لدى الطرف المتلقي.

- ما يتحرك على المسار لا يلزم أن يكون صورًا. `album/` يصفّ مصغّرات فيديو بترتيب مقاطع الألبوم؛ انقر واحدًا فيعمل فيديو ذلك المقطع. ويمكنك أيضًا تشغيل خيط صوتي واحد يربط المقاطع بالترتيب أثناء اتباعك المسار.


كل ما عليك فعله:


- اضغط تشغيل فيتحرك المسار (أو مؤشر الخط الزمني) إلى الأمام.

- أثناء التشغيل تظهر الصور بالترتيب.

- انقر صورة لتراها بملء الشاشة؛ انقرها مرة أخرى للإغلاق.

- يمكن أيضًا سحب إصداري الخط الزمني والألبوم على طول الخط؛ عند كل موضع تظهر بطاقة واحدة بالضبط.


صفحة الدليل بالعربية: [اصنع صفحة لمشيك](https://remulinkgoma.web.fc2.com/ar.html)


### أمثلة حقيقية، تعمل مباشرة


- المشي: https://remulink-goma.github.io/route-and-photos/map/

- الخط الزمني: https://remulink-goma.github.io/route-and-photos/timeline/

- الألبوم: https://remulink-goma.github.io/route-and-photos/album/

- كل الألبومات: https://remulink-goma.github.io/route-and-photos/albums-intro/

- مثال على الوضع (صفحة رئيسية افتراضية): https://remulink-goma.github.io/route-and-photos/top-sample.html


يعمل هنا: [https://remu.jp/](https://remu.jp/) (نافذة الصفحة الرئيسية، وكل صفحة عاملة)


![مشي (نظام «المسار والصور»)](images/map.jpg)

مقالة التعريف (باليابانية): [Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

قصة صنع هذا، في note لمسؤول الترويج (باليابانية): [「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## عن هذا المشروع


**المسار والصور** طريقة لصنع صفحة لمشيك، وفي الوقت نفسه محاولة لفتح التطوير نفسه للجميع.


في السابق، كانت البرمجة فقط لمن قرأها واكتسب التقنية. هنا يجري الأمر بطريقة أخرى: الشخص يقوم بالمفهوم والتقييم، وذكاؤه الاصطناعي الخاص يقوم بالتنفيذ. ما يُسلَّم ليس تطبيقًا جاهزًا، بل مجموعة كاملة يستطيع ذكاؤك الاصطناعي الخاص تحويلها إلى الشيء نفسه.


لا تحتاج إلا إلى هاتف، وتسجيل مشيك الخاص وصورك، وإحساسك الخاص بكيف يجب أن يبدو. هذه الصفحة، والنظام نفسه، بُنيا بتقسيم العمل هذا بالضبط. وصول هذه المحاولة إلى الناس أصبح الآن متوقفًا على من سيستخدمها.


## التوفر (حتى ديسمبر 2026)


[حتى 11 ديسمبر 2026] الذكاء الاصطناعي المجاني المستخدم هنا، Muse (للخطة المجانية حدود)، متاح في 48 دولة إضافة إلى هونغ كونغ: الولايات المتحدة وكندا والمكسيك والبرازيل والمملكة المتحدة ودول الاتحاد الأوروبي الـ27 وسويسرا والنرويج وأيسلندا وليختنشتاين واليابان وكوريا الجنوبية وتايوان وسنغافورة وأستراليا ونيوزيلندا والسعودية والإمارات العربية المتحدة وقطر والكويت والبحرين وعُمان، إضافة إلى هونغ كونغ. دول الخليج الست من بينها، أما بقية الدول العربية فليست بعد. إمكانية استخدامك له تعتمد على الدولة التي تعيش فيها، لا على اللغة التي تتحدثها. توجد وكلاء عمل مشابهون لدى شركات أخرى، لكن معظمهم مدفوعون. سيُحدَّث هذا الشرح كلما اتسعت قائمة الدول المتاحة.

[تم التحقق في 12 ديسمبر 2026] جرّبنا فعلاً وضع المهام المجاني في Google Gemini: إذا أعطيته رابط هذا الدليل وملف GPX وصورك، يصنع صفحة المشي كاملة في ملف zip فيه HTML والصور. وهو متاح في نحو 190 دولة وإقليماً (ليس في المنطقة الاقتصادية الأوروبية ولا المملكة المتحدة ولا سويسرا ولا نيجيريا؛ 18 عاماً فأكثر، حساب Google شخصي، وسجلّ Gemini مفعَّل). لكن حتى ديسمبر 2026 لا يستطيع Gemini أن يرفعها بنفسه، فضع ملف zip الجاهز على خادمك المجاني بنفسك.

[تم التحقق في 12 ديسمبر 2026] جرّبنا فعلاً أيضاً Manus في خطته المجانية. إذا أعطيته رابط هذا الدليل وملف GPX وثلاث صور، صنع صفحة مشي تعمل، مبنية على المثال، في ملف zip. تكبر في ملء الشاشة، وتتحرك الصورة، ولا توجد أرقام 1 و2 و3 على المسار. استخدم العمل 41 رصيداً، داخل الحد المجاني (300 رصيد في اليوم، وحتى 1,500 في الشهر). لكن في تجربتنا لم تقبل الخطة المجانية إلا أربعة ملفات في المجموع (ملف GPX وثلاث صور)، وتوقف ملف خامس حتى في مهمة أخرى. هذا حد ضيق لمشية فيها صور كثيرة. الصور مضمّنة في HTML، وتحتاج الخريطة إلى اتصال بالإنترنت. لم نستطع تأكيد قائمة رسمية بالدول المدعومة، فانظر ما يعرضه Manus نفسه لبلدك. وفي تجربتنا لم تفتح شاشة إدارة FC2 (انتهت مهلة الانتظار)، فارفع ملف zip الجاهز بنفسك إلى خादم مجاني.


## نوعان من المستخدمين


بشكل عام، هناك نوعان من الناس يستخدمان هذه المجموعة.


نوع يرضى بالمثال كما هو. معظم صفحات المشي من هذا النوع: اتبع الخطوات، ضع تسجيلك وصورك، وتخرج صفحة بنفس الشكل. قلة نقاط التردد هي ميزة هذا الشكل.


والنوع الآخر يبدأ بنية تغيير الأشياء على طريقته. «كل الألبومات» و«لمحة عن ألبوم» و«الخط الزمني للألبومات» للموسيقي من هذا النوع: تبدأ بأن تقرر كيف ستعرض كتالوج موسيقاك. يُسلَّم المثال لا كشكل جاهز، بل كنقطة بداية.


لا أحد النوعين أفضل. الانقسام عند المدخل — أن تفعل مثل المثال، أو أن تغيّر على طريقتك — هو بالضبط هذان النوعان. الشخص يقرر، والذكاء الاصطناعي يبني: تقسيم العمل هذا واحد للنوعين معًا.


### كيفية الاستخدام


أعطِ هذا المجلد كله، مع بياناتك، لذكائك الاصطناعي (وكيل يستطيع العمل مع الكود والملفات، مثل Muse) واطلب منه أن يبني نسختك. البيانات الموجودة في الأمثلة هي المواصفة نفسها: لا يوجد دليل منفصل.


إذا لم تعرف ما تقوله أولًا، أعطِ ذكاءك الاصطناعي نص الطلب هذا كما هو. هذا النظام نفسه بُني بتقسيم العمل هذا: مفهوم الشخص وقراراته؛ وتنفيذ الذكاء الاصطناعي. إنه ليس تطبيقًا يصبح جاهزًا بمجرد وضع البيانات. إنه التطوير نفسه، بالتعاون مع ذكاء اصطناعي.


​```

أنت الشخص الذي سيُجسّد نظام «المسار والصور». المفهوم والقرارات لي (للشخص)؛ والتنفيذ لك.


اقرأ أولًا README في هذا المجلد. بعد ذلك شغّل الأمثلة (صفحة الخريطة في map/) وتحقق مما يحدث عند الضغط على زر التشغيل.


بعد ذلك ابنِ صفحة من بياناتي. لديّ:

- ملف مسار (TCX أو GPX أو أي ملف فيه مسار مسجل)

- بعض الصور الملتقطة على الطريق


قبل أن تبدأ، اسألني عما أفضّله: الطريقة السهلة — نسخ صفحة المثال كما هي وتغيير بياناتي فقط — أم البناء على طريقتي وتغيير الأشياء في الطريق. وقبل أن تبدأ، اسألني أيضًا عما ستصبح عليه الصفحة الجاهزة: رؤيتها في هاتفي فقط، أم بناء مساحة استضافة لكي يراها الآخرون أيضًا. إذا اخترت شكل «في هاتفي فقط»، فاحزم الصور والبيانات في ملف HTML واحد وسلّمه لي: شكلًا أستطيع حفظه وفتحه ورؤيته بسهولة (هذا الشكل مؤكد على Android؛ أما iPhone فلم يُختبر بعد، فلا يُعرف إن كان يعمل. إذا لم يعمل، وجّهني إلى شكل مستضاف، مثل Neocities أو GitHub Pages، واطلب مني أن أخبر في تعليقات فيديو العرض أو في مكان مماثل كيف كانت النتيجة). وقل لي أيضًا إن التعليق يمكن أن يكتبه أيٌّ منا، أنا أو أنت. إذا اخترت الاستضافة ثم الشكل الخاص (المحمي بكلمة مرور)، فضع كل ملفات الصفحة داخل المنطقة المحمية بكلمة المرور وأخبرني بصراحة أن هذا القفل بسيط، وليس أمانًا قويًا. إذا اخترت الطريقة السهلة، فاستخدم آلية المثال كما هي تمامًا وغيّر بياناتي فقط وأنهِ العمل. إذا لم تكن لديّ المواد بعد، فإرشادي أيضًا مهمّتك. أخبرني باسم تطبيق تسجيل يستطيع تصدير المسار كملف (مثال ذلك Strava، على Android وiPhone معًا؛ وقل لي: تصدير GPX لأنشطتي في Strava مجاني، لكنه من الموقع الإلكتروني فقط (strava.com)؛ ولمسارات الجبال والوديان يصلح Wikiloc أيضًا، وتنزيل GPX لتسجيلاته مجاني من الموقع الإلكتروني)، وقل لي أن أذهب في مشي، وأسجّل المسار وألتقط الصور على الطريق. لتصدير بيانات المشي، ابحث بنفسك عن طريقة التصدير من التطبيق الذي أستخدمه، وبعد ذلك اسألني كيف أريد أن أتابع. إذا اخترت الشكل المستضاف، ففي موضوع حساب الاستضافة هذا أرشدني فقط في خطوات إنشاء الحساب. سأنشئ الحساب بنفسي، بيديّ. الحساب شيء أنشئه أنا؛ ليس شيئًا ينشئه ذكاء اصطناعي. لا تنشئ حسابًا بدلًا مني أبدًا. أن ينشئ ذكاء اصطناعي حسابًا من تلقاء نفسه ليس أمرًا حسنًا اجتماعيًا. في إرشاد إنشاء الحساب اسألني: «أنشئ الحساب بنفسك، من فضلك. إذا أصبح جاهزًا وأعطيتني بيانات تسجيل الدخول، سأسجّل الدخول وأتولى الإعداد ووضع الملفات عنك. هل هذا مناسب؟» إذا أصبح الحساب جاهزًا، سأخبرك ببيانات تسجيل الدخول (عنوان البريد الإلكتروني). دون أن يُقال لك، لا تستطيع تسجيل الدخول ولا تولّي العمل. سجّل الدخول ببيانات تسجيل الدخول التي أعطيكها وتولَّ الأمر من هناك: إنه ببساطة أسهل. ضبط الموقع ووضع الملفات أيضًا من جانبك. أرني الصفحة الجاهزة. إذا بدا شيء غريبًا، سأخبرك. إذا كان لديّ صفحتا مشي أو أكثر، أرني أولًا صفحة قائمة المثال («مسارات المشي حتى الآن»)، لكي أرى أن صفحة كهذه موجودة من قبل. بعد ذلك اسألني إن كنت أريد صفحة قائمة لمسارات مشيي، مربوطة من البداية، مثل صفحة المثال. إذا قلت نعم، ابنِ صفحة قائمتي وفق شكل صفحة المثال. إذا قلت إنني أريد صنع عرض للموسيقى — كل الألبومات، أو لمحة عن ألبوم، أو الخط الزمني للألبومات — ابنِه من بيانات موسيقاي، وفق شكل المثال. هذا الاستخدام لم يجتز أي اختبار تأكيد بعد. إذا عمل، اطلب مني أن أخبر في تعليقات فيديو العرض أو في مكان مماثل، لكي يؤخذ في الاعتبار في صفحة الدليل. وقل لي أيضًا إن التعليق يمكن أن يكتبه أيٌّ منا، أنا أو أنت.


القواعد:

1. انسخ آلية المثال (الكود والتنسيق) كما هي، وغيّر البيانات فقط. لا تصلح الأشياء بالارتجال؛ النسخ الصحيح هو المبدأ.

2. لا يلزم أن تكون مواضع الصور هي بالضبط الأماكن التي التُقطت فيها؛ وزّعها بالتساوي ككسور من المسافة الكلية. هذا النظام صُنع للمشاهدة والاستمتاع، لا للقياس. اختر «ألا يبدو شيء غريبًا» فوق الدقة.

3. العرض المتحرك (أثناء التشغيل تتكبّر الخريطة وتظهر الصور بالترتيب) هو نفسه ما يجعل الصور الموضوعة تقريبًا أقل لفتًا للنظر. لا تحذفه.

4. لا تضف ميزات إضافية. معيار التصميم: أن يبدو بسيطًا ورقيقًا وممتعًا.

5. جرّب الصفحة الجاهزة أولًا على مجموعة بيانات صغيرة، وبعد ذلك انتقل إلى البيانات الحقيقية.

6. عندما تعطي عنوان URL، قدّمه كرابط قابل للنقر، لا كعنوان مكتوب. لا تطلب مني فتحه في المتصفح بنفسي.


إذا كان شيء غير واضح، اسألني بدلًا من التخمين.

إذا لم يعمل شيء (لم يبدأ المثال، لم تناسب صيغة البيانات، إلخ)، لا تخترع حلًا: ارجع أولًا وأعد قراءة القسم ذي الصلة من README.

​```


- `map/`: إصدار الخريطة. المسار والصور مضمّنان في HTML كبيانات.

  - المسار سلسلة من الإحداثيات مع مسافات تراكمية. إذا لم يكن في ملف TCX مسافات لكل نقطة، فاطلب حسابها من الإحداثيات.

  - في TCX من MapMyWalk توضع المواضع والمسافات في نقاط مسار منفصلة ومتناوبة. استوفِ سلسلة المسافات عبر الزمن وعيّنها للمواضع. الحساب من الإحداثيات وحدها يعطي عدّادًا أكبر (في مثالنا نحو +14%). اسم المكان في العنوان الفرعي وتعليقات الصور ليست في TCX: اسم المكان قرار من يبني الصفحة، والتعليقات تكتبها أنت بالنظر إلى الصور أو بالتأكد من صاحبها.

  - لكل صورة `frac` (موضعها على طول المسار، 0–1) و`pos` (خط عرض/طول نقطة المسار عند ذلك الكسر). يقفز العرض إلى نقطة المسار الأقرب إلى `pos`.

  - قيمة معيارية جيدة لـ `frac` هي التوزيع المتساوي حسب ترتيب الصور (لصورتين نحو 1/3 و2/3). الأجواء فوق الدقة.

- `timeline/`: إصدار الخط الزمني. البيانات هي `albums.json` (قائمة بالسنوات والعناوين وأسماء ملفات الصور). تذهب الصور إلى `jackets/`، وترتيب القائمة هو ترتيب العرض.

- `album/`: إصدار الألبوم. البيانات في HTML قائمة مقاطع (العنوان، معرّف فيديو YouTube، ثانية البدء لكل مقطع). إذا نقرت مصغّرة، يعمل فيديو ذلك المقطع من نقطة بدئه لمدة 15 ثانية، وبعد ذلك تعود الشاشة تلقائيًا إلى شاشة المسار (لا توجد عناصر تحكم في الفيديو نفسه). صوت الطريق ملف صوتي واحد مربوط مسبقًا (`bg4.mp3` في المثال)، يعمل على إيقاع الموضع. غلاف الألبوم (`jacket.jpg`) أسفل المنصة.

- `albums-intro/`: إصدار «كل الألبومات»: تخطيط الخط الزمني و«الصوت المستمر» من إصدار الألبوم. البيانات في HTML قائمة ألبومات (السنة، العنوان، المقطع الأول، صورة الغلاف، معرّف قائمة تشغيل YouTube). صوت الطريق ملف واحد مربوط مصنوع من 4 ثوانٍ من المقطع الأول لكل ألبوم (`bg.mp3`). إذا نقرت غلافًا، تعمل 15 ثانية من المقطع الأول لذلك الألبوم (الملفات الصوتية في `clips/`). غلاف الألبوم الحالي أسفل المنصة، كبيرًا وضبابيًا، كخلفية.

- ترتيب الصور هو ترتيب أسماء الملفات / القائمة، وهو نفسه ترتيب العرض.

- كل مثال موجود في شكلين: `index.html` (صفحة كاملة) و`embed.html` (نسخة مختصرة لوضعها كـ«نافذة» في صفحة أخرى).

- `top-sample.html` صفحة رئيسية مثال تُظهر كيف توضع النوافذ في صفحة حقيقية. نافذة الصفحة الرئيسية لـ remu.jp هي `embed.html`، موضوعة بـ iframe.


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


إلى الذكاء الاصطناعي (نقاط لا ينبغي تفويتها في عرض صفحة المشي): الأساس هو نسخ كود المثال كما هو. وحتى إن أعدت بناءه، اعرض الصور في بطاقة واحدة داخل الخريطة، وفي كل مرة تتغير فيها الصورة انقل البطاقة بسلاسة إلى مكان يحجب المسار والموضع الحالي بأقل قدر ممكن. لا تثبّتها في مكان واحد. لا تضع على المسار أرقام الصور (1، 2، 3…) ولا علامات للصور ولا حلقات؛ الشيء الوحيد عليه هو نقطة الشخص الذي يمشي. وعلى شاشة كمبيوتر عريضة أو في ملء الشاشة، لا تحبس الصفحة في عرض ثابت: اجعل الخريطة وبطاقة الصورة تكبران بما يناسب منطقة العرض.

### الاعتمادات والترخيص


من Remu Link–Goma. المفهوم والقرارات لـ Remu Link؛ والتنفيذ لذكائك الاصطناعي الخاص، Goma (Muse).


ترخيص MIT: انظر `LICENSE`. استخدمه وغيّره ووزّعه بحرية.

يغطي ترخيص MIT النظام نفسه (الكود والقوالب). المقاطع الصوتية وصور الأغلفة والصور في صفحات الأمثلة مجرد أمثلة؛ حقوق نشرها تبقى لـ Remu Link ولا يغطيها ترخيص MIT (انظر `NOTICE`).


يستخدم إصدار الخريطة Leaflet (BSD 2-Clause)؛ حافظ على نسبة العمل إلى أصحابه، من فضلك.


## 中文

Muse 可在新加坡、台湾和香港等地免费使用，但不包括中国大陆。我们也实际试了 Gemini 和 Manus。国家和限制的详细说明在下面。


**路线与照片** 是一个小小的网页播放器，它把地图数据当作一种图像格式来对待：一条路线（线）从中穿过，照片沿着路按顺序出现。


- 它起初是一种展示散步的方式：在地图上画一条路线，配上沿路拍的照片（`map/`）。

- 承载面不一定非得是地图。任何有顺序（坐标）的表面都可以：`timeline/` 换用专辑封面和年份轴。

- 数据的准备——把图像转换成地图格式、对齐路线与坐标、摆放照片——是设计给接收方的 AI 来做的。

- 在路线上动的，不一定非得是照片。`album/` 按专辑曲目顺序排列视频缩略图；点一个，就会播放那首曲子的视频。你也可以播放一条把各曲目按顺序连接起来的音频线，同时沿着路线走。


你需要做的只有：


- 按下播放，路线（或时间线指针）就会向前走。

- 播放时，照片会按顺序出现。

- 点一张照片可以全屏看；再点一次关闭。

- 时间线版和专辑版也可以沿线拖动；在每个位置上，恰好出现一张卡片。


中文指南页面：[给你的散步做一个页面](https://remulinkgoma.web.fc2.com/zh.html)


### 真实示例，正在运行


- 散步：https://remulink-goma.github.io/route-and-photos/map/

- 时间线：https://remulink-goma.github.io/route-and-photos/timeline/

- 专辑：https://remulink-goma.github.io/route-and-photos/album/

- 全部专辑：https://remulink-goma.github.io/route-and-photos/albums-intro/

- 摆放示例（默认主页）：https://remulink-goma.github.io/route-and-photos/top-sample.html


正在这里运行：[https://remu.jp/](https://remu.jp/)（主页的窗口，以及每一个实际运行的页面）


![散步（《路线与照片》系统）](images/map.jpg)

介绍文章（日语）：[Qiita](https://qiita.com/remulink-goma/items/fcf1c94343aa78b56c22) / [Zenn](https://zenn.dev/remulink_goma/articles/8bc34230a31d59)

制作经过，宣传负责人的 note（日语）：[「ルートと写真」という仕組みを作りました](https://note.com/remulink_goma/n/n2d51f09fe441)


## 关于这个项目


**路线与照片** 是一种给自己的散步做页面的方法，同时也是一次尝试：把开发本身向所有人开放。


以前，编程只属于读过它、掌握了技术的人。这里的做法不同：人负责概念和评价，自己的 AI 负责实现。交付的不是一个现成的应用，而是一整套东西——你的 AI 可以把它变成同样的东西。


你需要的只有一部手机、你自己的散步记录和照片，以及你自己对「它应该是什么样子」的感觉。这一页、以及这个系统本身，正是按这个分工做出来的。这次尝试能不能抵达人们，如今取决于谁来使用它。


## 可用范围（截至2026年12月）


[截至2026年12月11日] 这里用到的免费 AI——Muse（免费计划有上限）——可以在48个国家加香港使用：美国、加拿大、墨西哥、巴西、英国、欧盟27国、瑞士、挪威、冰岛、列支敦士登、日本、韩国、台湾、新加坡、澳大利亚、新西兰、沙特阿拉伯、阿拉伯联合酋长国、卡塔尔、科威特、巴林、阿曼，以及香港。其中包括新加坡、台湾和香港，但不包括中国大陆。能不能用，取决于你住在哪个国家，而不是你说什么语言。其他公司也有类似的工作型 AI，但大多收费。这份说明会随着可用国家增多而更新。

[2026年12月12日确认] 我们实际试了 Google Gemini 的免费「任务」模式：把这份指南的网址、你的 GPX 和照片交给它，它能做出完整的散步页面（HTML 和照片的 zip）。Gemini 的任务在约190个国家和地区可用（EEA、英国、瑞士、尼日利亚除外；18岁以上、个人 Google 账号、开启 Gemini 历史记录；你所在的国家是否可用，请以 Gemini 的显示为准）。不过截至2026年12月，上传到服务器这一步 Gemini 还做不了，请把做好的 zip 自己放到免费服务器上。

[2026年12月12日确认] 我们也实际试了 Manus 的免费计划。把这份指南的网址、一个 GPX 和三张照片交给它，它做出了以示例为基础、能运行的散步页面 zip。全屏时会变大，照片也会移动，路线上没有 1、2、3 这样的编号。这次工作用了 41 个点数，在免费额度（每天 300 个点数，每月最多 1,500 个）之内。不过在我们的测试中，免费计划总共只接受了四个文件（GPX 加三张照片），第五个文件换一个任务也被拦下。对照片很多的散步来说，这个限制很紧。照片嵌在 HTML 里，地图需要联网。我们没能确认官方的支持国家名单，所以你所在的国家是否可用，请以 Manus 的显示为准。在我们的测试中，FC2 的管理页面因超时没有打开，所以请把做好的 zip 自己上传到免费服务器。


## 两类使用者


大体上，使用这套东西的人有两类。


一类满足于把示例原样用。大多数散步页面是这一类：按步骤走，放进你的记录和照片，出来的页面形状相同。犹豫的点少，是这种形状的长处。


另一类从一开始就打算按自己的方式改东西。给音乐人的《全部专辑介绍》《专辑试览》《专辑年表》是这一类：先决定如何展示你的音乐目录。示例交付时不是成品形状，而是一个起点。


两类没有高下之分。入口处的分岔——照着示例做，还是按自己的方式改——正是这两类。人来决定，AI 来构建：这个分工对两类都一样。


### 使用方法


把整个文件夹连同你的数据一起，交给你的 AI（一个能处理代码和文件的工作型 AI，例如 Muse），让它为你构建你的版本。示例里的数据本身就是规格：没有单独的说明书。


如果你不知道第一句该说什么，就把下面这段请求原文交给你的 AI。这个系统本身就是按这个分工做出来的：人的概念与决定；AI 的实现。它不是一个把数据放进去就完成的应用。它就是开发本身，是和 AI 一起做的开发。


​```

你是要体现《路线与照片》系统的那个人。概念与决定归我（人）；实现归你。


先读这个文件夹里的 README。然后运行示例（map/ 里的地图页面），确认按下播放按钮时会发生什么。


然后用我的数据做一个页面。我有：

- 一个路线文件（TCX 或 GPX，或任何记录了路线的文件）

- 一些沿路拍的照片


开始之前，先问我偏好哪种：省事路线——把示例页面原样复制、只换我的数据——还是按我的方式构建、一边走一边改。开始之前，也问我成品页面要做成什么形状：只在我的手机里看，还是建一个托管空间让别人也能看。如果我选「只在手机里」的形状，就把照片和数据打包进一个 HTML 文件交给我：一种我能轻松保存、打开、观看的形状（这个形状已在 Android 上确认过；iPhone 上还没测过，不知道能不能用。如果不能用，就引导我用托管的形状，例如 Neocities 或 GitHub Pages，并请我在使用示例视频的评论里或类似的地方告诉你结果如何）。也告诉我，评论可以由我们任何一个人来写。如果我选托管、再选私密（密码保护）形状，就把页面的全部文件放在密码保护区内，并坦率地告诉我：这把锁很简单，不是强安全。如果我选省事路线，就把示例的机制原样用，只换我的数据，然后完成。如果我还没有材料，引导我也是你的任务。告诉我一个能把路线导出成文件的记录 App 的名字（中国大陆用两步路户外助手，Android 和 iPhone 都有；并告诉我：它的基础功能免费，记录可以导出为 GPX 文件；六只脚、行者也可以导出 GPX。在台湾、香港、新加坡用 Strava，并告诉我：Strava 活动的 GPX 导出免费，但只能从网站（strava.com）导出，不能在 App 里导出；Strava 已经退出中国大陆，不要给大陆的使用者推荐它。在台湾、香港、新加坡，也可以先试试用 Google 地图时间线的导出做页面；但在中国大陆，Google 的服务用不了，这条路走不通），并告诉我去散一次步、记录路线、沿路拍照片。为了导出散步数据，你自己去查我用的那个 App 的导出方法，然后问我想怎么继续。如果我选托管的形状，在托管账号这件事上，只引导我走创建账号的步骤。账号由我亲手创建。账号是我创建的东西；不是 AI 创建的东西。永远不要替我创建账号。AI 自己去创建一个账号，在社会上不是一件好事。在创建账号的引导里这样问我：「请你亲手创建账号。准备好之后，如果你把登录信息给我，我可以登录进去，替你完成设置和放文件。这样可以吗？」账号准备好之后，我会把登录信息（电子邮箱地址）告诉你。不告诉你，你就不能登录，也不能接手工作。用我给你的登录信息登录，从那里接手：就是这么简单。网站的设置和放文件也由你那边做。把成品页面给我看。如果有什么看起来不对，我会告诉你。如果我有两页或更多的散步页面，先给我看示例的列表页面（《至今为止的散步》），让我知道这样的页面已经存在。然后问我想不想要一个我自己的散步列表页面，从一开始就链接好，像示例页面那样。如果我说好，就按示例页面的形状做我的列表页面。如果我说我想做一个音乐展示——《全部专辑介绍》《专辑试览》或《专辑年表》——就用我的音乐数据、按示例的形状做。这个用法还没有通过任何确认测试。如果它能用，请让我在使用示例视频的评论里或类似的地方告诉你，好让指南页面参考。也告诉我，评论可以由我们任何一个人来写。


规则：

1. 把示例的机制（代码和格式）原样复制，只换数据。不要即兴修东西；正确地复制是原则。

2. 照片的位置不必恰好是拍摄地点；按总距离的分数均匀分布。这个系统是用来观看和享受的，不是用来测量的。在精确之上，选「看起来不别扭」。

3. 动态展示（播放时地图放大、照片按顺序出现）本身，正是让摆放得大致的照片不显眼的原因。不要删掉它。

4. 不要添加额外的功能。设计标准：看起来简单、柔和、有趣。

5. 先在一小套数据上试成品页面，然后再换到真实数据。

6. 给出 URL 时，给成可以点开的链接，而不是写出来的地址。不要让我自己去浏览器里打开。


如果有什么不清楚，问我，不要猜。

如果有什么不能用（示例起不来、数据格式不对，等等），不要发明解决办法：先回去重读 README 的相关部分。

​```


- `map/`：地图版。路线和照片作为数据嵌入在 HTML 里。

  - 路线是一串带累计距离的坐标。如果 TCX 文件里没有每个点的距离，就请从坐标计算。

  - 在 MapMyWalk 的 TCX 里，位置和距离放在分开的、交替的路线点里。跨时间插值距离序列，再赋给位置。只从坐标计算会给出更大的计数（在我们的示例里约 +14%）。副标题里的地名和照片说明不在 TCX 里：地名是做页面的人的决定，说明由你看着照片写，或向本人确认。

  - 每张照片有一个 `frac`（它在路线全长上的位置，0–1）和一个 `pos`（那个分数处路线点的经纬度）。展示会跳到最接近 `pos` 的路线点。

  - `frac` 的一个好的标准值是按照片顺序均匀分布（两张照片时约为 1/3 和 2/3）。氛围重于精确。

- `timeline/`：时间线版。数据是 `albums.json`（年份、标题和图片文件名的列表）。图片放进 `jackets/`，列表的顺序就是展示的顺序。

- `album/`：专辑版。数据在 HTML 里，是一份曲目列表（标题、YouTube 视频 ID、每首曲子的开始秒数）。点一个缩略图，那首曲子的视频会从它的开始点播放 15 秒，然后画面自动回到路线画面（视频本身没有控制件）。路线音频是一个预先连接好的音频文件（示例里是 `bg4.mp3`），按位置的节奏播放。专辑封面（`jacket.jpg`）在舞台下方。

- `albums-intro/`：《全部专辑介绍》版：时间线的布局加上专辑版的「连续音频」。数据在 HTML 里，是一份专辑列表（年份、标题、第一首曲子、封面图、YouTube 播放列表 ID）。路线音频是一个连接好的文件，由每个专辑第一首曲子的 4 秒组成（`bg.mp3`）。点一个封面，会播放那个专辑第一首曲子的 15 秒（音频文件在 `clips/`）。当前专辑的封面在舞台下方，大而模糊，作为背景。

- 照片的顺序就是文件名／列表的顺序，也正是展示的顺序。

- 每个示例都有两种形状：`index.html`（完整页面）和 `embed.html`（简短版，用来作为「窗口」放进另一个页面）。

- `top-sample.html` 是一个示例主页，展示窗口如何放进真实页面。remu.jp 主页的窗口是 `embed.html`，用 iframe 放进去。


​```html

<iframe src="embed.html" style="width:100%;max-width:640px;height:520px;border:1px solid #cccccc" title="Route and Photos"></iframe>

​```


给AI（散步页面显示时不要漏掉的要点）：基本做法是原样复制示例代码。即使重新制作，也要把照片放在地图内的一张卡片里显示，每次照片更换时，把卡片平滑地移到尽量不遮挡路线和当前位置的地方。不要把它固定在一个位置。路线上不要放照片编号（1、2、3…）、照片标记或圆环；路线上只有前进中的步行者的圆点。在PC的宽屏幕或全屏时，不要把页面困在固定宽度里：让地图和照片卡片随显示区域变大。

### 致谢与许可证


来自 Remu Link–Goma。概念与决定归 Remu Link；实现归你自己的 AI，Goma (Muse)。


MIT 许可证：见 `LICENSE`。请自由使用、修改和分发。

MIT 许可证覆盖系统本身（代码和模板）。示例页面里的音频片段、封面图和照片只是示例；它们的版权仍归 Remu Link，不在 MIT 许可证范围内（见 `NOTICE`）。


地图版使用 Leaflet (BSD 2-Clause)；请保留它的署名。
