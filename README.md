# Neko Relay Studio

Windows x64 桌面应用。可以在一个工作台里安排多位 AI 成员协作，探索工程、编写代码，或整理文字与方案。

**[下载便携版 ZIP · 177 MB](https://github.com/wunanm/neko-downloads/releases/download/v3.6.2/Neko-Relay-Studio-3.6.2-win-x64-portable.zip)**　·　[下载安装程序 EXE · 160 MB](https://github.com/wunanm/neko-downloads/releases/download/v3.6.2/Neko-Relay-Studio-3.6.2-win-x64.exe)　·　[全部附件](https://github.com/wunanm/neko-downloads/releases/tag/v3.6.2)

**v3.6.2 预发布版**　个人项目，提供 Windows x64 程序和使用说明。无需登录 GitHub。页面上方的 `Code → Download ZIP` 和发布页的 `Source code` 只包含下载仓库的说明文件。

> [!IMPORTANT]
> 程序使用本地测试证书，尚无受信任的发布者签名和时间戳，Windows 可能提示未知发布者。请先核对下方的 SHA-256。遇到系统拦截请停止，保留安全防护，不要导入测试根证书。

## 第一次使用

1. 推荐下载便携版。右键 ZIP，选择「全部解压」，在新文件夹里双击 `Open-Neko-Preview.cmd`。保留同级的 `win32-x64` 文件夹，无需另装 Node.js。
2. 可先在「角色插画」看看猫猫。首次打开时任务列表为空，便携版入口将资料保存在 `%LOCALAPPDATA%\Neko Relay Studio Preview\3.6.2`。请从上述入口启动，避免直接运行子目录中的 `neko.exe` 读写日常版资料。
3. 执行模型任务前，请在「Agent 接入中心」配置自己的成员。程序不含模型账号或额度，使用外部服务可能产生费用。建议先用空目录试做任务，只向可信项目授予运行权限。

想从开始菜单打开，可选择安装版。已有旧版请先备份任务和项目文件，保留原安装包和更新清单。仅试用时选择便携版即可。

## 3.6.2 更新

- 新增四位 Gemini 成员、交互式对话卡片、工程探索和多成员协作。氦猫猫的头像和八张插画统一使用 Gemini 四角星发夹。
- 修复快速关闭再打开角色插画时画廊偶发空白的问题。
- 修复手机离线期间被撤销权限后，重新联网仍无法在原页面配对的问题。

## 核对下载文件

在下载目录打开 PowerShell，运行与所下载文件对应的一行，比较输出中的 `Hash` 与下表。若不一致，请勿运行文件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Neko-Relay-Studio-3.6.2-win-x64-portable.zip
Get-FileHash -Algorithm SHA256 -LiteralPath .\Neko-Relay-Studio-3.6.2-win-x64.exe
```

| 文件 | SHA-256 |
| --- | --- |
| 便携 ZIP | `9f5e31d12b1533382226f53104b725494ff0a7e37c7bc8741e4fb1a5173c3d56` |
| 安装 EXE | `0de94c2047fd3022c549489964abd6ff472a0bf57b2bc2a352527e1b315b14fb` |

附件中的 `.sha256` 供校验使用。只有通过应用做本地更新时，才需要把安装程序、同名 `.exe.update.json` 和 `latest.json` 放在同一目录。更新仅支持匹配的测试通道和公钥，校验失败请停止。

## 验证范围

已在 Windows 11 x64 开发机的隔离目录中验证便携版解压启动、安装版首装、备份恢复，以及从 2.6.2、3.0.1、3.6.0 和 3.6.1 升级及回退。尚未在独立的全新 Windows 系统上完成首装验证。
