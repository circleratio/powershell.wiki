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
'''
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
