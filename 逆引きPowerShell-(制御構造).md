
# forループ
```
for ($i = 0; $i -lt 3; $i++) {
    echo $i
}
```

# whileループ
```
$i = 0
while ($i -lt 3) {
    echo $i
    $i++
}
```
# if～then～else文
```
if ($true) {
    #...
} elseif ($false) {
    #...
} else {
    #...
}
```

# 真偽
その型の変数を宣言したとき、デフォルトで設定される値は False と判断される．
Intなら 0, 文字列なら ""，他のオブジェクト型なら $null など．

# 数値の比較
-eq, -ne, -gt, -ge, -lt, -le を使う．
```
if (10 -gt 10) {
    echo "foo"
}

if (10 -ge 10) {
    echo "bar"
}
```

# 文字列の比較
-eq, -like, -match, -notlike, -notmatch を使う．
-like はワイルドカードを使った比較，-match は正規表現を使った比較．
```
if ("foo" -eq "foo") {
    echo "TIC"
}
if ("tic" -like "f*") {
    echo "TIC"
}
if ("tac" -like "??c") {
    echo "TAC"
}
if ("toe" -match "[a-z]+") {
    echo "TOE"
}
```
文字列比較では大文字・小文字は区別されない．
区別したい場合は -ceq のように 'c' を付けた演算子を用いる．
# 論理式
-and -or, -not, -!

# switch文
break は不要．
条件に一致するブロックが複数あれば，すべて実行される．
'''
switch ($num) {
    1 {
        echo "tic"
    }
    5 {
        echo "tac"
    }
    10 {
        echo "toe"
    }
}

switch ($str) {
    "tic" {
        echo "TIC"
    }
    "tac" {
        echo "TAC"
    }
    "toe" {
        echo "TOE"
    }
}
'''
条件には変数を使える．
```
$value = 1
$c1 = 1
$c2 = 2
$c3 = 3

switch ($value) {
    $c1 {
        echo "one"
    }
    $c2 {
        echo "two"
    }
    $c3 {
        echo "three"
    }
}
```
オプション指定によりワイルドカードや正規表現を使える(-wildcard, -regex)．
```
switch -wildcard ("foo") {
    "f*" {
        echo "Foo"
    }
    "b*" {
        echo "Bar"
    }
}
```

# 例外のハンドリング(try-catch)
エラーオブジェクトは $error で参照する．
$errorは今まで発生した例外の情報が格納される配列で，最新のエラー情報が $error[0]に格納される．
```
$ErrorActionPreference = "stop"

try {
    Get-Content "not exists"
} catch {
    echo '$error[0] = ' + $error[0]
}
echo "foo"
```
# 例外のハンドリング(trap)
trap によるハンドリング．
trapはブロック単位で定義できるので，関数ごとにエラー処理を定義できる．
```
$ErrorActionPreference = "stop"

Get-Content "not exists"
echo "foo"

trap {
    echo "trapped!"
}
```

# 例外のthrow
スローできるのは，「文字列」「.NET Framework の例外クラス」「ErrorRecord クラス（コマンドレットが投げた例外とか）」の３種類
```
try {
    throw "foo"
} catch {
    echo $error[0]
}
```

# 指定した秒数だけ処理を待機する
```
Start-Sleep -Seconds 5
```
