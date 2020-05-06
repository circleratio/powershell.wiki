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
