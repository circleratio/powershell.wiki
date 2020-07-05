# 目次
* [ディレクトリを作成する](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(ファイル・ディレクトリ)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
* [特定の条件を満たすファイルに対する処理](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(ファイル・ディレクトリ)#%E7%89%B9%E5%AE%9A%E3%81%AE%E6%9D%A1%E4%BB%B6%E3%82%92%E6%BA%80%E3%81%9F%E3%81%99%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E5%AF%BE%E3%81%99%E3%82%8B%E5%87%A6%E7%90%86)
* [フォルダ内のファイル名の一括置換](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(ファイル・ディレクトリ)#%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E5%86%85%E3%81%AE%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%90%8D%E3%81%AE%E4%B8%80%E6%8B%AC%E7%BD%AE%E6%8F%9B)
* [ディレクトリの内容を整形して表示](https://github.com/circleratio/powershell/wiki/逆引きPowerShell-(ファイル・ディレクトリ)#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E3%81%AE%E5%86%85%E5%AE%B9%E3%82%92%E6%95%B4%E5%BD%A2%E3%81%97%E3%81%A6%E8%A1%A8%E7%A4%BA)

# ディレクトリを作成する
```
function MakeDir($path, $name)
{
    $newDirPath = Join-Path $path $name
    if((Test-Path $newDirPath))
    {
        return $false
    }
    else
    {
        New-Item -ItemType Directory -Path $newDirPath
        return $true
    }
}
```
# 特定の条件を満たすファイルに対する処理

1MB 以上のファイルを抽出する例．
```
Get-ChildItem C:\Windows\ | ?{ $_.Length -ge 1MB }
```

30日間更新されていないファイルを削除する例．
```
Get-ChildItem C:\tmp\log | Where-Object{($_.Mode -eq "-a----") -and ($_.LastWriteTime -lt (Get-Date).AddDays(-30))} | Remove-Item -Force
```

3年間更新されていないファイルを探す例．
```
Get-ChildItem C:\tmp\log -Recurse | Where-Object {$_.LastWriteTime -lt (Get-Date).AddMonths(-36)}
```

# フォルダ内のファイル名の一括置換
この処理はパイプがテキスト渡しでなく，オブジェクトストリーム渡しであることの面目躍如．
```
Get-ChildItem C:\work\test | Rename-Item -NewName { $_.Name -replace 'test','AAAA' }
```

# ディレクトリの内容を整形して表示
表形式の場合．
```
Get-ChildItem c:\windows | Format-Table FullName, LastWriteTime, Length -AutoSize
```
リスト形式の場合．
一覧性には劣るが，長いプロパティはこちらのほうが見やすい．
```
Get-ChildItem c:\windows | Format-List FullName, LastWriteTime, Length
```
GUIで表示する場合．
フィルタリング等の簡単な操作ができる．
```
Get-ChildItem c:\windows | Select-Object FullName, LastWriteTime, Length | Out-GridView
```
