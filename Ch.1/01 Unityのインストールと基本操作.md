# 01 Unity のインストールと基本操作

## 1 Unity のインストール

### 1.1 Unity のバージョン

すでにインストール済みの方もいると思いますが、Unityのバージョンによって微妙に操作や機能が変わったりするので、できればバージョンをそろえた方がいいと思います。

今回はUnity 2021.1で解説していきます。

> Unityに限らず、こういう時に環境をそろえるのが地味に重要だったりします。のちのちトラブルがあったとき、実はUnityのバージョンが違うのが原因だった！みたいなことがあるとなかなかつらいです……余分なトラブルの原因を取り除くと、問題が解決しやすくなります！

### 1.2 Unity Hub のインストール

さて、今回はUnityをインストールするために、公式が提供するUnity Hubというツールをインストールします。……なんだかややこしいですが、Unity Hubは複数バージョンのUnityをインストールしたり、プロジェクトを一元管理したりできるソフトウェアで、現在Unityをインストールする際のスタンダードとなっています。長いものに巻かれていきましょう。

[Unity Hub はこちらから](https://unity3d.com/jp/get-unity/download)

「Unity Hub をダウンロード」からインストーラをダウンロードします。

![image](https://user-images.githubusercontent.com/16096562/96891476-abe4aa00-14c3-11eb-934d-3578927ce5ee.png)

インストーラを実行してUnity Hubがインストール出来たら、早速Unity Hubを開いてみましょう。
初回はUnity IDの設定を要求されます。これはライセンス認証に必須なので、登録・ログインしてください。

### 1.3 Unity のインストール
さて、Unity Hubのインストールが終わったので、Unity本体をインストールしていきましょう。

「インストール」タブを開いて、右上の「インストール」ボタンからインストールします。

![image](https://user-images.githubusercontent.com/16096562/120179782-f4c4c400-c245-11eb-96e3-ab215210431b.png)

インストールするUnityのバージョンの選択を求められます。このチュートリアルでは2020.1.9f1を使用しますが、2020.1まで一致していればほとんど差異はないので、それより下の桁はあまり気にしなくて大丈夫です。

![image](https://user-images.githubusercontent.com/16096562/120179863-13c35600-c246-11eb-8353-c6d71972d4f8.png)

追加のモジュールを選択します。たとえば、Android向けにビルドする場合、Android Build Supportが必要……といった感じです。

このチュートリアルにおいては、「Microsoft Visual Studio Community 2019」（Macの方は「Visual Studio for Mac」） だけチェックを入れ、あとは空でOKです。

また、エディタの表示言語を日本語にすることができますが、このチュートリアルではデフォルトの英語で進めていきます。

> Unityは長い間英語表示しかなく、日本語に対応したのは比較的最近のことです。なのでWebを探してもほとんどの記事では英語表示で説明されています。キーワードでググる際も英語で調べないと情報があまりヒットしません（用語などが微妙に日本語に訳されているため）。英語表示に慣れちゃうのがおすすめです。

![image](https://user-images.githubusercontent.com/16096562/96892879-0e8a7580-14c5-11eb-99cd-7104c8d72ba0.png)

さて、インストールを待ちましょう。

「インストール中」の表示が消えたら準備完了です！

## 2 エディタの基本操作

### 2.1 新規プロジェクトの作成

Unity Hub で「プロジェクト」タブから「新規作成」ボタンを推してプロジェクトを作成します。

今回、プロジェクト名は「FirstStepToUnity」として作成します。テンプレートは色々ありますが、今回は基本の「3D」テンプレートで始めます。

![image](https://user-images.githubusercontent.com/16096562/96898498-bce4e980-14ca-11eb-9a01-96e959e6ec68.png)

ちょっと待つとUnityが起動します。さあ、これがこれからシバくことになるエディタの画面です！

![image](https://user-images.githubusercontent.com/16096562/96899031-5d3b0e00-14cb-11eb-8a48-cc7d18e03f58.png)

### 2.2 各部の説明とウィンドウ操作

![image](https://user-images.githubusercontent.com/16096562/96899744-39c49300-14cc-11eb-90e6-6b589ef1837b.png)

 - 再生/停止ボタン
    - ゲームを再生したり停止したりするボタンです。これから何度となく押すことになる。
 - シーンビュー (Scene View)
    - ゲーム内にオブジェクトを配置したり、確認したりするウィンドウです。一番見る。
 - ヒエラルキー (Hierarchy)
    - シーンに配置されたオブジェクトの一覧が表示されます。オブジェクトの階層構造を管理できる。
 - インスペクタ (Inspector)
    - 選択したオブジェクトのパラメータを設定するウィンドウ。
 - プロジェクト (Project Window)
    - プロジェクトに読み込んだ素材が表示される。あらゆる素材はここで管理する。
 - ゲームビュー (Game View)
    - ゲームを再生した際、ここでプレビュー表示されます。
 - コンソール (Console Window)
    - ゲームのログやエラーメッセージが表示されます。

ここでおもむろに、各ウィンドウのタイトル部分をドラッグでつまんで動かしてみましょう。ウィンドウを移動したり、独立させたり、くっつけたり、分割させたりできます。

![image](https://user-images.githubusercontent.com/16096562/96901231-f408ca00-14cd-11eb-8906-716cb0313000.png)
*君だけの変態的レイアウトをつくろう*

レイアウトを元に戻したくなったら、エディタ右上の「Layers」ドロップダウンメニューからレイアウトテンプレートを選択すればOKです。

![image](https://user-images.githubusercontent.com/16096562/96901384-261a2c00-14ce-11eb-86e2-480493148b39.png)

### 2.3 シーンの操作

さて、いよいよゲームにモノを配置してみましょう。

HierarchyからCreateボタンを押して、[3D Object]>[Capsule]を選択します。

![image](https://user-images.githubusercontent.com/16096562/96901733-9b85fc80-14ce-11eb-896d-3283d4abfdf8.png)

シーンにカプセルが追加されました。しかしなんだか遠いので、もっと近づいてみましょう。

![image](https://user-images.githubusercontent.com/16096562/96901932-db4ce400-14ce-11eb-9cd1-125865c22287.png)

ホイールを転がして拡大できます。

![image](https://user-images.githubusercontent.com/16096562/96903009-34694780-14d0-11eb-9aa8-a0f6648641ae.png)

Sceneビューでの操作は以下の通りです：

 - 移動: Alt+Ctrl+右ボタンドラッグ / 中ボタンドラッグ / 矢印キー左右
 - 回転: 右ボタンでドラッグ / Alt+左ボタンでドラッグ
 - 拡大: ホイール / Alt+右ボタンドラッグ / 矢印キー上下

使っているマウスのボタン数などに応じて使いやすい操作を選びましょう。

> Tips: 右ボタンを押しっぱなしにすると、キーボードのWASDキーで移動ができます。細かい操作が要るときに便利。

---

さて、ひとしきりカプセルを観察したところで、さっそくゲームを再生してみましょう。ウィンドウ上部中央の再生ボタンを押します。

画面が自動的にGameビューに切り替わり、ゲームが再生されます。

![image](https://user-images.githubusercontent.com/16096562/96903291-9d50bf80-14d0-11eb-85db-c91c641ab3b2.png)

何も表示されませんね……

じつは、ゲームに表示される画面は、Cameraオブジェクトによって映し出された景色です。このCameraがカプセルをとらえていなければ、ゲームに表示されません。

**ゲームを停止し**、Sceneビューに戻ります。Hierarchyから「Main Camera」を選択してみましょう。

![image](https://user-images.githubusercontent.com/16096562/96904361-f79e5000-14d1-11eb-9b54-77a89e097b1b.png)

**やっぱり！** カプセルがカメラの背後にいたんですね。

では、カプセルをカメラの視界の内側に移動させてあげましょう。Hierarchyから「Capsule」を選択して、「移動ツール」を有効にします。

![image](https://user-images.githubusercontent.com/16096562/96904629-5794f680-14d2-11eb-849b-03e394cba7da.png)

Sceneビューに表示された矢印を引っ張ると、Capsuleを移動させることができます。

![image](https://user-images.githubusercontent.com/16096562/96904729-798e7900-14d2-11eb-90e3-9deef1a5daee.png)

ついでに、今度は「回転ツール」を使用してカプセルを回転させてみましょう。

![image](https://user-images.githubusercontent.com/16096562/96904884-a773bd80-14d2-11eb-93ae-2475641b0fd0.png)

![image](https://user-images.githubusercontent.com/16096562/96905010-d8ec8900-14d2-11eb-8cf9-698c710f471d.png)

では、ここで再生ボタンを押してGameビューを確認します。

![image](https://user-images.githubusercontent.com/16096562/96905191-1bae6100-14d3-11eb-8492-288bd7ce53f4.png)

**やりました！** 傾いたカプセルが表示されました。