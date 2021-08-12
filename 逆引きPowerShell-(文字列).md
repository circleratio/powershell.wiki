# 目次
* [文字列を大文字に変換](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%96%87%E5%AD%97%E5%88%97%E3%82%92%E5%A4%A7%E6%96%87%E5%AD%97%E3%81%AB%E5%A4%89%E6%8F%9B)
* [文字列リテラル](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%96%87%E5%AD%97%E5%88%97%E3%83%AA%E3%83%86%E3%83%A9%E3%83%AB)
* [文字列連結](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%96%87%E5%AD%97%E5%88%97%E9%80%A3%E7%B5%90)
* [文字列の差し込みフォーマット](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%96%87%E5%AD%97%E5%88%97%E3%81%AE%E5%B7%AE%E3%81%97%E8%BE%BC%E3%81%BF%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88)
* [文字列置換](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%96%87%E5%AD%97%E5%88%97%E7%BD%AE%E6%8F%9B)
* [正規表現で置換](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%A7%E7%BD%AE%E6%8F%9B)
* [正規表現にマッチした部分の置き換え](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E9%83%A8%E5%88%86%E3%81%AE%E7%BD%AE%E3%81%8D%E6%8F%9B%E3%81%88)
* [置き換え処理をスクリプトブロックで与える](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E7%BD%AE%E3%81%8D%E6%8F%9B%E3%81%88%E5%87%A6%E7%90%86%E3%82%92%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%81%A7%E4%B8%8E%E3%81%88%E3%82%8B)
* [特定位置の文字を削除する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E7%89%B9%E5%AE%9A%E4%BD%8D%E7%BD%AE%E3%81%AE%E6%96%87%E5%AD%97%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B)
* [両端の空白を削除する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E4%B8%A1%E7%AB%AF%E3%81%AE%E7%A9%BA%E7%99%BD%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B)
* [両端の文字を削除する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E4%B8%A1%E7%AB%AF%E3%81%AE%E6%96%87%E5%AD%97%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B)
* [マッチした部分を大文字に置換する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E9%83%A8%E5%88%86%E3%82%92%E5%A4%A7%E6%96%87%E5%AD%97%E3%81%AB%E7%BD%AE%E6%8F%9B%E3%81%99%E3%82%8B)
* [桁が少ない部分のゼロ埋め](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%A1%81%E3%81%8C%E5%B0%91%E3%81%AA%E3%81%84%E9%83%A8%E5%88%86%E3%81%AE%E3%82%BC%E3%83%AD%E5%9F%8B%E3%82%81)
* [数字部分を計算して置き換える](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%95%B0%E5%AD%97%E9%83%A8%E5%88%86%E3%82%92%E8%A8%88%E7%AE%97%E3%81%97%E3%81%A6%E7%BD%AE%E3%81%8D%E6%8F%9B%E3%81%88%E3%82%8B)
* [全角数字を半角に置換する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E5%85%A8%E8%A7%92%E6%95%B0%E5%AD%97%E3%82%92%E5%8D%8A%E8%A7%92%E3%81%AB%E7%BD%AE%E6%8F%9B%E3%81%99%E3%82%8B)
* [マッチした数字の範囲による場合分け](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E3%83%9E%E3%83%83%E3%83%81%E3%81%97%E3%81%9F%E6%95%B0%E5%AD%97%E3%81%AE%E7%AF%84%E5%9B%B2%E3%81%AB%E3%82%88%E3%82%8B%E5%A0%B4%E5%90%88%E5%88%86%E3%81%91)
* [正規表現にマッチする部分の抽出](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E6%AD%A3%E8%A6%8F%E8%A1%A8%E7%8F%BE%E3%81%AB%E3%83%9E%E3%83%83%E3%83%81%E3%81%99%E3%82%8B%E9%83%A8%E5%88%86%E3%81%AE%E6%8A%BD%E5%87%BA)
* [区切り文字での文字列分割](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%96%87%E5%AD%97%E5%88%97)#%E5%8C%BA%E5%88%87%E3%82%8A%E6%96%87%E5%AD%97%E3%81%A7%E3%81%AE%E6%96%87%E5%AD%97%E5%88%97%E5%88%86%E5%89%B2)

