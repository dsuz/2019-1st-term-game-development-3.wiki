# 今日のテーマ

スマートフォン開発の準備として、以下を行う。

- Unity Remote のインストールと設定
- タッチ入力への対応方法を学ぶ
- Game ウィンドウのアスペクト比を設定する

# Unity Remote を使う

以下の手順で Unity Remote をセットアップし、Game ウィンドウの画面を

1. スマートフォンに Unity Remote 5 をインストールする
   - iOS の場合は App Store で、Android の場合は Play Store で "unity remote" で検索し、見つかった Unity Remote **5** をスマホにインストールする
2. Unity に Platform（スマホの OS）に応じた追加コンポーネントをインストールする
   - iOS の場合は iOS Support を、Android の場合は Android Support をインストールする
   - 追加コンポーネントがインストールされているかどうかは、Build Settings を見ることで確認できる
     - ![image](https://user-images.githubusercontent.com/4126881/58622652-0f869a00-8307-11e9-9b3f-b6724c4b4a7b.png)
3. Android の場合は、Android SDK をダウンロードしてインストールする
   - https://developer.android.com/studio/ を開き、ページの下の方にある「コマンドライン ツール」をインストールすればよい
   - Android Studio をインストールすれば Android SDK も一緒にインストールされるが、そうするとストレージ使用量が大きくなる
   - Command Line Tools をインストールすれば Android SDK はインストールされるので、そちらの方がストレージ使用量が少なくて済む
   - zip ファイルをダウンロードしたらそれを展開し、/tools/bin に ある sdkmanager.bat をコマンドラインから以下のように起動する（Java の Runtime がインストールされていない場合はエラーになるので、インストールする）
     - sdkmanager "platform-tools" "platforms;android–27" "build-tools;27.0.3"
     - sdkmanager "extras;google;usb_driver"
     - （参考）[Android 環境の設定](https://docs.unity3d.com/ja/2018.2/Manual/android-sdksetup.html)
   - tools を展開したパスを Edit メニュー > Preferences... から External Tools の Android SDK に設定する
     - ![image](https://user-images.githubusercontent.com/4126881/58625825-3a282100-830e-11e9-977b-1a56e5ffe94f.png)
   - Android スマホの USB デバッグを有効にする
4. iOS の場合は、iTunes をインストールする
5. スマホと PC を USB ケーブルで接続する
6. スマホで Unity Remote 5 を起動する
7. Unity で適当なプロジェクト（空でもよい）を開き、Edit メニュー > Project Settings > Editor を開き、Unity Remote の項目 "Device" を設定する
   - Android の場合は "Any Android Device" を選ぶ
   - iOS の場合は iPhone の機種名を選ぶ
8. シーンを実行し、Game ウィンドウの画面がスマホに表示されれば OK

## 参考

- [「Unity Remote 5」の使い方](https://vracademy.jp/vrunner/2017/08/unityremote/)

# タッチ入力の制御方法

タッチ入力を制御するには大きく分けて以下の３つの方法がある。

1. uGUI を使う
2. Input.touches を使ってタッチを検出する
3. CrossPlatformInput を使う

それぞれの例を通じてタッチ対応の手法を学ぶ。

## 準備

1. [Standard Assets](https://assetstore.unity.com/packages/essentials/asset-packs/standard-assets-32351) の CrossPlatformInput のアセットをインポートする
   - 以下のものだけインポートすればよい
   - ![image](https://user-images.githubusercontent.com/4126881/58637156-e2e57900-832c-11e9-8f3c-1676caa988db.png)
2. [CrossPlatform.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/CrossPlatform.unitypackage) をダウンロードしてプロジェクトにインポートする

## uGUI を使ってタッチ入力を検出する

uGUI はマウスの入力もタッチの入力も同じように検出することができる。

1. /Assets/CrossPlatform/uGUI シーンを開き、実行する
2. PC からマウスでボタンをクリックしても、Unity Remote からボタンをタッチしてもキャラクターが上下左右に動くことを確認する

### 説明

1. Image に EventTrigger を追加して Pointer Down/Up の入力を検出している
   - Button も使っているが、これは「押された時に見た目を変える」ためだけに使っている
2. なぜ Button で入力を検出せず、わざわざ EventTrigger を使ったのか？

## Input.touches を使ってマルチタッチに対応する

1. /Assets/CrossPlatform/MultiTouch シーンを開き、実行する
2. 画面をマウスでクリックしても、Unity Remote からタッチしても、クリック/タッチした場所にエフェクトが生成されることを確認する
3. スマホ上で「同時に複数の箇所をタッチしたら複数の箇所にエフェクトが表示される」ことを確認する

### 説明

1. 該当の処理は PointerEffectController で制御されている
   - マウスをクリックした時と「一か所だけタッチ」した時の処理は共通であるが、同時に複数のタッチがある場合は Input.touches を使って別の処理をしている
2. マルチタッチの処理を外した場合にどのような挙動になるのかを確認する
   - これが問題であること、つまり、マルチタッチ対応の必要性を確認する

## CrossPlatformInput を使う

1. File メニューの Build Settigs... から Android または iOS に Switch Platform する
   - Platform 一覧から切り替えたい Platform を選んで、Switch Platform ボタンをクリックする
2. /Assets/CrossPlatform/VirtualStick シーンを開く
3. 画面にバーチャルスティックが表示されていない場合は Mobile Input メニュー > Enable を選ぶ
   - 既に表示されていた場合は Mobile Input メニュー > Disable を選んで一度非表示にしてみる
   - バーチャルスティックが表示されていない場合はキーボードやジョイスティックで、表示されている時はバーチャルスティック（と仮想ボタン）で操作できる
4. バーチャルスティックが表示された状態でシーンを実行し、Unity Remote からも操作できることを確認する 

### 説明

1. 入力検出は PlayerControllerWithCrossPlatformInput 内でやっている
   - UnityStandardAssets.CrossPlatformInput を using して、いつもは Input クラスを使っている所を代わりに CrossPlatformInputManager に置き換えているだけである
2. MobileSingleStickControl の子オブジェクトで、InputManager に Axis を送っている
   - Name を変えることで異なる Axis を送ることができる
   - バーチャルスティックは設定を変えることで、「水平のみ/垂直のみ/水平・垂直の両方」の入力を受け付けるように変更できる
3. MobileSingleStickControl のプレハブが Project のどこにあるのか確認する
   - /Assets/Standard Assets/CrossPlatformInput/Prefabs/ の下にある

# Game ウィンドウのアスペクト比を設定する

Unity Remote に表示した画面がゆがむ場合は、Game ウィンドウのアスペクト比を調整することで対応する。

## 参考

1. [ゲームビュー](https://docs.unity3d.com/ja/2018.1/Manual/GameView.html)
   - 「ゲームビューコントロールバー」の箇所

# まとめ

1. Unity Remote を使うことで、ビルドしなくても、または Windows + iOS の組み合わせでも開発作業ができる
2. スマホ対応する場合はタッチ入力（特にマルチタッチ）を考慮した修正が必要になる場合がある
3. タッチ入力に対応する場合は以下のような方法がある
   - uGUI を使う
   - Input.touches を使う
   - CrossPlatformInput を使う

# 最後に

1. 今までに作ったものでスマートフォン対応できそうなものに対応を施してみましょう
2. 今までに作ったものでそういうものがない場合はスマートフォンが前提のものを作ってみましょう

