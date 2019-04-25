# 授業の流れの説明
- ゲームに機能を追加するにあたって、やや高度な内容を扱っていく
    - データの保存
    - 非同期処理
    - アルゴリズム
    - その他

# バージョンについての話
Unity 2019 と Visual Studio 2019 がリリースされました。ここで一度、Unity と Visual Studio のバージョンについて話しておきたいと思います。

- Unity の主な現行バージョン
    - 2017.4.x
    - 2018.2.x
    - 2018.3.x
    - 2019.1.x
- Visual Studio の現行バージョン
    - 2017
    - 2019

確認事項

- バージョンの確認方法
- Unity Hub
- おすすめのバージョン
- 正しくセットアップされているか確認する方法
- 正しくセットアップされていない時は

（※）この授業では Unity 2018.2, Visual Studio 2017 を標準とします。

# 今回やること
データを（永続的に）保存する方法を学ぶ。データを保存する方法はいくつもあるが、どのような場合にどの方法を使うとよいかを知り、実装方法を学ぶ。

# PlayerPrefs を使ってデータを保存する

1. 空のプロジェクトを作る。
1. [PlayerPrefs1.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/PlayerPrefs1.unitypackage) をダウンロードしてプロジェクトにインポートする

解説

- PlayerPrefs は Unity が用意している最も簡単なデータ保存の仕組みです
- PlayerPrefs はキーを指定して Set?? でデータを保存、Get?? でデータを読み出せる
- データ型は int, float, string のデータが保存できる
- PlayerPrefs でデータを保存するとプラットフォームに応じて適切な場所にデータを保存する。なお Windows または Windows 上の Unity Editor の場合はレジストリに保存される

参考

- [UnityのPlayerPrefs保存場所はEditorとビルドで異なる](https://qiita.com/arumani/items/3067f4512e2ff30bbe71)
- [PlayerPrefs (Unity Documentation)](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html)

課題

PlayerPrefs に文字列のデータを保存し、レジストリを開いてどのように保存されるか確認しましょう。その文字列データを読み出して、Console に出力してください。

# JsonUtility を使ってデータを保存する

- [PlayerPrefs2.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/PlayerPrefs2.unitypackage) をダウンロードしてプロジェクトにインポートする

解説

- JsonUtility はクラスに保存されたデータ（メンバ変数）を JSON 形式と呼ばれる文字列データに変換、また逆変換するクラスです
- インスタンスを JSON 形式にすることをシリアル化（シリアライズ）、JSON 形式の文字列をインスタンスに復元することを逆シリアル化（デシリアライズ）といいます
- レジストリに保存されたデータの内容を確認してみましょう

# テキストデータをファイルに保存する

- [SaveToFile.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/SaveToFile.unitypackage) をダウンロードしてプロジェクトにインポートする

解説

- テキストデータを保存する実装は Unity 特有のものではなく C# の機能です
- Stream は閉じる前に Flush しましょう

# BinaryFormatter を使ってデータをファイルに保存する

- [BinaryFormatter.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/BinaryFormatter.unitypackage) をダウンロードしてプロジェクトにインポートする

解説

- BinaryFormatter はクラスの内容をまるごとバイナリデータにシリアライズできます
- 内容を解析することはやや難しいので、センシティブなデータを扱う時に使います
- スマホゲームの場合は「ゲームを中断・再開」する時のデータはこのやり方で保存していることが多いと思います

# まとめ

それぞれのやり方は、主に以下のような場合に使われます。

- PlayerPrefs
    - 簡単なデータ、かつ見られても、書き変えられても問題ないデータを保存するのに使う
    - 開発に慣れてくるとあまり使わなくなる
- JsonUtility + PlayerPrefs
    - 設定情報のような、「見られても、書き変えられてもよい」データを保存するのに使います
- BinaryFormatter
    - RPG のセーブデータのような、見られたり書き変えられたりすると困る、また大きいデータを保存するのに使います

# 課題

1. [SampleGame.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/SampleGame.unitypackage) をダウンロードしてプロジェクトにインポートして下さい
1. GameScene を起動して、WASD でキャラクターを動かし、「はじめから」ボタンを押すとキャラクターが最初の位置に戻ることを確認して下さい
1. これに以下の機能を追加して下さい
    1. 「セーブ」ボタンを押したら、現在位置を保存する機能
    2. 「つづきから」ボタンを押したら、セーブした場所から再開する機能
1. 条件として、アプリを終了し再起動しても（Unity Editor の場合は実行を停止・再開しても）データが保存されている（永続的に保存される）ようにしてください