# 文字列を大文字に変換
```
> [string] $str = "string"
> $str.ToUpper() 
STRING
```
# 文字列リテラル
シングルクォートでは変数は展開しない．
ダブルクォートでは展開される．
変数名と文字列を区切る必要がある場合は ${} 表記を使う．
```
> $a = "aaa"
> 'tic $a'
tic $a
> "tac $a"
tac aaa
> "toe ${a}def"
toe aaadef
```
エスケープシーケンスはバッククォートで表記する．
```
> echo "tic`ttac`r`n`"toe`""
tic     tac
"toe"
```
# 文字列連結
```
> "abc" + "def"
abcdef
```
join を使って，区切り文字を挟んで連結することもできる．
```
> ("a", "b", "c", "d") -join ":"
a:b:c:d
```

# 文字列の差し込みフォーマット
```
> "今日は{0}月{1}日です" -f 10, 27
今日は10月27日です
```

様々な書式指定ができる．
```
> "売り上げ {0:#,#}円" -f 1000000
売り上げ 1,000,000円

> "気温 {0:0.000}℃" -f  25.6789
気温 25.679℃

> "ID {0:00000}" -f 123
ID 00123

> "16進 {0:x4}, {1:X2}" -f 1000, 255
16進 03e8, FF
```

# 文字列置換
```
$s = "Hello, World!"
$s.Replace("World", "Japan")

"Hello, World!" -replace "World", "Japan"
```

# 正規表現で置換
```
"Hello World!" -replace "\s","-"
```

# 正規表現にマッチした部分の置き換え
```
> "I am a programmer." -replace "\ba (\w+)", "not a good `$1"
I am not a good programmer.
```

# 置き換え処理をスクリプトブロックで与える
```
$s = "this_is_camelcase"
[regex]::Replace($s, "_(\w)", { $args.groups[1].value.toupper() }) #
```

# 特定位置の文字を削除する
```
$s = "Hello, World!"
$s = $s.Remove($s.IndexOf(","), 1)
$s = $s.Remove($s.IndexOf("!"), 1)
$s
```

# 両端の空白を削除する
```
$s = "   Hello,W orld!  "
$s
$s.Trim()
```

# 両端の文字を削除する
```
$s = "***Hello, World!***"
$s
$s.Trim("*")
```

# マッチした部分を大文字に置換する
```
> [regex]::replace("abcd3e-34a", "\w+(?=-\w+)", { $args.value.toUpper() })
abcd3e-34a → ABCD3E-34a
```

# 桁が少ない部分のゼロ埋め
```
> [regex]::replace("abcd3e-34a", "(?<=\w+-)\d+(?=\w+)", { $args.value.padleft(5,'0') }) #
abcd3e-34a → abcd3e-00034a
```

# 数字部分を計算して置き換える
```
> [regex]::replace("abcd3e-34a", "(?<=\w+-)\d+(?=\w+)", { 10 + $args.value }) #
abcd3e-34a → abcd3e-44a
```

# 全角数字を半角に置換する
```
> $s = "２０１８年１０月８日の降水確率は２０％です。"
> [regex]::replace($s,"[０-９]", { $args.value[0] - 65248 -as "char" })
2018年10月8日の降水確率は20％です。
```

# マッチした数字の範囲による場合分け
```
$s = "アリスの体重は39kgです。ボブの体重は62kgです。クリスの体重は87kgです。"
[regex]::replace($s, "(\d+)kg", {
    switch($args.groups[1].value) {
        {$_ -lt 45} { "とても軽い" }
        {$_ -gt 70} { "かなりのもの" }
        default { $args.value } }
    })
```
実行結果:
```
アリスの体重はとても軽いです。ボブの体重は52kgです。クリスの体重はかなりのものです。
```

# 正規表現にマッチする部分の抽出
メールアドレスの@マークの前を抽出する例．
```
$mail = 'hogehoge.hoge@gmail.com'
if($mail -match "(.*)`@(.*)"){
    $matches[1] # hogehoge.hoge 

    $matches[0] # hogehoge.hoge@gmail.com
    $matches[2] # gmail.com
}
```

# 区切り文字での文字列分割
```
> "hoge1:hoge2:hoge3" -split ":"
hoge1
hoge2
hoge3

> $("hoge1:hoge2:hoge3" -split ":")[1]
```
二つ目の引数では最大分割数を指定する．
この場合，指定した数以降のものは，ひとつにまとめられる．
```
> "hoge1:hoge2:hoge3:hoge4:hoge5" -split ":", 3
hoge1
hoge2
hoge3:hoge4:hoge5
```

# 文字列を逆順に並べ替える
```
> $str = "12345"
> $array = $str.ToCharArray()
> [array]::Reverse($array)
> $str_reversed = $array -join ""
> $str_reversed
54321
```