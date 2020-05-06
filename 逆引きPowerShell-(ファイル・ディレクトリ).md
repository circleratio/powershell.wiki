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

# 一定期間更新されなかったファイルを削除する
30日間更新されていないファイルを削除する例．
```
Get-ChildItem C:\tmp\log | Where-Object{($_.Mode -eq "-a----") -and ($_.LastWriteTime -lt (Get-Date).AddDays(-30))} | Remove-Item -Force
```

# 特定の条件を満たすファイルを再帰的に探す
3年間更新されていないファイルを探す例．
```
Get-ChildItem C:\tmp\log -Recurse | Where-Object {$_.LastWriteTime -lt (Get-Date).AddMonths(-36)}
```
