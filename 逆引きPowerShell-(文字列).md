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
