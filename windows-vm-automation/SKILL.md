---
name: windows-vm-automation
version: 1.0.0
description: "在 Windows 虚拟机上部署与运维自动化任务系统：WinRM 远程执行、便携 Node/Python 环境、DPAPI 凭据、计划任务调度、GUI 会话、日志轮询与排障。当用户要在远程 Windows 机器上装环境、迁移脚本、配定时任务、跑长任务，或排查 WinRM 连不上 / DPAPI 解不开 / 中文乱码 / 引号被吃 / GUI 起不来时使用。"
metadata:
  requires:
    bins: ["pwsh", "node", "python"]
---

# Windows 虚拟机：部署与运维自动化系统

在远程 Windows 机器上把一套本地脚本变成**可长期无人值守运行**的服务。

本 Skill 来自实盘：一台 Win10 抓取机（`127.0.0.1`）运行卖家精灵采集系统，累计跑过 470 次/批的接口调用、3 账号轮换登录、紫鸟客户端安装。

---

## 0. 先判断：这台机器适合跑什么

| 任务类型 | 能否无人值守 | 执行方式 |
|---|---|---|
| 纯 CLI（Node/Python 脚本、API 调用、文件处理） | ✅ | WinRM 直连，或计划任务 |
| 需要用户配置文件（DPAPI 解密、浏览器 profile） | ✅ | **必须**计划任务 |
| 需要 GUI（Electron 客户端、桌面软件） | ⚠️ | 计划任务 + 已登录的交互会话 |
| 需要人手输入（验证码、扫码登录） | ❌ | 人工 RDP |

**这条分界线是本 Skill 最核心的判断**，判断错会浪费大量时间在"为什么命令没反应"上。

---

## 1. 连接与自检

```powershell
$pw = ConvertTo-SecureString '<密码>' -AsPlainText -Force
$cr = New-Object System.Management.Automation.PSCredential('administrator', $pw)

Invoke-Command -ComputerName <IP> -Credential $cr -ScriptBlock {
  $os = Get-CimInstance Win32_OperatingSystem
  "OS: {0} {1}" -f $os.Caption, $os.Version
  "内存可用: {0:N1} GB" -f ($os.FreePhysicalMemory/1MB)
  Get-PSDrive C | ForEach-Object { "C盘剩余: {0:N1} GB" -f ($_.Free/1GB) }
  "会话:"; (query user 2>&1 | Out-String)
}
```

**先测端口，不要只 ping**：

```powershell
Test-NetConnection -ComputerName <IP> -Port 5985 -InformationLevel Quiet
```

ICMP 常被防火墙拦，但 WinRM 是通的——**ping 不通不代表连不上**。

WinRM 未开启时，在机器上（或通过其他通道）执行：

```powershell
Enable-PSRemoting -Force
```

---

## 2. 环境部署

### 2.1 目录约定

```
C:\ss\
├─ node\           便携版 Node（不写系统 PATH）
├─ tools\          *.mjs / *.ps1 脚本
├─ logs\           运行日志
├─ exports*\       数据输出
├─ cred.dat        DPAPI 加密凭据
└─ run_*.cmd       计划任务的包装脚本
```

固定目录的好处：所有脚本用绝对路径，切用户、切会话都不受影响。

### 2.2 便携 Node（推荐）

不装系统级 Node，避免 PATH 和版本污染：

1. 下载 Windows zip 版 Node，解压到 `C:\ss\node`
2. 可执行文件：`C:\ss\node\node.exe`
3. 调用一律写全路径：`& 'C:\ss\node\node.exe' script.mjs`

**检查脚本零依赖**：用 Node 内置 `fetch` / `WebSocket` 写的脚本不需要 `npm install`，拷过去就能跑。有 `node_modules` 的才需要打包同步。

### 2.3 脚本同步

```powershell
$s = New-PSSession -ComputerName <IP> -Credential $cr
Copy-Item -Path '本地\tools\*.mjs' -Destination 'C:\ss\tools' -ToSession $s -Force
# 取回
Copy-Item -Path 'C:\ss\exports\*.json' -Destination '本地\exports' -FromSession $s -Force
Remove-PSSession $s
```

传输前先建好远端目录（`New-Item -ItemType Directory -Force`），`Copy-Item -ToSession` 不会自动建。

---

## 3. 凭据：DPAPI 与它的限制

Windows 上用 DPAPI 加密凭据，**明文不落盘**：

```powershell
$sec = ConvertTo-SecureString -String $json -AsPlainText -Force
$enc = ConvertFrom-SecureString -SecureString $sec
[System.IO.File]::WriteAllText($path, $enc, (New-Object System.Text.UTF8Encoding($false)))
icacls $path /inheritance:r /grant:r "Administrators:(R,W)" "SYSTEM:(R,W)"
```

