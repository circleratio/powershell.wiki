# 目次
* [ファイルを一行ずつ処理する](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%B8%80%E8%A1%8C%E3%81%9A%E3%81%A4%E5%87%A6%E7%90%86%E3%81%99%E3%82%8B)
* [パイプからの入力を加工する](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E3%83%91%E3%82%A4%E3%83%97%E3%81%8B%E3%82%89%E3%81%AE%E5%85%A5%E5%8A%9B%E3%82%92%E5%8A%A0%E5%B7%A5%E3%81%99%E3%82%8B)
* [条件に一致する要素だけを抽出](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E6%9D%A1%E4%BB%B6%E3%81%AB%E4%B8%80%E8%87%B4%E3%81%99%E3%82%8B%E8%A6%81%E7%B4%A0%E3%81%A0%E3%81%91%E3%82%92%E6%8A%BD%E5%87%BA)
* [降順にソートする](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E9%99%8D%E9%A0%86%E3%81%AB%E3%82%BD%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B)
* [プロパティを指定してソート](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%82%92%E6%8C%87%E5%AE%9A%E3%81%97%E3%81%A6%E3%82%BD%E3%83%BC%E3%83%88)
* [重複を取り除く](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E9%87%8D%E8%A4%87%E3%82%92%E5%8F%96%E3%82%8A%E9%99%A4%E3%81%8F)
* [自作関数をパイプ処理に対応させる](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(フィルタ)#%E8%87%AA%E4%BD%9C%E9%96%A2%E6%95%B0%E3%82%92%E3%83%91%E3%82%A4%E3%83%97%E5%87%A6%E7%90%86%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%95%E3%81%9B%E3%82%8B)

# ファイルを一行ずつ処理する
cat した結果を ForEach-Object にパイプすることで，１行ずつ処理できる．
```
cat sample.txt | % {echo "<li>$_</li>"}
```
先頭に '#' がある行をスキップする場合は次のようにする．
```
 Get-Content .\patch_list.txt | Select-String "^#" -NotMatch
```

# パイプからの入力を加工する
```
> @(1..3) | % {"<<$_>>"} | % {echo $_}
<<1>>
<<2>>
<<3>>
```
% は ForEach-Object のエイリアス．

# 条件に一致する要素だけを抽出
```
> @(1..5) | ?{$_ % 2 -eq 0} | %{echo $_}
2
4
```
? は Where-Object のエイリアス．

# 降順にソートする
```
@(1..5) | sort -Descending
```
sort は Sort-Object のエイリアス．

# プロパティを指定してソート
```
> @("one", "two", "three", "four", "five") | sort -Property {$_.Length, $_}
```
 -Property で、ソートに使用するプロパティを指定できる．
上記の場合「文字列の長さ」「文字列そのもの」の順でソートする．

# 重複を取り除く
```
> @(4, 2, 1, 2, 4, 5, 3) | sort -Unique
```

# 自作関数をパイプ処理に対応させる
関数内に process というブロックを作ると，パイプラインで呼び出されたときに入力ごとに実行される．
パイプラインに渡されるパラメータは，宣言のところで [Parameter(ValueFromPipeline=$true)] で指定する．
関数が返した値が次のパイプに渡される．
```
function Foo([Parameter(ValueFromPipeline=$true)] $param) {
    process {
        return $param + 1;
    }
}

1..3 | Foo | % {echo "[$_]"}
```