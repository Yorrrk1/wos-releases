# WOS 个人版

**[下载最新版 Windows x64 安装程序](https://github.com/Yorrrk1/wos-releases/releases/latest/download/WOS-Setup-x64.exe)**　·　[本次更新说明与文件校验值](https://github.com/Yorrrk1/wos-releases/releases/latest)　·　[历史版本](https://github.com/Yorrrk1/wos-releases/releases)

## 第一次使用

1. 下载 `WOS-Setup-x64.exe`，双击后选择「一键安装并打开」。无需 GitHub 账号。缺少 WebView2 时，请联网完成微软运行环境安装。
2. 在自己的电脑上创建工作区和账号，保管好恢复码。每台电脑独立保存数据。
3. 如需本机 AI，保留安装窗口中的下载选项。首次会在后台准备约 5 GB 的 Qwen3-8B 模型，可暂停后继续。已有模型的用户也可以在「数据与模型」中导入。

## 收到新版本时

- 从 1.2 起，默认在启动后和运行期间检查更新。保存编辑，点击底部「一键更新到…」，WOS 会校验安装包、备份已有工作区并重启。已有模型会保留。
- 也可点击「检查更新」，或按 `Ctrl + Shift + U`。使用 1.1 的用户需要先点「完全退出」，再打开新版安装程序，选择「备份并更新」。

安装程序尚无 Windows 发行者证书。请核对仓库地址和对应版本的 SHA-256。应用会用内置公钥验证更新清单。

只需下载 EXE。`WOS-update.json` 由应用读取，GitHub 自动生成的 Source code 归档无需下载。
