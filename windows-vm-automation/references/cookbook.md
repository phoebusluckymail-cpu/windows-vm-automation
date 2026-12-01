# PowerShell 片段合集

所有片段均实盘验证过，可直接复制。

---

## 1. 连接

```powershell
$IP = '127.0.0.1'
$pw = ConvertTo-SecureString '<密码>' -AsPlainText -Force
$cr = New-Object System.Management.Automation.PSCredential('administrator', $pw)
```

### 端口探测（不要只 ping）

```powershell
Test-NetConnection -ComputerName $IP -Port 5985 -InformationLevel Quiet
```

### 一次连多步：用 PSSession

```powershell
$s = New-PSSession -ComputerName $IP -Credential $cr
try {
  Invoke-Command -Session $s -ScriptBlock { ... }
  Copy-Item ... -ToSession $s
} finally { Remove-PSSession $s }
```

`PSSession` 可复用连接，批量操作比反复 `Invoke-Command` 快得多。

---

## 2. 环境自检

```powershell
Invoke-Command -ComputerName $IP -Credential $cr -ScriptBlock {
  $os = Get-CimInstance Win32_OperatingSystem
  "OS: {0} {1}" -f $os.Caption, $os.Version
  "内存可用: {0:N1} GB" -f ($os.FreePhysicalMemory/1MB)
  Get-PSDrive C | ForEach-Object { "C盘剩余: {0:N1} GB" -f ($_.Free/1GB) }
  "会话:"; (query user 2>&1 | Out-String)
  "Node: " + (& 'C:\ss\node\node.exe' --version 2>&1)
}
```

---

## 3. 目录与同步

```powershell
# 远端建目录
Invoke-Command -Session $s -ScriptBlock {
  New-Item -ItemType Directory -Force 'C:\ss\tools','C:\ss\logs','C:\ss\exports' | Out-Null
}

# 上传
Copy-Item -Path '本地\tools\*.mjs' -Destination 'C:\ss\tools' -ToSession $s -Force

# 下载
Copy-Item -Path 'C:\ss\exports\*.json' -Destination '本地\exports' -FromSession $s -Force
```

**注意**：`-ToSession` 不会创建目标目录，必须先建。

---

## 4. 计划任务模板

### 4.1 一次性执行并抓日志

```powershell
$name = 'SS_Job'
$log  = 'C:\ss\logs\job.log'

$cmd = @"
@echo off
"C:\ss\node\node.exe" "C:\ss\tools\task.mjs" > "$log" 2>&1
echo EXITCODE=%ERRORLEVEL% >> "$log"
"@
Set-Content 'C:\ss\run_job.cmd' -Value $cmd -Encoding ASCII

schtasks /Create /TN $name /TR "C:\ss\run_job.cmd" /SC ONCE /ST 23:59 `
  /RU "Administrator" /RP "<密码>" /F /RL HIGHEST | Out-Null
schtasks /Run /TN $name | Out-Null

Start-Sleep -Seconds 20
Get-Content $log -Encoding UTF8

schtasks /Delete /TN $name /F | Out-Null
Remove-Item 'C:\ss\run_job.cmd' -Force
```

### 4.2 交互式（GUI 程序）

```powershell
schtasks /Create /TN "Launch" /TR "'C:\Program Files\App\app.exe'" /SC ONCE /ST 23:59 `
  /RU "Administrator" /RP "<密码>" /F /IT /RL HIGHEST
schtasks /Run /TN "Launch"
```

`/IT` 只在**该用户已登录**时有效；无会话时会静默不执行。

### 4.3 每日定时

```powershell
schtasks /Create /TN "SS_Daily" /TR "C:\ss\run_daily.cmd" /SC DAILY /ST 03:30 `
  /RU "Administrator" /RP "<密码>" /F /RL HIGHEST
