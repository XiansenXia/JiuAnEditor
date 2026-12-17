<div align="center">

# 久安编辑器

**专注 GG 脚本与轻量代码编辑的 Android 编辑器**

![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3ddc84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Kotlin%20%7C%20C%20%7C%20Java-7f52ff)
![Version](https://img.shields.io/badge/Version-0.5.112--cpp-blue)
![License](https://img.shields.io/badge/License-Proprietary-red)

**闭源软件 · 本仓库仅用于发布版本、更新说明与问题反馈，不包含源代码**

[下载最新版 APK](https://auth.mishiyo.xyz/editor/latest.apk) · [更新日志](CHANGELOG.md) · [问题反馈](https://github.com/XiansenXia/JiuAnEditor/issues)

</div>

---

## 项目简介

久安编辑器是一款面向 Android 的轻量代码编辑器，主打 GG 脚本开发与代码编辑场景。支持 gglua / Python / Java / C / C++ 语法高亮与多标签编辑，内置 clang 可在手机上编译运行 C/C++ 工程，并提供悬浮窗、内存搜索修改面板、主题设置、在线更新与云盘同步等功能。

> 本编辑器为闭源软件，仓库不提供源码下载，也不接受源码相关 Pull Request。

## 主要特性

- **多语言编辑**：gglua / Python / Java / C / C++ 语法高亮，标签页切换与代码自动缩进
- **C/C++ 工程编译**：内置 clang 工具链，支持在手机上编译、运行与导出 C/C++ 工程
- **GG 脚本工具**：gglua API 补全、悬浮球与悬浮面板、脚本运行与终端输出
- **内存搜索修改**：精确搜索 / 模糊搜索 / 精炼 / 批量修改，支持多种数值类型与保存列表
- **编辑体验**：行号、自动换行、符号栏、字号、主题、搜索、转到地址、进制转换等
- **在线更新**：应用内检查新版本并直接下载安装
- **云盘同步**：支持云端同步文件（以应用内实际功能为准）
- **Bug 反馈**：关于软件内可直接提交 Bug，配套 Bug箱 页面可查看

## 使用的语言与技术栈

| 语言 / 技术 | 用途 |
| --- | --- |
| **Kotlin** | 应用主体：Jetpack Compose (Material 3) 界面、编辑器逻辑、悬浮窗与内存面板、在线更新、网络与存储等 |
| **C** | 内存扫描守护进程，通过 Android NDK clang 编译为 arm64-v8a 原生可执行文件 |
| **Java** | 少量 Android 系统交互与兼容代码 |
| **JavaScript** | 云端服务：Cloudflare Workers（版本分发、Bug 反馈接收、Bug箱 网页） |
| **GG Lua / Python / Java / C / C++** | 编辑器所支持编写与高亮的脚本 / 代码语言 |

其他技术：Android SDK 34、NDK (clang)、Gradle、Android Compose、TextMate 语法引擎、Cloudflare Workers + KV / R2。

## 下载与安装

- **最新版本**：`0.5.112-cpp`（versionCode 147）
- **安装包大小**：86,067,369 字节（约 82.1 MB）
- **SHA-256**：`50B4BC611B38396859834427F7B776075FA2B54CF1B68ED28BF229030CDB4F4B`
- **系统要求**：Android 7.0 (API 24) 及以上
- **官方下载地址**：<https://auth.mishiyo.xyz/editor/latest.apk>

安装步骤：

1. 下载最新 APK 安装包；
2. 如系统提示，请允许「安装未知应用」；
3. 安装完成后打开即可使用。

> 也可以在应用内打开「关于软件 → 检查更新」获取最新版本。

## 更新日志

当前版本 **0.5.112-cpp** 主要更新：

- 新增：齿轮设置菜单液态展开 / 收回效果，文件夹、编辑笔、工具笔、运行菜单统一为同一液态弹出效果
- 新增：关于软件加入 Bug 提交，支持脏话自动拦截；配套 Bug箱 网页可随时查看反馈
- 新增：搜索列表 / 保存列表点击值直接弹出改值窗；保存列表两行显示备注与「当前值 (原值)」
- 新增：所有输入框打开默认全选已有内容；改值「另存为」默认勾选，备注未改不写入保存列表，修改备注后正确回显
- 优化：模糊搜索放开结果数量限制、搜索进度弹窗、移除确认菜单与多种数值格式
- 修复：精确搜索按类型宽度匹配、备注保存后区域显示丢失、齿轮菜单直角底色等问题

完整记录见 [CHANGELOG.md](CHANGELOG.md)。

## 常见问题

**为什么仓库里没有源码？**  
久安编辑器是闭源软件，本仓库只用于发布安装包、更新说明和收集 Bug 反馈。

**怎么提交 Bug 或建议？**  
可以在 GitHub [Issues](https://github.com/XiansenXia/JiuAnEditor/issues) 提交，也可以在应用内「关于软件 → Bug提交」直接反馈。

**如何更新？**  
应用启动时会自动检查更新，也可在「关于软件」中点击「检查更新」手动检查。

## 免责声明

- 本软件仅供学习交流与合法脚本 / 代码开发使用，请勿用于任何违反法律法规或侵犯他人权益的用途。
- 使用本软件产生的一切后果由使用者自行承担。
- 本软件为闭源软件，仓库仅存放文档和发布信息，不提供源代码。

## 许可协议

Copyright © 2026 XiansenXia. All Rights Reserved.  
本项目为闭源专有软件，具体条款见 [LICENSE](LICENSE)。
