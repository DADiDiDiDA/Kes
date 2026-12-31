# 卡厄思梦境 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/Kes?label=release)](https://github.com/DADiDiDiDA/Kes/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/Kes?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Android%20(ADB)-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《卡厄思梦境》的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 仅在 MuMu 模拟器上测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **7 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **🎮 进入游戏** | 启动并进入游戏主界面，可在选项中跳过启动 | 是 | 是否需要启动游戏 |
| **📧 邮件奖励领取** | 一键领取邮箱内的全部奖励 | 是 | — |
| **☕喝咖啡** | 完成每日的咖啡互动 | 是 | — |
| **⚔️ 刷体力** | 按选项选择关卡类型与具体关卡并刷取体力 | 是 | 选择刷什么类型关卡、对应具体关卡 |
| **📜 政策审阅** | 完成政策审阅并领取周期奖励 | 是 | — |
| **📋 领取日常奖励** | 领取日常任务奖励与每周积分奖励 | 是 | — |
| **🎫 领取补给奖励** | 领取补给界面中的可领取奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 🎮 进入游戏 | 是否需要启动游戏 | 🚀 启动游戏 / ⏭️ 跳过启动 | 🚀 启动游戏 |
| ⚔️ 刷体力 | 选择刷什么类型关卡 | 🌱 成长 / ⚔️ 主战员 / 🛡️ 副战员 / 💎 潜能 / 📿 记忆碎片 | 🌱 成长 |
| ⚔️ 刷体力 | └ 选择成长关卡（选「成长」后出现） | 🪙 单元币 / ⚔️ 主战员升级材料 / 🛡️ 辅战员升级材料 | 🪙 单元币 |
| ⚔️ 刷体力 | └ 选择主战员关卡（选「主战员」后出现） | ⚔️ 前锋 / 🛡️ 守卫 / 🏹 游侠 / 🐾 猎人 / 🔮 奥义师 / 🎯 操控师 | ⚔️ 前锋 |
| ⚔️ 刷体力 | └ 选择副战员关卡（选「副战员」后出现） | 同「选择主战员关卡」（六类战员） | ⚔️ 前锋 |
| ⚔️ 刷体力 | └ 选择潜能关卡（选「潜能」后出现） | 🔥 热情 / ⚖️ 秩序 / 🧬 本能 / 🌌 虚无 / ⚔️ 正义 | 🔥 热情 |
| ⚔️ 刷体力 | └ 选择记忆碎片关卡（选「记忆碎片」后出现） | 🌿 进化与荆棘 / 🎵 序曲与梦境 / 👑 欲望与主宰 / 🔥 焰与宝珠 / 📍 地位与行踪 / 🏅 光荣与权威 / ♻️ 循环与命运 / 💎 贪婪与执着 / 🐞 金龟子与约定 / 🦴 遗骸与工具 | 🌿 进化与荆棘 |

**关卡类型说明**：

- 🌱 **成长**：单元币 / 主战员 / 辅战员升级材料
- ⚔️ **主战员** / 🛡️ **副战员**：对应战员的晋级材料
- 💎 **潜能**：潜能材料
- 📿 **记忆碎片**：记忆碎片材料

## 使用前准备

- **控制器**：安卓端（ADB），`display_short_side: 720`
- **模拟器**：MuMu 模拟器，分辨率建议 **1920 × 1080**

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/Kes/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `Kes-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