**DPAPI 绑定机器 + 用户**，文件拷到别的机器解不开。

### 关键坑：WinRM 解不开 DPAPI

WinRM 是**网络登录**，不加载用户配置文件，拿不到 DPAPI 主密钥：

```
ConvertTo-SecureString : 数据无效或不是一个有效的加密状态
ImportSecureString_InvalidArgument_CryptographicError
```

**解法：用计划任务执行**（计划任务会加载用户配置）。

排查时务必记住：**WinRM 解密失败 ≠ 凭据坏了**。判断凭据是否可用，只能看计划任务里的运行结果。

### 录入凭据

交互式脚本（`Read-Host`）没法在 WinRM 里跑。批量录入的做法：

1. 写一次性脚本，内含账号（用后即删）
2. 用同样的 `ConvertFrom-SecureString` 逻辑写入
3. 通过**计划任务**执行
4. 执行完立即 `Remove-Item` 脚本本身

---

## 4. 执行任务

### 4.1 WinRM 直连（最快，优先试）

```powershell
Invoke-Command -ComputerName <IP> -Credential $cr -ScriptBlock {
  & 'C:\ss\node\node.exe' 'C:\ss\tools\task.mjs' 'arg1' 'arg2'
}
```

适用：纯 CLI、不碰 DPAPI、不要 GUI。

**超时**：Invoke-Command 没有内置超时，长任务用计划任务 + 日志轮询（见 4.2），否则会把连接挂死。

> Invoke-Command 会一直等到远端命令结束。对定时任务/长脚本，一律走 4.2，不要直接 Invoke。

### 4.2 计划任务（长任务、DPAPI、GUI 的唯一正解）

```powershell
# 1. 写 .cmd 包装（关键：schtasks /TR 不能嵌套引号）
$cmd = '@echo off
"C:\ss\node\node.exe" "C:\ss\tools\login.mjs" > "C:\ss\logs\login.log" 2>&1
echo EXITCODE=%ERRORLEVEL% >> "C:\ss\logs\login.log"'
Set-Content 'C:\ss\run_login.cmd' -Value $cmd -Encoding ASCII

# 2. 建任务并立即运行
schtasks /Create /TN "SS_Login" /TR "C:\ss\run_login.cmd" /SC ONCE /ST 23:59 `
  /RU "Administrator" /RP "<密码>" /F /RL HIGHEST | Out-Null
schtasks /Run /TN "SS_Login" | Out-Null

# 3. 轮询日志
Start-Sleep -Seconds 25
Get-Content 'C:\ss\logs\login.log' -Encoding UTF8

# 4. 清理（任务可删，已启动的进程不受影响）
schtasks /Delete /TN "SS_Login" /F | Out-Null
Remove-Item 'C:\ss\run_login.cmd' -Force
```

**为什么必须用 .cmd 包装**：`/TR` 里再嵌一层引号会被 schtasks 解析成参数，报
`错误: 无效参数/选项 - 'C:\ss\tools\xxx.mjs'`。

### 4.3 轮询而不是阻塞

长任务（几分钟以上）的通用模式：

```
启动 → 立刻返回 → 隔一段时间读日志 → 判断是否出现完成标记 → 决定继续等/收尾
```

日志末尾追加 `echo EXITCODE=%ERRORLEVEL%` 是判断完成的可靠信号。

---

## 5. GUI 与交互会话

Electron / 桌面客户端**需要真实的交互桌面**。没有会话时：

- 进程能起来（`session 0`），但 `MainWindowTitle` 为空
- UI Automation 找不到窗口，`FindAll` 返回 0
- 截图会失败或全黑

### 检查会话

```powershell
query user
```

### 需要 GUI 时的三条路

| 方式 | 适用 | 代价 |
|---|---|---|
| 人工 RDP 登录 | 一次性配置、验证码 | 需要人 |
| 自动登录（重启后进桌面） | 长期无人值守 | 注册表明文存密码 |
| 不碰 GUI | 首选 | — |

**自动登录**：

```powershell
$k = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'
Set-ItemProperty $k -Name 'AutoAdminLogon'   -Value '1' -Type String
Set-ItemProperty $k -Name 'DefaultUserName'  -Value 'Administrator' -Type String
Set-ItemProperty $k -Name 'DefaultPassword'  -Value '<密码>' -Type String
Restart-Computer -Force
```

**用完必须关掉**（密码在注册表明文）：

```powershell
Set-ItemProperty $k -Name 'AutoAdminLogon' -Value '0' -Type String
Remove-ItemProperty $k -Name 'DefaultPassword' -ErrorAction SilentlyContinue
```

### 在交互会话里启动 GUI 程序

```powershell
schtasks /Create /TN "Launch" /TR "'C:\Program Files\App\app.exe'" /SC ONCE /ST 23:59 `
  /RU "Administrator" /RP "<密码>" /F /IT /RL HIGHEST
schtasks /Run /TN "Launch"
```

