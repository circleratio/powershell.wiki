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
