# 目次
* [JSONファイルの書き出し](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(JSON)#json%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E6%9B%B8%E3%81%8D%E5%87%BA%E3%81%97)
* [JSONファイルの読み込み](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(JSON)#json%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)

# JSONファイルの書き出し
```
$objects | ConvertTo-Json | Set-Content -LiteralPath file.json -Encoding UTF8
```
# JSONファイルの読み込み
```
$objects = Get-Content -LiteralPath file.json -Encoding UTF8 -Raw | ConvertFrom-Json
```
