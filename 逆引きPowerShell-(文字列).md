# 文字列を大文字に変換
```
> [string] $str = "string"
> $str.ToUpper() 
STRING
```
# 文字列リテラル
シングルクォートでは変数は展開しない．
ダブルクォートでは展開される．
変数名と文字列を区切る必要がある場合は ${} 表記を使う．
```
> $a = "aaa"
> 'tic $a'
tic $a
> "tac $a"
tac aaa
> "toe ${a}def"
toe aaadef
```
エスケープシーケンスはバッククォートで表記する．
```
> echo "tic`ttac`r`n`"toe`""
tic     tac
"toe"
```
# 文字列連結
```
> "abc" + "def"
abcdef
```