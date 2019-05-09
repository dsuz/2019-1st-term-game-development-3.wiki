# トピックス
1. GW 中にやっていたこと
2. GW 中に始めたゲーム
3. GW 中に学んだこと
4. GW 中に作っていたもの

# 今回やること
Unity からデータベースシステム (RDBMS, Sqlite) を使ってデータを入出力する

# セットアップ
## Sqlite のインストール
1. [Sqlite の公式サイト](https://www.sqlite.org/) から必要なファイルをダウンロードする
    -  Download ページに行き、"Precompiled Binaries for Windows" から "64-bit DLL (x64) for SQLite" を選んでダウンロードする
    -  zip ファイルを展開し、dll ファイルを C:\Windows\System32 にコピーする

## DB Browser for SQLite のインストール
1. https://sqlitebrowser.org/ から必要なファイルをダウンロードしてインストールする
    - Download ページに行き、"Standard installer for 64-bit Windows" をダウンロードしてインストールする
    - インストーラーを使いたくない場合は .zip をダウンロードして手動で配置してもよい

## UnityPackage のインポート
1. [UsingSqlite.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/UsingSqlite.unitypackage) をダウンロードしてプロジェクトにインポートする
    - プロジェクトは新たに作ってもよいし、前回の続きにインポートしてもよい
    - このパッケージは [SQLiteUnityKit](https://github.com/Busta117/SQLiteUnityKit) を元にしている

# 動作確認
1. /Assets/Scenes/UseSQLite を開く
2. シーンを実行し、[Execute Query] ボタンをクリックする
3. Console（Game ウィンドウの下半分）にデータが表示されることを確認する
4. Execute SQL ボタンをクリックする
5. 「ひのきのぼう」のデータが追加されたことを確認する（これは Console ウインドウのログ出力の方を見ないと見えない）

# 仕組みの説明
1. RDBMS (Relational Database Management System) とは何か
2. [コード](https://github.com/dsuz/2019-1st-term-game-development-3/blob/master/Assets/SQLiteUnityKit/UseSQLite.cs) の説明
2. SQLite とはどのようなものか
3. SQL とは何か、どのようなことができるのか
    - [データの問い合わせ（クエリ、SELECT）](https://www.dbonline.jp/sqlite/select/index1.html)
    - [データの挿入 (INSERT)](https://www.dbonline.jp/sqlite/insert/index1.html)
    - [データの更新 (UPDATE)](https://www.dbonline.jp/sqlite/insert/index5.html)
    - [データの削除 (DELETE)](https://www.dbonline.jp/sqlite/insert/index6.html)
1. 実際にデータを操作する
1. オンラインゲーム等で RDBMS はどのように使われているか

# ツールの説明
1. DB Browser for SQLite の使い方
    - データベースを開く (File > Open Database)
    - データを見る (Database Structure, Browse Data タブのウィンドウ)
    - CSV ファイルをインポートする (File > Import > Table from CSV File...)
    - データベースを閉じる (File > Close Database)

# どのような時に有効なのか（メリット・デメリット）
大量のデータ（マスターデータ）をローカルに置き、かつ検索・フィルタリング・ソートを駆使したい場合に有効に使える。

メリット

- クエリ（SELECT 文）を使うことで、データの抽出やソートが簡単かつ高速にできる
- CSV ファイル等から大量のデータを簡単にインポートできる

デメリット

- 単純かつ少量のデータを読み込む際にはやや遅い
- ライブラリ（アセット）によって挙動が異なる
    - 例えば今回使用した SQLiteUnityKit の場合は、データベースファイルを StreamingAssets に置く仕様になっている。これが問題を引き起こすケースがある。
- データベースファイルに直接アクセスされるとデータが容易に改変されてしまう（暗号化処理を別途施すことは技術的に可能であり、暗号化機能を施すアセットもある）

# 課題
1. [FFBE の防具データ](https://games.gaym.jp/iPhone/FFBE/wiki/?%E9%98%B2%E5%85%B7%E4%B8%80%E8%A6%A7) から防具データの CSV ファイルを作る（データは 10 件程度でよい、自分でデータを作ってもよい）
2. CSV ファイルを SQLite のデータベースにインポートする
3. インポートしたデータベースのデータを Unity 上で SQLite を使って画面に表示する、または Console に出力する