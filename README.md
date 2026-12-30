# AI 创建的常用工具

这里统一存放由 AI 协助制作的 Windows 常用小工具，均为可直接运行的单文件 exe。

## 工具列表

### 1. GitHub 访问助手.exe

GitHub Hosts 助手：从公开数据源获取 GitHub 相关域名的候选 IP，在本机验证后按需写入系统 `hosts`，让浏览器、API、raw、Release 下载等正常访问 GitHub。

- 默认只检测 `github.com`，其他 GitHub 域名按需勾选。
- 候选源包括 GitHub520、阿里 DoH、DNSPod DoH、站长之家、GitHub Meta。
- 本机校验 TCP 443、TLS 与对应域名的 HTTP 响应，而不只检查 ping。
- 支持按域名分组查看可用 IP、单行“使用”、“一键应用推荐方案”、写入前复测与预览。
- 写入前自动保存 hosts 备份；支持撤销本次修改、从历史备份恢复。
- 检测到已有冲突映射时会要求确认，并在确认后注释原行、支持精确恢复。

运行环境：Windows 10 / 11（64 位），.NET Framework 4.8（Windows 10 1903+ 通常已自带）。

双击运行后，先在界面中选择检测范围并点击检测；点击“使用”“撤销”“恢复”等写入操作时才会请求管理员权限。建议将 exe 放在普通、可写目录中运行。首次运行未签名程序时，Windows SmartScreen 可能弹出提示。

### 2. 系统硬件检测.exe

Windows 系统硬件检测小工具，单文件绿色程序，直接运行即可，具体以程序界面提示为准。

![系统硬件检测界面](images/hardware-detection.png)

## 文件校验

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| GitHub 访问助手.exe | 897,024 字节 | `bc562caa98ebe101d7b7eeb120f688d8816d7411f90179a14026b1694b2dd126` |
| 系统硬件检测.exe | 427,598 字节 | `250979e3594eef9f295fbeb71d039f069b82024309140b3f0c85690f92be4b12` |

可以在 PowerShell 中核对：

```powershell
Get-FileHash -Algorithm SHA256 '.\GitHub 访问助手.exe'
Get-FileHash -Algorithm SHA256 '.\系统硬件检测.exe'
```

## 说明

- 当前仓库中的 exe 均未做代码签名，请只从本仓库或可信来源下载运行。
- 使用“GitHub 访问助手”时，只有显式点击写入类操作才会修改 hosts；检测过程只读。
