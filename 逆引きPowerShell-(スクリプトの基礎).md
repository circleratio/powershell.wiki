# 目次
* [コメント](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E3%82%B3%E3%83%A1%E3%83%B3%E3%83%88)
* [型](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E5%9E%8B)
* [ヒアドキュメント](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E3%83%92%E3%82%A2%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88)
* [引数](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E5%BC%95%E6%95%B0)
* [定数](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E5%AE%9A%E6%95%B0)
* [コマンドの終了コード](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E7%B5%82%E4%BA%86%E3%82%B3%E3%83%BC%E3%83%89)
* [利用できるクラス](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%AF%E3%83%A9%E3%82%B9)
* [別のスクリプトファイルを実行する](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E5%88%A5%E3%81%AE%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B)
* [外部スクリプトのインポート](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(スクリプトの基礎)#%E5%A4%96%E9%83%A8%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88)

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

# 別のスクリプトファイルを実行する
パス指定することにより，別のスクリプトファイルを実行できる．
別ファイルで定義された変数や関数は，デフォルトではスコープ外なので参照できない．
参照できるようにするには，global: を変数や関数の名前の前に追加して、グローバルスコープで定義する．

# 外部スクリプトのインポート
同じ処理や定数定義などを別ファイルにして，インポートのように扱える．
```
. （参照するps1のパス）
```

呼び出されるファイル(lib.ps1とする)
```
function Hoge($a, $b) {
    echo ('$a = ' + $a + ", $b = " + $b)
}
```

呼び出すファイル
```
. .\lib.ps1

Hoge 'aaa' 'bbb'
```