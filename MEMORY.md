---
name: scratchpad-overview
description: ScratchPad（临时文本托盘）— macOS 临时文本托盘，TextTray fork，项目记录
metadata:
  node_type: memory
  type: project
---

# ScratchPad（临时文本托盘）— 项目记录

## 基本信息
- **仓库**：https://github.com/LeonAhh/ScratchPad （public，MIT）
- **来源**：fork 自 https://github.com/Jingyuan-Zheng/TextTray ，基于 v1.0.0 修改
- **形态**：macOS 原生 AppKit 单文件应用，无 Xcode 工程、无第三方依赖
- **Bundle ID**：`local.scratchpad`；最低 macOS 13
- **代码**：`Sources/ScratchPad/main.swift`（约 2000 行）、`scripts/build.sh`、`Info.plist`、`Resources/ScratchPad.icns`
- **构建**：`./scripts/build.sh`（swiftc -O → ad-hoc codesign → ditto 打 zip；产物 `build/ScratchPad.app`、`releases/ScratchPad.zip`），2026-12-27 本机实测通过
- **当前版本**：1.0.1（CFBundleVersion 2）；GitHub 有 v1.0、v1.0.1 Release

## 相对上游的改动
- 移除 AI 智能辅助和系统翻译（FoundationModels / NaturalLanguage / Translation）
- 新增窗口大小和位置持久化（UserDefaults key `windowFrame`）
- 更名 ScratchPad / 临时文本托盘，换图标

## 进度
- 2026-12-27：
  - 「关于」面板换成系统原生 `NSApp.orderFrontStandardAboutPanel`（credits 含作者、GitHub 仓库、基于 Text Tray、MIT 许可链接，中英双语）
  - README 加了截图 `docs/images/overview.png` 和「从快捷指令启动」一节（`open -n` 与 `--stdin` 用法）
  - 本地 git 加了 `upstream` 远程（push 设为 no_push），已 fetch tags
  - 已提交并发布 v1.0.1：commit `38f6e97`（改动）、`eeabb35`（发版），tag `v1.0.1`，Release 附件 `ScratchPad.zip`

## 上游动态
- 上游 2026-09-29/30 发布 v1.1.0（3 个 commit）：改进原生 About 面板（已借鉴）、多语言翻译（不需要，正是本 fork 删掉的 AI 部分）、发版（多一个 dmg）
- 查上游更新：`git fetch upstream --tags` 后看 `git log upstream/main`；目录改过名（Sources/TextTray → Sources/ScratchPad），不能直接 merge，只能看 diff 手动挑

## 待办 / 可选项
- 暂无进行中事项
- 可选：build.sh 里加 hdiutil 自动出 DMG
- 可选：多截几张功能图（处理菜单、统计栏等）放 README
- 已知留意点：仅 ad-hoc 签名无公证（他人首次打开需右键「打开」）；另存对话框走 osascript 的 choose file name（默认位置桌面）；Bundle ID 通用；启动默认读剪贴板无开关
