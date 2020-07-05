# 目次
* [XMLの読み込み](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(XML)#xml%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)
* [XML属性の参照](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(XML)#xml%E5%B1%9E%E6%80%A7%E3%81%AE%E5%8F%82%E7%85%A7)
* [XMLの出力](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(XML)#xml%E3%81%AE%E5%87%BA%E5%8A%9B)
* [CLIXMLファイルの書き出し](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(XML)#clixml%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E6%9B%B8%E3%81%8D%E5%87%BA%E3%81%97)
* [CLIXMLファイルの読み込み](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(XML)#clixml%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)

# XMLの読み込み
XML 形式の文字列を [xml] でキャストすると，オブジェクトとして扱えるようになる．
各要素はドット (.) 区切りで参照できる．
ファイルから取り込むときは，Get-Content （cat）を使って読み込み，それを [xml] でキャストする．
```
$xmlString = @'
<foo>
  <bar>Hello XML!!</bar>
</foo>
'@

$xml = [xml]$xmlString

echo $xml.foo.bar
```

# XML属性の参照
属性はドット (.) で参照できる．
ただし，子要素と属性が同じ名前を持っていると，両方が参照されてしまう．
```
$xmlString = @'
<foo>
  <bar message="Hello XML Attribute!!">
    <message>Hello XML!!</message>
  </bar>
</hoo>
'@

[xml] $xml = [xml]$xmlString

echo $xml.foo.bar.message
```

# XMLの出力
```
$xml = New-Object System.Xml.XmlDocument

$hoge = $xml.CreateElement('foo')
$fuga = $xml.CreateElement('bar')
$fuga.SetAttribute('message', 'Hello XML!!')

$hoge.AppendChild($bar)
$xml.AppendChild($bar)

$xml.Save('.\output.xml')
```

# CLIXMLファイルの書き出し
```
$objects | Export-Clixml -LiteralPath file.xml
```
# CLIXMLファイルの読み込み
$objects = Import-Clixml -LiteralPath file.xml
```