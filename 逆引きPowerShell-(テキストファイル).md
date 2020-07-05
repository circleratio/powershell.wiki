# 目次
* [テキストファイルを読み込む](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(テキストファイル)#%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%82%80)
* [書き出し](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(テキストファイル)#%E6%9B%B8%E3%81%8D%E5%87%BA%E3%81%97)
* [追記](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(テキストファイル)#%E8%BF%BD%E8%A8%98)

# テキストファイルを読み込む
```
$content = (cat sample.txt)

echo $content
```
cat は Get-Content のエイリアス．
文字エンコーディングを指定する場合は下記．
```
$lines = @(Get-Content -LiteralPath sample.txt -Encoding UTF8)
```

# 書き出し
```
$lines | Set-Content -LiteralPath sample.txt -Encoding UTF8
```

# 追記
```
$lines | Add-Content -LiteralPath sample.txt -Encoding UTF8
```
Add-Contentは実行のたびにファイルを開き，書き込んでから閉じるという動作をするので、foreach で1行ずつ追記してはいけない．
