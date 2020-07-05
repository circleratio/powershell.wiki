# 目次
* [フォルダ移動](https://github.com/circleratio/powershell/wiki/逆引きPowershell-(シェルとしての使い方)#%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E7%A7%BB%E5%8B%95)
* [リダイレクト](https://github.com/circleratio/powershell/wiki/逆引きPowershell-(シェルとしての使い方)#%E3%83%AA%E3%83%80%E3%82%A4%E3%83%AC%E3%82%AF%E3%83%88)
* [四則演算](https://github.com/circleratio/powershell/wiki/逆引きPowershell-(シェルとしての使い方)#%E5%9B%9B%E5%89%87%E6%BC%94%E7%AE%97)
* [テキストファイルの内容を見る](https://github.com/circleratio/powershell/wiki/逆引きPowershell-(シェルとしての使い方)#%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E5%86%85%E5%AE%B9%E3%82%92%E8%A6%8B%E3%82%8B)
* [オブジェクトのパイプ](https://github.com/circleratio/powershell/wiki/逆引きPowershell-(シェルとしての使い方)#%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%83%91%E3%82%A4%E3%83%97)

# フォルダ移動
```
> Set-Location <location>
```
エイリアスとして cd, chdir, sl が用意されている．

# リダイレクト
UNIX系シェルと同様に >, >> が使える．エラー出力には 2>&1 も使える．

# 四則演算
コマンド行に式をそのまま入力すれば評価される．
```
> 1 + 3
4
```
# テキストファイルの内容を見る
Get-Content を使う．
cat が Get-Content のエイリアスとして定義されている．

# オブジェクトのパイプ
UNIXシェルのパイプは文字列が基本だが，Powershellではオブジェクト列が送られる．
配列を順次処理したり，オブジェクトのプロパティでフィルタをかけたりできる．
```
> @(1..5) | %{echo $_}
```
ここで % は ForEach-Object のエイリアス，$_ はパイプで受け取ったオブジェクトを参照するための暗黙の変数．
