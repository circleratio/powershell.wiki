# JSONファイルの書き出し
```
$objects | ConvertTo-Json | Set-Content -LiteralPath file.json -Encoding UTF8
```
# JSONファイルの読み込み
```
$objects = Get-Content -LiteralPath file.json -Encoding UTF8 -Raw | ConvertFrom-Json
```
