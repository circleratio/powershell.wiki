# 配列の定義
```
$array = "tic", "tac", "toe"
$empty_array = @()                   # 空の配列
$array = 1..10                       # 1から10までの整数の並び
```

# 配列でループを回す
```
foreach ($i in @(1, 2, 3, 4)) {
    echo $i
}
```
# 配列を逆順にする
```
$a = "aaa", "bbb", "ccc", "ddd", "eee"
[array]::Reverse($a)
$a
```

