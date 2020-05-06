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