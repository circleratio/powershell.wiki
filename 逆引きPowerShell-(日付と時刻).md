# 目次
* [日付を取得する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%97%A5%E4%BB%98%E3%81%A8%E6%99%82%E5%88%BB)#%E6%97%A5%E4%BB%98%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)
* [指定フォーマットで日付を取得する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%97%A5%E4%BB%98%E3%81%A8%E6%99%82%E5%88%BB)#%E6%8C%87%E5%AE%9A%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%83%E3%83%88%E3%81%A7%E6%97%A5%E4%BB%98%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)
* [n日後の日付を取得する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E6%97%A5%E4%BB%98%E3%81%A8%E6%99%82%E5%88%BB)#n%E6%97%A5%E5%BE%8C%E3%81%AE%E6%97%A5%E4%BB%98%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)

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
