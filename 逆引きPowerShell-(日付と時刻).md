# 日付を取得する
```
$date = Get-Date
echo $date.ToString("yyyy/MM/dd")
```

# n日後の日付を取得する
```
$date = Get-Date
echo $date.AddDays(30).ToString("yyyy/MM/dd")
```
