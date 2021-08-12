# 目次
* [四則演算](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%95%B0%E5%80%A4%E8%A8%88%E7%AE%97)#%E5%9B%9B%E5%89%87%E6%BC%94%E7%AE%97)
* [数学関数](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%95%B0%E5%80%A4%E8%A8%88%E7%AE%97)#%E6%95%B0%E5%AD%A6%E9%96%A2%E6%95%B0)
* [乱数](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%95%B0%E5%80%A4%E8%A8%88%E7%AE%97)#%E4%B9%B1%E6%95%B0)

# 四則演算
四則演算子 (+, -, *, /, %) を使った式はそのまま評価される．
```
> (1 + 2) * 3 + 4 % 2
9
```

# 数学関数
[Math]::メソッドにより，.NET Framework の数学関数を呼び出せる．

```
> [Math]::Sqrt(2)
1.4142135623731

> [Math]::Cos([Math]::PI)
-1

> [Math]::Pow(2,5)
32
```

# 乱数
Get-Random を使う．
オプション指定がない場合，0から2,147,483,647までの整数を返す．
```
> Get-Random
1504952546
```

範囲を指定する場合．
```
> Get-Random -Minimum 0 -Maximum 100
37
```
配列を与えると，要素をひとつランダムに選んでくれる．
```
> Get-Random -InputObject "tic", "tac", "toe"
tic
```

# シフト演算子
左シフト:
```
> 100 -shl 2
400
```
右シフト:
```
> 100 -shr 2
25
```

# 2進数を10進数に変換する
```
> [Convert]::ToInt32("111", 2)
7
> [Convert]::ToInt32("1000", 2)
8
```