```

改时间用 `/Create ... /F` 覆盖，或 `schtasks /Change /TN ... /ST 04:00`。

---

## 5. 长任务轮询

```powershell
# 启动后不等待，改为周期性读日志
$deadline = (Get-Date).AddMinutes(30)
while ((Get-Date) -lt $deadline) {
  $log = Invoke-Command -Session $s -ScriptBlock { Get-Content 'C:\ss\logs\job.log' -Encoding UTF8 -ErrorAction SilentlyContinue }
  if ($log -match 'EXITCODE=') { break }
  Start-Sleep -Seconds 30
}
$log | Select-Object -Last 30
```

判断完成靠日志里的 `EXITCODE=` 标记，别靠"进程还在不在"——计划任务结束后进程可能已退出但结果没写完。

---

## 6. 停止与清理

```powershell
schtasks /End /TN "SS_Job" 2>&1 | Out-Null
schtasks /Delete /TN "SS_Job" /F 2>&1 | Out-Null

Get-CimInstance Win32_Process |
  Where-Object { $_.CommandLine -match 'task\.mjs' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

(Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -match 'task\.mjs' } | Measure-Object).Count
```

---

## 7. 凭据（DPAPI）

### 写入

```powershell
$json = @{ accounts = @(
  [PSCustomObject]@{ name = 'user1'; password = 'pass1' }
) } | ConvertTo-Json -Compress -Depth 6

$sec = ConvertTo-SecureString -String $json -AsPlainText -Force
$enc = ConvertFrom-SecureString -SecureString $sec
[System.IO.File]::WriteAllText('C:\ss\cred.dat', $enc, (New-Object System.Text.UTF8Encoding($false)))
icacls 'C:\ss\cred.dat' /inheritance:r /grant:r "Administrators:(R,W)" "SYSTEM:(R,W)" | Out-Null
```

**必须在计划任务里执行**（WinRM 下会失败）。

### 验证

不要用 WinRM 判断。写个 `verify.ps1` 走计划任务：

```powershell
$enc = Get-Content -Raw 'C:\ss\cred.dat'
$sec = ConvertTo-SecureString $enc
$bstr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($sec)
try { $json = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($bstr) }
finally { [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($bstr) }
($json | ConvertFrom-Json).accounts | ForEach-Object { $_.name }
```

---

## 8. 截图（交互会话）

```powershell
Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing
$b = [System.Windows.Forms.Screen]::PrimaryScreen.Bounds
$bmp = New-Object System.Drawing.Bitmap $b.Width, $b.Height
$g = [System.Drawing.Graphics]::FromImage($bmp)
$g.CopyFromScreen($b.Location, [System.Drawing.Point]::Empty, $b.Size)
$bmp.Save('C:\ss\logs\screen.png', [System.Drawing.Imaging.ImageFormat]::Png)
```

通过 `/IT` 计划任务执行，再 `Copy-Item -FromSession` 取回。

---

## 9. 进程与窗口排查

```powershell
# 进程 + 会话 ID（判断是否在交互会话）
Get-Process app -ErrorAction SilentlyContinue | Select-Object Id, SessionId, MainWindowTitle, Responding

# 完整命令行
Get-CimInstance Win32_Process | Where-Object { $_.Name -match 'node|app' } |
  Select-Object ProcessId, @{n='Cmd';e={$_.CommandLine.Substring(0,[Math]::Min(160,$_.CommandLine.Length))}}

# 监听端口
$pids = (Get-Process app -ErrorAction SilentlyContinue).Id
Get-NetTCPConnection -State Listen | Where-Object { $pids -contains $_.OwningProcess } |
  Select-Object LocalAddress, LocalPort, OwningProcess
```

`SessionId = 0` 表示服务会话（无桌面）；`1` 及以上通常有交互桌面。

---

## 10. 编码

```powershell
# 远端输出重定向到文件，再按 UTF-8 读
& 'C:\ss\node\node.exe' task.mjs > C:\ss\logs\out.log 2>&1
Get-Content 'C:\ss\logs\out.log' -Encoding UTF8
```

控制台直接看中文几乎必然乱码（代码页 936 vs UTF-8），**永远走文件**。