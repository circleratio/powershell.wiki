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
