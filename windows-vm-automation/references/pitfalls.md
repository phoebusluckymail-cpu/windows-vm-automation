# 坑清单

每条含：现象 / 根因 / 证据 / 解法。均来自实盘。

---

## #1 DPAPI 凭据在 WinRM 里解不开

**现象**

```
ConvertTo-SecureString : 数据无效或不是一个有效的加密状态
ImportSecureString_InvalidArgument_CryptographicError
```

**根因**：WinRM 是网络登录，不加载用户配置文件，DPAPI 拿不到用户主密钥。

**证据**：同一个 `cred.dat`，WinRM 直连失败；改用计划任务执行，同一份文件解密成功、账号列表正常输出。

**解法**：凡是碰 DPAPI 的脚本（凭据解密、浏览器 profile）**一律走计划任务**。

**反直觉点**：**WinRM 解密失败 ≠ 凭据文件损坏**。不要因此去重录凭据。

---

## #2 `schtasks /TR` 不能嵌套引号

**现象**

```
错误: 无效参数/选项 - 'C:\ss\tools\auto_login.mjs'
```

**根因**：`/TR "cmd /c "C:\path\x.exe" "C:\path\y.mjs""` 里的内层引号被 schtasks 当成参数分隔。

**解法**：写一个 `.cmd` 包装，`/TR` 只指向这个 .cmd：

```powershell
$cmd = '@echo off
"C:\ss\node\node.exe" "C:\ss\tools\task.mjs" > "C:\ss\logs\task.log" 2>&1'
Set-Content 'C:\ss\run.cmd' -Value $cmd -Encoding ASCII
schtasks /Create /TN "SS_Job" /TR "C:\ss\run.cmd" ...
```

---

## #3 中文输出全是乱码

**现象**

```
鎵?1/6: 鎻愪氦 200锛屽懡涓?151
```

**根因**：控制台代码页（936/GBK）与 Node 的 UTF-8 输出不一致。

**解法**：**不要看控制台**。把输出重定向到文件，再用 `Get-Content -Encoding UTF8` 读：

```powershell
& node task.mjs > C:\ss\logs\out.log 2>&1
Get-Content C:\ss\logs\out.log -Encoding UTF8
```

计划任务里天然就是写文件的，所以计划任务反而不会遇到这个问题。

---

## #4 禁止运行脚本（ExecutionPolicy）

**现象**

```
无法加载文件 xxx.ps1，因为在此系统上禁止运行脚本
```

**解法**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\ss\task.ps1
```

或直接内联在 `Invoke-Command` 的 ScriptBlock 里，不落 .ps1 文件。

---

## #5 `pwsh` 不存在

**现象**

```
无法将"pwsh"项识别为 cmdlet、函数、脚本文件或可运行程序的名称
```

**根因**：目标机只有 Windows PowerShell 5.1，没有 PowerShell 7。

**解法**：用 `powershell.exe`（5.1），或 `Invoke-Command` 远程执行 ScriptBlock（走的是目标机的 PowerShell，版本由对端决定）。

---

## #6 内联 `node -e` 引号爆炸

**现象**：PowerShell 报语法错误，或 Python 报 `unexpected character after line continuation character`。

**根因**：PowerShell 双引号字符串里的 `\"`、`$`、反引号会被解析。

**解法**：**多行或含引号的代码，一律写成 .mjs / .py 文件再执行**，不要内联。

反面例子：`& python -c "import ...; s.replace('${station}', ...)"` —— `$` 和 `\` 双重解析，必炸。

---

## #7 GUI 程序在 session 0 里没有窗口

**现象**

- 进程起来了（`Get-Process` 能看到）
- `MainWindowTitle` 为空
- UI Automation `FindAll` 返回 0 个元素

**根因**：WinRM 启动的进程在 session 0（服务会话），没有桌面。

**证据**：`Get-Process ziniao | Select SessionId` 全部是 `0`；改成计划任务 `/IT` 后 SessionId 变成 `1`，窗口出现。

**解法**：
1. 先确认有交互会话（`query user`）
2. 没有的话：人工 RDP 登录，或开自动登录 + 重启
3. 用 `schtasks ... /IT` 启动 GUI 程序

---

## #8 长任务用 `Invoke-Command` 会卡死

**现象**：命令一直不返回，最终超时，但远端脚本其实还在跑。

**根因**：`Invoke-Command` 等到远端命令结束才返回，没有超时控制。

**解法**：长任务一律「计划任务启动 + 日志轮询」，见 cookbook §5。

---

## #9 `schtasks /End` 杀不掉 .cmd 里的子进程

**现象**：任务已删除，`node` 进程还在跑、还在发请求。

**根因**：`/End` 只结束任务实例，`.cmd` 派生的子进程会挂到别处。

**解法**：补一步按命令行匹配杀进程：

```powershell
Get-CimInstance Win32_Process |
  Where-Object { $_.CommandLine -match 'task\.mjs' } |
  ForEach-Object { Stop-Process -Id $_.ProcessId -Force }
```

杀完**必须复查计数为 0**。

---

## #10 ping 不通，但 WinRM 通

**现象**：`Test-Connection` 返回 False，于是判断"机器没开"。

**根因**：ICMP 被防火墙拦，5985 端口是通的。

**解法**：用 `Test-NetConnection -Port 5985` 判断可达性。

---

## #11 自动登录会在注册表明文存密码

**现象**：为了实现重启后自动进桌面，写了 `DefaultPassword`。

**风险**：明文可被本机任何管理员读取。

**解法**：
- 只在需要 GUI 的窗口期开启
- **任务完成立即关闭**：

```powershell
Set-ItemProperty $k -Name 'AutoAdminLogon' -Value '0' -Type String
Remove-ItemProperty $k -Name 'DefaultPassword' -ErrorAction SilentlyContinue
```

- 关闭后确认 `DefaultPassword` 已不存在

---

## #12 `Copy-Item -ToSession` 不会创建目标目录

**现象**：`Could not find a part of the path`。

**解法**：先 `New-Item -ItemType Directory -Force <目标目录>`，再复制。

---

## #13 计划任务 `/IT` 在没有登录会话时静默不执行

**现象**：`schtasks /Run` 返回成功，但什么都没有发生，日志也没生成。

**根因**：`/IT` 要求该用户处于已登录的交互会话。

**解法**：先用 `query user` 确认会话存在；不存在时改用不带 `/IT` 的任务（纯 CLI 场景），或先建立会话。

---

## #14 端口开放 ≠ 服务可用

**现象**：`Test-NetConnection -Port 9481` 为 True，直接调用却返回 401。

**根因**：端口监听正常，但服务要求鉴权。

**解法**：探测到端口开放后，再发一个只读请求看状态码（401/403 说明服务活着，只是要凭证）。

---

## #15 中文路径在远端脚本里出错

**现象**：`C:\Users\lyh\Documents\ChatGPT\AI运营\...` 在远端报找不到。

**解法**：
- 远端工作目录一律用 ASCII 路径（`C:\ss\...`）
- 本地路径只出现在调用侧，不写进远端脚本
- 必须传中文路径时，先 `Set-Location` 到该目录再相对引用

---

## #16 计划任务重复创建会覆盖

**现象**：改了任务内容，跑起来还是旧的。

**解法**：`/Create` 必须带 `/F` 覆盖；或先 `/Delete` 再建。改完用 `schtasks /Query /TN <名> /V /FO LIST` 确认实际命令行。