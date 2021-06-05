# 02 シーンとGameObject・コンポーネント

## 1 

### 1.1 シーン
さて、基本操作が確認できたところで、実際にゲームを作っていく工程に入ります。今回のチュートリアルでは、**弾転がしゲーム**を作ろうと思います。

ここでメニューからFile > Saveを選択し、今の作業内容を保存しておきます。

次にFile > New Sceneを押します。

![image](https://user-images.githubusercontent.com/16096562/120875441-cbf65300-c5e6-11eb-8567-997fb2584108.png)

Basic (Built-in) を選択して`Create`を押します。

![image](https://user-images.githubusercontent.com/16096562/120875467-f0522f80-c5e6-11eb-9935-d9373105f5ee.png)

画面からカプセルが消え、もとのまっさらな状態に戻りました。

さきほどまでの作業内容はどこに行ったのでしょう？

Projectウィンドウを開き、Assets/Scenesフォルダを見てましょう。

![image](https://user-images.githubusercontent.com/16096562/120875620-bc2b3e80-c5e7-11eb-94ae-98d659b4db3d.png)

SampleScene.unityというファイルがあります。さきほど配置したカプセルなどはこの中に保存されています。

Unityでは、配置したオブジェクトは`Scene`という概念で管理され、ファイルに保存されます。Sceneは複数作成することができ、必要に応じて切り替ることができます。

たとえば、ゲームのタイトル画面、メイン画面、リザルト画面をそれぞれシーンとして作成し、ゲームの進行に合わせ切り替える、といった使い方をするわけです。

では、いま新規に作成したシーンを保存しておきましょう。

![image](https://user-images.githubusercontent.com/16096562/120875702-26dc7a00-c5e8-11eb-92e2-cfdc8a01e2df.png)

メニューから File > Save As... で、Assets/Scenes内`Main.unity`という名前で保存しておきます。`Assets`以下の階層であれば他の場所に保存することもできます。

![image](https://user-images.githubusercontent.com/16096562/120875798-abc79380-c5e8-11eb-9f49-ebee3385b7a4.png)

Projectウィンドウを確認すると、MainとSampleSceneのふたつができています。それぞれダブルクリックして開くと編集することができます。

![image](https://user-images.githubusercontent.com/16096562/120875831-d6b1e780-c5e8-11eb-8243-d76bc518037d.png)

## 1.2 オブジェクトの作成とコンポーネントの追加

それではMainシーンに戻って、玉転がしのステージを作っていきましょう。

Hierarchyから + > 2D Object > Planeを選択します。

![image](https://user-images.githubusercontent.com/16096562/120875919-3f995f80-c5e9-11eb-92cd-50c945583141.png)

平面があらわれました。

![image](https://user-images.githubusercontent.com/16096562/120876012-69eb1d00-c5e9-11eb-9b6f-61eaf80a5c47.png)

ちょっと中途半端な位置に出現してしまったので、位置を調整します。HierarchyでPlaneが選択された状態にして、Inspectorを見てみます。

![image](https://user-images.githubusercontent.com/16096562/120876061-a3238d00-c5e9-11eb-9412-07e5629664d7.png)

このように、オブジェクトを選択状態にすると、Inspectorで詳細な情報を確認・編集することができます。
なにやらいろいろ表示されていますね……

ひとまず見るべきは「Transform」と書かれたセクションです。
ここにはオブジェクトの位置や回転、大きさなどを設定するところです。

Positionの欄がキモい小数になっているので、ぜんぶ0にして原点に移動させてしまいます。

![image](https://user-images.githubusercontent.com/16096562/120876166-26dd7980-c5ea-11eb-9159-7dfd8e33eee4.png)

ちょっと変化が分かりにくいですが、これでOKです。Planeが原点に移動しました。

![image](https://user-images.githubusercontent.com/16096562/120876175-352b9580-c5ea-11eb-90ad-07cd75578c10.png)


玉を転がすための平面ができたので、こんどは玉を配置します。

さきほどと同様にHierarchyから + > 3D Object > Sphere を選択します。

![image](https://user-images.githubusercontent.com/16096562/120876248-aa976600-c5ea-11eb-8178-96c810883264.png)

こちらもほどよい場所に配置しておきます。

![image](https://user-images.githubusercontent.com/16096562/120876576-791f9a00-c5ec-11eb-83f4-9644928de394.png)

最低限玉と平面が配置できました。

ここで、一度Playしてみましょう。

![image](https://user-images.githubusercontent.com/16096562/120876608-abc99280-c5ec-11eb-8714-15a951c84382.png)

良い感じに画角に映っていますが……玉が落ちませんね。

実は、Sphereを置いただけでは玉は物理的な振る舞いをしません。この玉に物理演算用の**コンポーネント**を取り付ける必要なあります。

なんのこっちゃですが、ひとまずやってみましょう。Sphereを選択状態にしてInspectorを見ます。

![image](https://user-images.githubusercontent.com/16096562/120877069-6d81a280-c5ef-11eb-8acf-3f3a408e7189.png)

ウィンドウ下部の`Add Component`を押して、Rigidbodyコンポーネントを追加します。

![image](https://user-images.githubusercontent.com/16096562/120877121-b2a5d480-c5ef-11eb-8004-d74606a4dfe0.png)

SphereのInspectorにRidigbodyと書かれたセクションが増えました。これでOKです。

![image](https://user-images.githubusercontent.com/16096562/120877147-cfdaa300-c5ef-11eb-86b4-d6edc32e6e1d.png)

では、もういちどPlayしてみます。

![image](https://user-images.githubusercontent.com/16096562/120877225-57281680-c5f0-11eb-810d-6d37b91bbaaf.png)

Sphereが落下して、Planeに落ちるようになりました！わかりにくければ、いろいろ高さを変えて試してみましょう。

## 2.2 GameObjectとコンポーネント

今やったように、Unityでは**オブジェクトにコンポーネントを取り付けることによって、オブジェクトの振る舞いを決定します**。
`Rigidbody`は「剛体」、すなわち落下したり、衝突したりといった物理的な物体の基本的な性質を実現するための**コンポーネント**です。

また、UnityではSphereやPlane、CameraやDirectional Lightなどのシーン上に配置されたオブジェクトのことを**GameObject**と呼びます。Unityではシーン上に存在する物体はすべてGameObjectであり、そこに複数のコンポーネントが取り付けられていきます。

Inspectorを見てみると、Rigidbodyのほかにもいろいろなコンポーネントがつけられていることが分かると思います。Sphereの例では、4つのコンポーネントがあらかじめ取り付けられています。

- Transform
  - 位置・姿勢・大きさをコントロールするコンポーネント
- Sphere (Mesh Filter)
  - 3Dモデルを取得するためのコンポーネント
- Mesh Renderer
  - 3Dモデルを描画するためのコンポーネント
- Sphere Collider
  - 球体の当たり判定を設定するコンポーネント

ほかにも、Main CameraであればCameraコンポーネント、Directional LightであればLightコンポーネントが取り付けられています。

試しに、Cameraコンポーネントのチェックを外した状態でゲームをPlayしてみましょう。

![image](https://user-images.githubusercontent.com/16096562/120877732-28f80600-c5f3-11eb-9ecd-aecc78c32dc3.png)

Gameビューに「Display 1 1No cameras rendering」と表示され、真っ暗な画面になってしまいました。
Main CameraはCameraコンポーネントによって画面を描画していたのでした。

![image](https://user-images.githubusercontent.com/16096562/120877745-3b723f80-c5f3-11eb-9407-28c0deb85753.png)


このように、SphereもPlaneもMain CameraもDirectional Lightも、プレーンなGameObjectに対してコンポーネントが設定されることでそれぞれの性質を持っていることがわかります。もしこれらのコンポーネントを取り外してしまえば、SphereもCameraも同じです。

さきほどはHierarchyのメニューからPlaneやSphereを作成しましたが、あれはあらかじめコンポーネントが取り付けられた状態のGameObjectを作成する機能だったわけです。