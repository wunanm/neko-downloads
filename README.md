# Neko Relay Studio

Windows x64 桌面应用。可以在一个工作台里安排多位 AI 成员协作，探索工程、编写代码，或整理文字与方案。

**[下载便携版 ZIP · 177 MB](https://github.com/wunanm/neko-downloads/releases/download/v3.6.4/Neko-Relay-Studio-3.6.4-win-x64-portable.zip)**　·　[下载安装程序 EXE · 160 MB](https://github.com/wunanm/neko-downloads/releases/download/v3.6.4/Neko-Relay-Studio-3.6.4-win-x64.exe)　·　[全部附件](https://github.com/wunanm/neko-downloads/releases/tag/v3.6.4)

**v3.6.4 预发布版**　个人项目，提供 Windows x64 程序和使用说明。无需登录 GitHub。页面上方的 `Code → Download ZIP` 和发布页的 `Source code` 只包含下载仓库的说明文件。

> [!IMPORTANT]
> 程序使用本地测试证书，尚无受信任的发布者签名和时间戳，Windows 可能提示未知发布者。请先核对下方的 SHA-256。遇到系统拦截请停止，保留安全防护，不要导入测试根证书。

## 第一次使用

1. 推荐下载便携版。右键 ZIP，选择「全部解压」，在新文件夹里双击 `Open-Neko-Preview.cmd`。保留同级的 `win32-x64` 文件夹，无需另装 Node.js。
2. 可先在「角色插画」看看猫猫。首次打开时任务列表为空，便携版入口将资料保存在 `%LOCALAPPDATA%\Neko Relay Studio Preview\3.6.4`。请从上述入口启动，避免直接运行子目录中的 `neko.exe` 读写日常版资料。
3. 执行模型任务前，请在「Agent 接入中心」配置自己的成员。程序不含模型账号或额度，使用外部服务可能产生费用。建议先用空目录试做任务，只向可信项目授予运行权限。

想从开始菜单打开，可选择安装版。升级安装版前，请先备份任务和项目文件，保留原安装包和更新清单，退出应用后再安装到原目录。便携版按版本分开保存资料，旧版资料仍在原版本的目录中。

## 从 3.6.2 升级后有什么变化

- 「Agent 接入中心」把四只猫猫合并到一个「哈基米 · Antigravity」入口。测试一次连接就能检查共享账号，展开「型号设置」可以分别启停各型号的思考档位。
- 每次打开接入中心只显示一只猫猫。四只猫猫按随机顺序轮流出现，每轮各一次，换轮时也不会连续出现同一只。窗口打开期间头像保持不变，任务和对话中选用的模型不受影响。

[查看上一公开版本 3.6.2](https://github.com/wunanm/neko-downloads/releases/tag/v3.6.2)

## 核对下载文件

在下载目录打开 PowerShell，运行与所下载文件对应的一行，比较输出中的 `Hash` 与下表。若不一致，请勿运行文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Neko-Relay-Studio-3.6.4-win-x64-portable.zip
Get-FileHash -Algorithm SHA256 -LiteralPath .\Neko-Relay-Studio-3.6.4-win-x64.exe
```

| 文件 | SHA-256 |
| --- | --- |
| 便携 ZIP | `87a417c0f6b5bca04c00486c9559bac9a16121e75bb6696c47e99afeb07943dc` |
| 安装 EXE | `906ee7cc724856a70eb6b218cd8693d5ad160a1ff96b1b747ef282cca54b24be` |

附件中的 `.sha256` 供校验使用。只有通过应用做本地更新时，才需要把安装程序、同名 `.exe.update.json` 和 `latest.json` 放在同一目录。更新仅支持匹配的测试通道和公钥，校验失败请停止。

## 验证范围

已在 Windows 11 x64 开发机的隔离目录中验证 3.6.4 安装程序和便携版。便携版已实际解压启动，核对了界面、服务和初始任务列表。尚未在独立的全新 Windows 系统上完成首装验证。
