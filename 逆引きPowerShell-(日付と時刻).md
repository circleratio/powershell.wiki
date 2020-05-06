# 日付を取得する
```
$date = Get-Date
echo $date.ToString("yyyy/MM/dd")
```

# 指定フォーマットで日付を取得する
```
Get-Date -UFormat "%Y/%m/%d %H:%M:%S"
```

# n日後の日付を取得する
```
$date = Get-Date
echo $date.AddDays(30).ToString("yyyy/MM/dd")
```
