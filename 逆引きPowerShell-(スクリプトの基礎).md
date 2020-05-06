# コメント
単一行なら行頭に # を書く．
複数行にまたがる場合は <#, #> で囲む．

# 型
変数は型を持つ．
多くの場合は暗黙的の処理に任せておいて大丈夫だが，下記のように明示的な指示もできる．
```
[string] $str = "abcde"
[int] $num = 123

Echo $str.GetType()
Echo $num.GetType()
```
#ヒアドキュメント
シングルクォート，ダブルクォートを @ で囲む．
```
$tic= "TIC"

echo @"
tac
  $tic
toe
"@
```
# 引数
$arg変数が暗黙で定義されている．
```
echo ("Type : " + $args.GetType().Name)
echo ("Length : " + $args.Length)
echo ('$args : ' + $args)
```

# 定数
```
set CONSTANT_VALUE "hoge" -option constant
```

# コマンドの終了コード
変数 $lastexitcode により，最後に実行したコマンドの終了コードが取れる．

コマンドレットでエラーが発生しても，処理が止まらないのがデフォルト．
止めたい場合は $ErrorActionPreference = "stop" を定義しておく．

# 利用できるクラス
PowerShell は .NET Framework が提供するクラス群を利用できる．
