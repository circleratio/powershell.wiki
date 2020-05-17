# 配列の定義
```
$array = "tic", "tac", "toe"
$empty_array = @()                   # 空の配列
$array = 1..10                       # 1から10までの整数の並び
```

# 配列の最後の要素を参照する
```
> $a = 1, 2, 3, 4, 5
> $a[-1]
5
```

# 配列が指定した値の要素を持つかどうかを調べる
```
> $a = 1, 2, 3, 4, 5
> $a.Contains(4)
True
> $a.Contains(6)
False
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

# 配列の末尾の要素に追加する
```
> $a = 'abc', 'bcd', 'cde'
> $a += 'def'
> $a
abc
bcd
cde
```

# 配列を結合する
```
> $a = 1, 2, 3
> $b = 4, 5, 6
> $c = $a + $b
> $c
1
2
3
4
5
6
```

# 配列の和集合を取る
```
> $a = @(1..5)
> $b = @(4..10)
> $a + $b | Sort-Object -Unique
1
2
3
4
5
6
7
8
9
10
```

# 配列の差集合を取る(差分を取る)
```
> $a = @(1..5)
> $b = @(4..10)
> Compare-Object $a $b | ForEach-Object InputObject | sort
1
2
3
6
7
8
9
10
```

# 配列の積集合を取る(共通部分を取る)
```
> Compare-Object $a $b -IncludeEqual -ExcludeDifferent | ForEach-Object inputobject | Sort-Object
4
5
```
