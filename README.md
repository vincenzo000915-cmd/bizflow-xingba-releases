# BizFlow 杏吧版安装包公开分发

这个 repo 只存放 BizFlow 杏吧版（后台运营自动化平台）的安装包 — zip 文件 + HTML 安装说明，**不含源码**（源码在私有 repo）。

## 📥 下载最新版

👉 **[Releases 页面](https://github.com/vincenzo000915-cmd/bizflow-xingba-releases/releases/latest)**

## 📖 文件说明

| 文件 | 说明 |
|---|---|
| `BizFlow-mac.zip` | Mac 安装包（Intel + M 系列。M 系列走 Rosetta） |
| `BizFlow-win-x64.zip` | Windows 10/11 64 位 |
| `BizFlow-Install-Mac.html` | Mac 安装说明（Rosetta / Gatekeeper 处理） |
| `BizFlow-Install-Windows.html` | Win 安装说明（SmartScreen / Defender 处理） |

## ⚠️ 第一次启动 — 系统会拦截，正常操作

| 平台 | 弹窗 | 操作 |
|---|---|---|
| Mac | 「无法打开来自未识别的开发者」 | 右键 BizFlow.app → 打开 |
| Mac M 系列 | 「需要安装 Rosetta」 | 点「安装」（30 秒） |
| Windows | SmartScreen 拦截 | 「更多信息 → 仍要运行」 |

这是因为没花苹果 $99/年 + 微软 $200+/年的代码签名证书。不影响功能。
