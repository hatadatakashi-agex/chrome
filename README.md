# Chromeを入れなおす手順（Windows 11）

会社の自宅用PCで、Chromeを更新できないときの手順です。パソコンに詳しくなくても進められるように、1つずつ書いています。

- 所要時間：30分ほど（再起動が1回あります）
- 作業中も、Edgeは普通に使えます
- ブックマークなどのデータは、消えません（念のため、最初にコピーを取ります）
- 途中で止まったときは、そこで終わりにして、画面の写真を送ってください（このページの下の「うまくいかないとき」を見てください）

## 最初に読んでください

### コマンドの貼り付けかた

この手順では、灰色の枠（コマンド）が出てきます。

1. 枠の右上にある **コピーのボタン**（四角が2つ重なったマーク）を押します
2. 黒い画面（PowerShell）の中で、**右クリック**します（貼り付けられます）
3. **Enter** キーを押します

枠は、**上から順に、1つずつ**実行してください。実行したら、終わるまで待ってから、次に進みます。

![コピー、右クリック、Enterの流れ](img/fig3_paste.jpg)

### 黒い画面（管理者のPowerShell）の開きかた

1. 画面の左下にあるWindowsのマーク（スタート）を、**右クリック**します
2. 「ターミナル（管理者）」または「Windows PowerShell（管理者）」を選びます
3. 「このアプリがデバイスに変更を加えることを許可しますか？」と出たら、「はい」を押します

![スタートを右クリックして、ターミナル（管理者）を選ぶ](img/fig1_start_menu.jpg)

![「はい」を押す](img/fig2_uac.jpg)

### 管理者になっているかの確認

次のコマンドを実行して、**True** と出れば、準備はできています。**False** と出たときは、いったん黒い画面を閉じて、上の手順で開きなおしてください。

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

### 注意

- 赤い文字が出ても、あわてなくて大丈夫です。手順に「こう出たら問題ありません」と書いてあるものは、そのまま進めてください
- 「【写真】」と書いてあるところは、画面の写真（スクリーンショットでも可）を撮っておいてください
- **作業の前に、Chromeをすべて閉じてください**（開いているウィンドウがあれば、右上の×で閉じます）

---

## 手順1：ブックマークのコピーを取る（念のため）

デスクトップに「chrome_backup」というフォルダがすでにあっても、そのまま使います。

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\Desktop\chrome_backup" | Out-Null; Copy-Item "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Bookmarks" "$env:USERPROFILE\Desktop\chrome_backup\Bookmarks" -Force -ErrorAction SilentlyContinue; Get-ChildItem "$env:USERPROFILE\Desktop\chrome_backup" | Select-Object Name,Length
```

「Bookmarks」という名前が表示されれば、コピーできています。

## 手順2：いまのChromeの状態を確認する

【写真】2つとも、結果を撮ってください。

**2-1：登録されているChrome**

Chromeが2つ（バージョンが違うもの）出てきたら、それが不具合の原因の可能性があります。1つだけのときも、そのまま次に進んでください。

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall","HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall" | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" } | Select-Object PSChildName,DisplayVersion
```

実行すると、次のように表示されます（例です。数字や行の数は、パソコンによって違います）。

![Chromeが2つ表示される例](img/fig4_two_chromes.jpg)

**2-2：実際に入っているChromeのバージョン**

この数字は、手順8で比べるので、写真に残してください。「見つかりません」のようなエラーが出たときは、その場所にChromeが入っていないということです。そのまま次に進んでください。

```powershell
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
```

## 手順3：Chromeを削除する（アンインストール）

2段階で実行します。数字（ExitCode）は、**0・3010・1605 のどれでも問題ありません**。何も表示されなかったときも、問題ありません。

**3-1：1つ目**

```powershell
$k="HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall","HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall"; New-Item -ItemType Directory -Force "$env:USERPROFILE\Desktop\logs" | Out-Null; $g = Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" -and $_.PSChildName -match '^\{' }; foreach ($x in $g) { $p=Start-Process msiexec -ArgumentList @('/x',$x.PSChildName,'/qn','/l*v',"$env:USERPROFILE\Desktop\logs\chrome_uninst_$($x.DisplayVersion).log") -Wait -PassThru; $x.DisplayVersion + " ExitCode: " + $p.ExitCode }
```

