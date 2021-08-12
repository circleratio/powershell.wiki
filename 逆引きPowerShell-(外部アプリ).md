# Edge を起動
    start microsoft-edge:https://www.microsoft.com/

# Excel を起動してセルに書込み
    echo "Launch Excel..."
    
    $excel = New-Object -ComObject Excel.Application
    $excel.Visible = $true
    
    $wb = $excel.Workbooks.Add()
    $sheet = $wb.Sheets("Sheet1")
    $sheet.Range("A1") = "PowerShellから書き込み"