`/IT` = 交互式运行，只在用户已登录时生效。

### 远程截图（确认界面状态）

写 `.ps1` 用 `CopyFromScreen`，通过**交互式计划任务**执行：

```powershell
Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing
$b = [System.Windows.Forms.Screen]::PrimaryScreen.Bounds
$bmp = New-Object System.Drawing.Bitmap $b.Width, $b.Height
$g = [System.Drawing.Graphics]::FromImage($bmp)
$g.CopyFromScreen($b.Location, [System.Drawing.Point]::Empty, $b.Size)
$bmp.Save('C:\ss\logs\screen.png', [System.Drawing.Imaging.ImageFormat]::Png)
```

取回后直接看图，比猜"程序卡在哪"有效得多。

---

## 6. 停止与清理

```powershell
# 1. 结束计划任务
schtasks /End /TN "SS_Job" 2>&1 | Out-Null
schtasks /Delete /TN "SS_Job" /F 2>&1 | Out-Null

# 2. 杀掉残留进程（按命令行匹配，避免误杀同名进程）
Get-CimInstance Win32_Process |
  Where-Object { $_.CommandLine -match 'task\.mjs' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }

# 3. 确认
(Get-CimInstance Win32_Process | Where-Object { $_.CommandLine -match 'task\.mjs' } | Measure-Object).Count
```

`schtasks /End` 只结束任务实例，**不保证杀掉子进程**（尤其是 .cmd 里启动的 node），必须补一步按命令行杀。

---

## 7. 常见坑

| 现象 | 根因 | 解法 |
|---|---|---|
| 中文全是乱码 | 控制台代码页与 UTF-8 不一致 | 输出重定向到文件，用 `Get-Content -Encoding UTF8` 读；不要看控制台 |
| `禁止运行脚本` | ExecutionPolicy | `powershell -NoProfile -ExecutionPolicy Bypass -File x.ps1` |
| `无效参数/选项 - 'xxx.mjs'` | `schtasks /TR` 嵌套引号 | 用 .cmd 包装 |
| `无法将"pwsh"项识别为...` | 目标机只有 Windows PowerShell | 用 `powershell.exe`，或 `Invoke-Command` 直接跑 |
| `node -e "..."` 引号爆炸 | PowerShell 解析嵌套引号 | 写成 .mjs/.py 文件再执行，别用内联 |
| DPAPI 解密失败（WinRM） | 网络登录无用户配置 | 改计划任务执行 |
| GUI 进程起来但没窗口 | session 0 无交互桌面 | 需要已登录的交互会话 |
| 长任务 Invoke-Command 卡死 | 无内置超时 | 计划任务 + 日志轮询 |
| 进程杀了还在 | .cmd 子进程 | 按 CommandLine 匹配 Stop-Process |
| 中文文件名/路径报错 | 编码 | 路径全用 ASCII，或确认 UTF-8 |

---

## 8. 部署检查清单

**环境**
- [ ] WinRM 5985 可连（不依赖 ping）
- [ ] 磁盘余量 > 10 GB
- [ ] 便携 Node 落地，`node --version` 正常
- [ ] 脚本目录、日志目录、输出目录已建

**凭据**
- [ ] 凭据文件存在且 ACL 收紧（仅 Administrators/SYSTEM）
- [ ] 用**计划任务**验证可解密（不要用 WinRM 判断）
- [ ] 账号数量与轮换策略确认

**执行**
- [ ] 纯 CLI 任务已用 WinRM 直连跑通一次
- [ ] 长任务已用计划任务跑通一次，日志有完成标记
- [ ] 定时任务已注册，并验证过一次触发
- [ ] 停止/清理路径可用（任务能删、进程能杀）

**GUI（如需要）**
- [ ] 交互会话存在（`query user`）
- [ ] 自动登录是否开启已记录，用完是否关闭
- [ ] 截图可拿到，能确认界面状态

---

## 9. 参考

- 具体项目的接口/口径/业务逻辑，看对应业务 Skill（如 `sellersprite-extension-scrape`）
- PowerShell 片段合集：`references/cookbook.md`
- 坑的完整记录：`references/pitfalls.md`

---

## 版本记录

| 版本 | 日期 | 变更 |
|---|---|---|
| 1.0.0 | 2026-11-12 | 首次创建：WinRM/DPAPI/计划任务/GUI/编码等实盘经验 |