# 今日のテーマ

1. Unity のプロジェクトを Android 用にビルドし、Android デバイスにインストールして実行する
2. スマートフォン開発時に必要な設定等を学ぶ
3. 動作確認のためのログ収集の方法を学ぶ

# 準備

1. Android SDK をインストールし、Windows と Android で Unity Remote が使えるようにしておく。
   - 方法・手順については先週の授業内容を参照すること。
2. [CrossPlatform.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/CrossPlatform.unitypackage) をインポートする
3. Build Settings の Scenes In Build にインポートしたシーンを追加しておく
4. シーンを起動して、左上のボタンをクリックするとシーンが切り替わることと、Console にログが出力されることを確認しておく

# セットアップ

以下のように、ビルドの方式によってセットアップするツールが異なる。

1. mono を使う場合 → JDK (Java Development Kit) をインストールし、Unity を設定する
2. IL2CPP を使う場合 → JDK に加えて Android NDK (Native Development Kit) をインストールし、Unity を設定する

今回はまず mono を使う（理由は NDK の展開はかなり時間がかかるため）。

## JDK のインストールと設定

1. Unity の Edit > Preference から External Tools の JDK の項目の横にあるボタンをクリックしてダウンロードする
   - ![image](https://user-images.githubusercontent.com/4126881/59043871-01f98300-88b8-11e9-895f-effd3e06c0ae.png)
2. JDK をインストールしたら、Browse ボタンを押して JDK をインストールしたパスを指定する
   - ![image](https://user-images.githubusercontent.com/4126881/59044633-72ed6a80-88b9-11e9-8caa-4023ab66512b.png)
   - デフォルトのインストールパスにインストールした場合は Browse ボタンを押すと自動的に検出してくれる

# ビルド

1. File メニュー > Build Settings... から Android に Switch Platform する
2. File メニュー > Build Settings... から Build ボタンを押してビルドする
3. APK を保存する先を選ぶ
   - 慣例としては、Assets と同じパスに Builds というフォルダを作り、そこに APK を保存する
4. ビルドしてエラーになったらメッセージを確認する（エラーメッセージをすぐに消さないこと）
5. Bundle Identifier を設定する
6. 再度 Build を試みる - エラーになったら繰り返しトラブルシュートして、APK ファイルが生成されたらビルド成功
7. その次は Android のデバイスを接続して、Build And Run をする
8. 成功すれば、ビルド後に自動的にデバイスへのインストールが行われ、アプリケーションが起動する
9. もし何らかの理由で Build And Run できない場合は、Dropbox や USB ケーブルで接続して APK をデバイスにコピーしてインストールできる

# モニタからログを見る

Android デバイスに対して Build And Run できた場合は（Android デバイスが ADB・デバッグモードで接続されている場合は）以下のようにして Android デバイス上での Unity のログを見ることができる

1. Android SDK を設置したパスの下にある /tools/monitor.bat を起動して、Android Device Monitor を起動する
   - 起動にはかなり時間がかかる
2. LogCat というウィンドウに Unity の Console ログが表示される
3. 他のログも一緒に表示されるので、フィルタリングをするとよい

## 参考

[【Unity】Androidの実機上でDebug.Logの内容を確認する２つの方法](http://nn-hokuson.hatenablog.com/entry/2017/09/15/202720#Android-Device-Monitor%E3%82%92%E4%BD%BF%E3%81%86)

# スマホ用の設定

1. Edit メニュー > Project Settings > Player から設定できる
   - Resolution and Presentation カテゴリの Allowed Orientations for Auto Rotation で「どの向きで動作するか」を設定できる
2. シーン上の Canvas オブジェクトに追加した Canvas Scaler コンポーネントの設定 "UI Scale Mode" を "Scale With Screen Size" に設定して基準となる解像度を指定することで、スマホの解像度が異なっていても自動的に UI をスケーリングしてくれる

## 参考

- [端末を回転させた際の画面の向きを固定する](http://tsubakit1.hateblo.jp/entry/20140603/1401805997)
- [uGUIのレイアウトを理解する 〜 多種解像度対応 : Canvas Scaler](https://indie-du.com/entry/2015/01/21/200000)

# NDK でのビルド

IL2CPP でビルドするには、以下のようにして NDK を追加設定する。

1. Unity の Edit メニュー > Preference から External Tools の NDK の項目の横にあるボタンをクリックしてダウンロードする
   - ![image](https://user-images.githubusercontent.com/4126881/59039581-0c178380-88b0-11e9-9f6f-9995e3661cae.png)
   - 上のメッセージにあるように、r13b というバージョンをインストールする必要があるため、NDK のページからダウンロードしない方がよい
   - NDK は既により新しいバージョンがリリースされており、新しいバージョンをインストールすると「バージョンが違う」というメッセージが出て Unity を設定できない
2. ダウンロードした zip を展開して配置する
   - 展開には Windows の標準機能で展開すると遅いので、別にインストールした解凍ツールを使うとよい
   - WinRAR が比較的高速らしい
3. Browse ボタンをクリックして NDK を展開したパスを指定する
   - パスを間違えた場合はその旨を知らせるメッセージが表示されるので、改めて設定する
4. Edit メニュー > Project Settings > Player から PlayerSettings を開き、Other Settings カテゴリの Configuration - Scripting Backend に IL2CPP を指定する
5. Build Settings の Build System に Internal を指定する
6. これでビルドすることで IL2CPP でビルドできる