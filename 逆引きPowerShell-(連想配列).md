# 定義と要素へのアクセス
```
$map = @{tic="TIC"; tac="TAC"; toe="TOE"}

echo $map.GetType().Name
echo ("tic = " + $map["tic"])
echo ("tac = " + $map.Item("tac"))
```
