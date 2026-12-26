# 缺氧综合数据库（安装包发布）

这个仓库提供《缺氧综合数据库》的桌面版安装包和更新说明。当前仅维护和发布 Windows x64 简体中文版。

## 下载 v0.1.14

- [下载 Windows x64 简体中文安装包](https://github.com/mengzhishang123/oni-release/releases/download/v0.1.14/oni-database-v0.1.14-x64-zh-CN-setup.exe)
- [下载 SHA256 校验文件](https://github.com/mengzhishang123/oni-release/releases/download/v0.1.14/oni-database-v0.1.14-sha256.txt)
- [查看本版更新](https://github.com/mengzhishang123/oni-release/releases/tag/v0.1.14) · [最新版本](https://github.com/mengzhishang123/oni-release/releases/latest) · [所有版本](https://github.com/mengzhishang123/oni-release/releases)

## 安装提示

- 本版安装包未签名，Windows 可能提示“未知发布者”。建议先按下方步骤核对下载文件。
- 应用需要 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。如果电脑缺少该组件，请另行安装。
- 安装完成后可从开始菜单启动。安装时也可以选择创建桌面快捷方式。

## 校验信息

在安装包所在文件夹打开 PowerShell，运行以下命令。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\oni-database-v0.1.14-x64-zh-CN-setup.exe
```

将输出中的 `Hash` 与 `oni-database-v0.1.14-sha256.txt` 中的值逐位核对，大小写可以忽略。如果两者不同，请勿运行安装包。