**3-2：2つ目**

```powershell
$k="HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall","HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall"; $u = Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" -and $_.PSChildName -notmatch '^\{' }; foreach ($x in $u) { if ($x.UninstallString -match '^"([^"]+)"\s*(.*)$') { $p=Start-Process $Matches[1] -ArgumentList ($Matches[2] + ' --force-uninstall') -Wait -PassThru; $x.DisplayVersion + " ExitCode: " + $p.ExitCode } else { "形式が違います: " + $x.UninstallString } }
```

## 手順4：残りをきれいに消す

古いChromeのフォルダと、登録の残りを消します。数分かかることがあります。「アクセスが拒否されました」と出ても、問題ありません。最後の行が止まったように見えたら、Enterを1回押してください。

```powershell
$k="HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall","HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall"
cmd /c rmdir /s /q "C:\Program Files\Google\Chrome"
Remove-Item "HKLM:\SOFTWARE\WOW6432Node\Google\Update\Clients\{8A69D345-D564-463C-AFF1-A69D9E530F96}" -Recurse -ErrorAction SilentlyContinue
Remove-Item "HKLM:\SOFTWARE\WOW6432Node\Google\Update\ClientState\{8A69D345-D564-463C-AFF1-A69D9E530F96}" -Recurse -ErrorAction SilentlyContinue
Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" } | ForEach-Object { Remove-Item $_.PSPath -Recurse }
"--- 残りの確認 ---"
Test-Path "C:\Program Files\Google\Chrome"
Get-ChildItem $k | Get-ItemProperty | Where-Object { $_.DisplayName -eq "Google Chrome" } | Select-Object PSChildName,DisplayVersion
```

【写真】最後の「残りの確認」の下が、**False** だけ（Chromeの表示が出ない）になっていれば成功です。

## 手順5：パソコンを再起動する

開いているファイルがあれば、保存してから実行してください。再起動したら、上の「黒い画面の開きかた」で、管理者のPowerShellをもう一度開いてください。

```powershell
Restart-Computer
```

## 手順6：最新のChromeをダウンロードする

再起動のあと、管理者のPowerShellで実行します。「サイズ」が **100000000（1億）より大きい数字** なら、ダウンロードできています。

```powershell
$d="$env:USERPROFILE\Downloads"; Invoke-WebRequest "https://dl.google.com/dl/chrome/install/googlechromestandaloneenterprise64.msi" -OutFile "$d\chrome_latest.msi"; "サイズ: " + (Get-Item "$d\chrome_latest.msi").Length
```

## 手順7：Chromeをインストールする

1〜2分かかります。**ExitCode: 0**（または 3010）と出れば成功です。

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\Desktop\logs" | Out-Null; $p=Start-Process msiexec -ArgumentList @('/i',"$env:USERPROFILE\Downloads\chrome_latest.msi",'/qn','/l*v',"$env:USERPROFILE\Desktop\logs\chrome_msi_clean2.log") -Wait -PassThru; "ExitCode: " + $p.ExitCode
```

【写真】ExitCode が出た画面を撮ってください。

## 手順8：入ったことを確認する

```powershell
(Get-Item "C:\Program Files\Google\Chrome\Application\chrome.exe").VersionInfo.ProductVersion
```

【写真】手順2-2で確認したバージョンより、**大きい数字** が出ていれば成功です（手順2-2でエラーが出た方は、数字が表示されれば成功です）。

最後に、Chromeを開いて、ブックマークが残っていることを確認してください。

成功したときの画面の例です（数字は、パソコンや日によって違います）。

![成功したときの画面の例](img/fig5_success.jpg)

---

## うまくいかないとき

- ExitCode が **0・3010 以外**（1603 など）のとき、またはバージョンが変わらないときは、**そこで作業を止めて**、画面の写真と一緒にデジタル戦略Gへ連絡してください。繰り返し実行しないでください
- Chromeが開かないときも、Edgeはそのまま使えます。慌てずに連絡してください
- コマンドを貼り付けても何も起きないときは、黒い画面をクリックして、もう一度右クリックしてみてください

## 連絡するときに送ってほしい写真

- 手順2の2枚
- 手順4の最後の画面
- 手順7の画面（ExitCode）
- 手順8の画面（バージョン）
