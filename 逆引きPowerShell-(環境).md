# 目次
* [エイリアスの確認](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E7%92%B0%E5%A2%83)#%E3%82%A8%E3%82%A4%E3%83%AA%E3%82%A2%E3%82%B9%E3%81%AE%E7%A2%BA%E8%AA%8D)
* [ヘルプ](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E7%92%B0%E5%A2%83)#%E3%83%98%E3%83%AB%E3%83%97)
* [スクリプトを実行できるようにポリシーを変更する](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E7%92%B0%E5%A2%83)#%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E5%AE%9F%E8%A1%8C%E3%81%A7%E3%81%8D%E3%82%8B%E3%82%88%E3%81%86%E3%81%AB%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
* [開発環境の起動](https://github.com/circleratio/powershell/wiki/%E9%80%86%E5%BC%95%E3%81%8DPowerShell-(%E7%92%B0%E5%A2%83)#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AE%E8%B5%B7%E5%8B%95)

# エイリアスの確認
```
> alias
```

# ヘルプ
```
> Get-Help <コマンド>
```
help が Get-Help のエイリアスとして設定されている．

# スクリプトを実行できるようにポリシーを変更する
管理者権限で実行する必要がある．
この設定は，ローカルで作成したスクリプトは確認なしで実行できるようになる．
ネットで入手したものについては署名付きのものに限り実行できる．
```
> Set-ExecutionPolicy RemoteSigned
```

# 開発環境の起動
```
> PowerShell_ISE
```
F9でブレークポイントが設定でき，F5で実行するとブレークポイントで処理が停止する．