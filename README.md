# 💬 AGY Dock 插件社区论坛与交流中心

**简体中文** · [English](./README.en.md)

欢迎来到 **AGY Dock 插件社区**！这里是所有 Antigravity 插件用户与开发者的公共广场。

无论你是想**发帖许愿新功能**、**分享自己写的插件**、**解决开发对接问题**，还是**把插件投稿上架到 AGY Dock 软件市场**，都可以从这里出发。

---

## 🎯 快速入口

- **💬 进入讨论区发帖**：👉 [**打开 Discussions 论坛**](https://github.com/antigravity-dock-plugins-community/community/discussions)
  - `💡 创意许愿`：有好点子但不会写代码？发帖说说你想要什么插件！
  - `📦 插件自荐`：晒出你写的插件效果截图、玩法介绍和仓库链接。
  - `🛠️ 开发求助`：对接 CDP 调试口、桥接接口、安全扫描遇到卡点？来这里问。
  - `📢 社区公告`：了解社区活动、规范更新与大管家新能力。
- **🚀 1 分钟开始开发规范插件**：👉 [**使用 `agy-plugin-template` 模板仓库**](https://github.com/antigravity-dock-plugins-community/agy-plugin-template)
- **📥 投稿进 AGY Dock 内置市场**：
  - [**快捷上架第三方市场（自动安全筛查，几分钟内生效）**](https://github.com/haoan33/AGY-Dock/issues/new?template=submit-third-party-plugin.yml)
  - [**申请官方认证市场（人工审阅源码）**](https://github.com/haoan33/AGY-Dock/issues/new?template=submit-official-plugin.yml)

---

## 📜 社区开发三大原则（简明版）

为了保证所有插件都能在用户的电脑上**即装即用、不打架、零杀软误报**，所有规范插件都遵循以下约定：

1. **只写核心功能，不带私货生命周期**：不要在插件里写自启注册表、定时更新器、修改桌面快捷方式、内置卸载删目录或 `taskkill` 强杀进程；这些全部由外部大管家 **AGY Dock** 统一托管。
2. **纯明文脚本，拒绝 `.exe` 黑盒**：使用 Node.js、Python 或 PowerShell 编写，带上一份标准 `agy-plugin.json` 说明书。
3. **归属清晰，发布规范**：第三方插件 ID 统一使用 `<你的github用户名小写>.<插件名>`，在 GitHub Release 上传 `<id>-v<版本号>.zip` 安装包即可自动同步更新。

详细工程规范请阅读主仓库文档：👉 [PLUGIN_INTEGRATION.md](https://github.com/haoan33/AGY-Dock/blob/main/PLUGIN_INTEGRATION.md)
