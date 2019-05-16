# 今回のテーマ
非同期処理

- コルーチン
- Invoke
- async/await

# コルーチン
1. [Coroutine.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/Coroutine.unitypackage) をダウンロードしてインポートする
2. シーン /Assets/Coroutine/Coroutine を開いて実行し、カウントダウンすることを確認する
3. CountdownManager にアタッチされている [CountdownController.cs](https://github.com/dsuz/2019-1st-term-game-development-3/blob/master/Assets/Coroutine/CountdownController.cs) を理解する
4. CountdownManager にアタッチされている CountdownController を無効にして、CountdownControllerC を有効にする
5. シーンを実行して、カウントダウンすることを確認する
6. コルーチンを使ってカウントダウンを行っている [CountdownControllerC.cs](https://github.com/dsuz/2019-1st-term-game-development-3/blob/master/Assets/Coroutine/CountdownControllerC.cs) を理解し、コルーチンを使わない時との違いを理解する

## 課題
1. シーン /Assets/Coroutine/Coroutine を開いて実行する
    - これはコルーチンを使わずに「キャラクターが一定間隔で方向を切り替えながら移動する」という処理をしている
2. このシーンの「キャラクターが一定間隔で方向を切り替えながら移動する」という処理を、コルーチンを使って機能を変えずに書き換える

## 補足
コルーチンでの待ち方には以下がある

1. WaitForEndOfFrame
1. WaitForFixedUpdate
1. WaitForSeconds
1. WaitForSecondsRealtime
1. WaitWhile
1. WaitUntil

コルーチンは停止・一時停止などもできる。

- [UnityのCoroutine（コルーチン）でできる事のメモ](http://tsubakit1.hateblo.jp/entry/2015/04/06/060608)

# Invoke
1. [Invoke.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/Invoke.unitypackage) をダウンロードしてインポートする
2. シーン /Assets/Invoke/Invoke を開いて実行し、ボタンをクリックするとオブジェクトが生成されて音が再生され、再生が終わるとオブジェクトが破棄されることを確認する
3. PlaySfxPrefab にアタッチされている [PlaySfx.cs](https://github.com/dsuz/2019-1st-term-game-development-3/blob/master/Assets/Invoke/PlaySfx.cs) を理解する
4. PlaySfxPrefab にアタッチされている PlaySfx を無効にして、PlaySfxInvoke を有効にする
5. シーンを実行し、ボタンをクリックするとオブジェクトが生成されて音が再生され、再生が終わるとオブジェクトが破棄されることを確認する
6. Invoke を使っている [PlaySfxInvoke.cs](https://github.com/dsuz/2019-1st-term-game-development-3/blob/master/Assets/Invoke/PlaySfxInvoke.cs) を理解し、Invoke の意味を理解する

## 備考
Invoke は使い所が少ないかもしれない。簡単に思いつく使い途は「オブジェクトを破棄する時」だが、Destroy に対する Invoke は Destoy 関数に最初から備わっている。[リファレンス](https://docs.unity3d.com/jp/current/ScriptReference/Object.Destroy.html) で説明されている第２引数の t を指定すると、t 秒後に Destroy される。

なぜ Destroy を遅延させたいかというと、SFX・演出（敵の破壊など）のためにオブジェクトを生成したいことがよくある。その場合、SFX や演出が終わったらそのオブジェクトは破棄したいからである。そして演出が終わる前にオブジェクトを破棄してしまうと、その演出も途中で消えてしまうためである。

なお、パーティクルについては「再生が終わったらオブジェクトを削除する」という機能 [(Stop Action)](https://docs.unity3d.com/ja/current/Manual/PartSysMainModule.html) がパーティクルそのものに備わっているため、コードを書く必要すらない。

# async/await
1. Build Settings > Player Settings ... から Configration の Scripting Runtime Version を .NET 4.x に設定する
    - ![image](https://user-images.githubusercontent.com/4126881/57869774-b3b90d00-7840-11e9-93cf-2b140a2664ac.png)
2. [AsyncAwait.unitypackage](https://github.com/dsuz/2019-1st-term-game-development-3/raw/master/UnityPackages/AsyncAwait.unitypackage) をダウンロードしてインポートする
2. シーン /Assets/AsyncAwait/AsyncAwait を開いて実行し、カウントダウンすることを確認する
3. CountdownManager にアタッチされている [CountdownControllerA.cs](https://github.com/dsuz/2019-1st-term-game-development-3/blob/master/Assets/AsyncAwait/CountdownControllerA.cs) を理解する

## 備考
async/await は C# の機能である。コルーチンは Unity の機能である。

- コルーチンの問題点
    1. 値を返せない
    1. 例外処理ができない（try ブロックに yield を入れることができない）
    1. エラー時のトラブルシュートがしづらい（エラー時のスタックトレースが読めない）
- async/await の注意点
    1. オブジェクトを無効にしたり破棄しても止まらない（コルーチンは止まる）

## 参考

- [C# でのタスク非同期プログラミング モデル](https://docs.microsoft.com/ja-jp/dotnet/csharp/programming-guide/concepts/async/)
- 本で調べる場合は C# 5.0（以降）について書かれたものを見ること