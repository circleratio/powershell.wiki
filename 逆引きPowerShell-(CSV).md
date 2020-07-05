# 目次
* [CSV ファイルを読み込む](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(CSV)#CSV%20%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%82%80)
* [CSVの任意の行へのアクセス](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(CSV)#CSV%E3%81%AE%E4%BB%BB%E6%84%8F%E3%81%AE%E8%A1%8C%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9)
* [CSV ファイルを出力する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(CSV)#CSV%20%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E5%87%BA%E5%8A%9B%E3%81%99%E3%82%8B)
* [CSV ファイルに追記する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(CSV)#CSV%20%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E8%BF%BD%E8%A8%98%E3%81%99%E3%82%8B)

# CSV ファイルを読み込む
Import-Csv で CSV ファイルを読み込むことができる．
デフォルトでは１行目をヘッダー行として処理する．

```
Import-Csv sample.csv
```

デフォルトでは，各要素は文字列として読み込まれている．
数値として処理したい場合は -as を使ってキャストする．
```
Import-Csv sample.csv | ? {$_.AGE -as [int] -gt 18}
```

CSVの文字エンコーディングを指定できる．
```
$products = Import-Csv .\sample.csv -Encoding UTF8
```

# CSVの任意の行へのアクセス
Import-Csv を読み込んだ結果を変数に代入すると，配列のようにインデックス指定で任意の行にアクセスできる．
```
$csv = Import-Csv sample.csv

echo $csv[1]
```

# CSV ファイルを出力する
デフォルトでは，オブジェクトの型情報が１行目に出力される．
出力させたくない場合は -NoTypeInformation オプションを指定する．
```
$objects | Export-Csv -LiteralPath sample.csv -NoTypeInformation -Encoding Default
```
$objectsは任意のオブジェクト配列です．
必要であればSelect-Objectコマンドレットを併用して，プロパティを絞り込む．
文字コードはExcelでそのまま読み込み/書き出しができるDefault（日本語環境ではShift_JIS）が無難．

@{} で生成した連想配列（Hashtable）はうまく出力できないので， PSObject に変換してから出力する．
```
$array = @(
    @{ID=1; NAME="Alice"; AGE=18},
    @{ID=2; NAME="Bob"; AGE=30},
    @{ID=3; NAME="Chris"; AGE=22}
)

$array | % {New-Object PSObject -Property $_} | Export-Csv out.csv
```

# CSV ファイルに追記する
```
$objects | Export-Csv -LiteralPath file.csv -Append -NoTypeInformation -Encoding Default
```
