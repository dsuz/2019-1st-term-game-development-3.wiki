# 今日のテーマ

イベント

- UnityEvent

# UnityEvent（基本）

1. [UnityEvent.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/UnityEvent.unitypackage) をダウンロードしてプロジェクトにインポートする
2. /Assets/UnityEvent/UnityEvent シーンを実行し、「ボールが板に当たるとカプセルが跳ねる」ことを確認する

## 説明

UnityEvent にインスペクターから関数を設定する手法について説明する。

1. Wall オブジェクトの WallController に On Crash イベントがある
   - ここにイベント（UnityAction - つまり関数）を設定できる
2. On Crash イベントには Bullet オブジェクトの BulletController.Fire() がアサインされている
   - つまり、On Crash でその関数が呼ばれる
3. On Crash イベントとは、WallContoller に定義された UnityEvent である
4. UnityEvent に登録した関数は Invoke 関数で呼べる
   1. どこで Invoke しているかを確認する
5. Bullet プレハブをシーンに配置し、この WallController の On Crash イベントに、新たに追加した Bullet オブジェクトのイベントを追加して新たに追加した Bullet も跳ねるように設定せよ

### 補足

1. イベントに追加できる UnityAction は public 関数のみである
2. BulletController には Fire() のオーバーロードがある。これらの内、イベントに追加できるものとできないものがあることを確認する
   - 追加できるのは「引数がない、または引数が 1 つの関数のみ」である
   - 引数の型は組み込みの型またはクラスである必要がある。Vector3 など構造体を引数に持つものは指定できない
   - 引数を２つ以上とる関数やカスタムクラスを引数に取る関数をイベントに追加したい場合は、次で説明する「スクリプトからのイベントの追加）をする

## UnityEvent のメリット

1. コードの再利用性が高まる
   - 上手に設計すれば、何かを起こしたい所でイベントを Invoke し、そのイベントにインスペクターから関数（複数登録可）を登録すればよいため
2. オブジェクト同士の依存度が下がる

# UnityEvent（応用）

1. /Assets/UnityEvent/UnityEvent シーンを実行し、ボタンをクリックするとカプセルが登場することを確認する
   - 新しく登場したカプセルは「右上」に発射されることを確認する

## 説明

UnityEvent にスクリプトからの操作で登録する手法について説明する。

1. WallController に UnityEvent が定義してある
2. ボタンをクリックすると BulletGenerator.GenerateBullet() が呼ばれるが、ここではプレハブを生成すると共に Fire() 関数を Event に登録している

### 補足

1. イベントにパラメータなしの関数を登録する場合は UnityEvent クラスをそのまま使うだけなのでシンプルだが、パラメータありの関数を登録したい場合は抽象クラスを継承したクラスを定義し、そのクラス (Event) に関数を登録する必要がある
   - 引数を持つ関数をイベントに登録するためのクラスは以下のものが用意されている
     - UnityAction\<T0>
     - UnityAction<T0,T1>
     - UnityAction<T0,T1,T2>
     - UnityAction<T0,T1,T2,T3>
   - つまり引数 4 つまでの関数をイベントに登録できる（５つ以上はできない）
   - UnityAction<T0, ...> は抽象クラスなので直接使うことはできない。これらを使うためにはこれらを継承したクラスを定義する必要がある



## 課題

1. [UnityEvent_Exercise.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/UnityEvent_Exercise.unitypackage) をダウンロードしてプロジェクトにインポートする
2. /Assets/UnityEvent/Exercise/GameScene シーンを実行して内容を確認する
   - カーソルキー左右または AD で砲台を左右に動かし、左クリックまたは左 Ctrl で弾を発射して丸いオブジェクト (Star) を破壊することができる

### 課題 1

Star が破壊されるたびに、あといくつ Star がシーン内にあるのかを Console に出力したい。Console への出力処理は Manager.OnStarKilled に実装されているが、これを Star が破壊された時に呼び出したい。イベントに関数を<u>インスペクターから</u>登録することでそれを実現せよ。

なお、Star が全て破壊された時には Console に "Clear!" と出力される。

### 課題 2

課題 1 のためにインスペクターから登録したイベントを全て削除し、代わりにスクリプトから同じ操作を行うようにコードを追加せよ。

結果として、課題 1 と同様に Star が破壊されるたびに残りの個数が Console に出力され、Star が全て破壊された時には Console に "Clear!" と出力されるようにコードを追加すること。

# 確認事項

1. 持っているスマホの OS を確認する
2. 授業の内容でスマホへのビルドを行うため、Android を持っている場合は特に問題ない
3. iPhone しかない、などで Android 端末がない場合はアカデミー側に端末を借りる準備をする