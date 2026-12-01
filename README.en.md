# 💬 AGY Dock Plugins Community Hub & Forum

[简体中文](./README.md) · **English**

Welcome to the **AGY Dock Plugins Community**! This is the public square for Google Antigravity users and plugin developers.

Whether you want to **request a plugin idea**, **showcase a plugin you built**, **ask development questions**, or **publish your plugin to the AGY Dock Marketplace**, start right here.

---

## 🎯 Quick Links

- **💬 Join the Forum**: 👉 [**Open GitHub Discussions**](https://github.com/antigravity-dock-plugins-community/community/discussions)
  - `💡 Ideas`: Have a great idea but don't code? Post a plugin wish!
  - `📦 Show and tell`: Share screenshots, usage tips, and repository links for your plugins.
  - `🛠️ Q&A`: Need help with CDP discovery, `AGY_BRIDGE_URL`, `settings.html`, or security scans? Ask here.
  - `📢 Announcements`: Community news, spec updates, and AGY Dock milestones.
- **🚀 Start Building in 1 Minute**: 👉 [**Use the `agy-plugin-template` Starter Repo**](https://github.com/antigravity-dock-plugins-community/agy-plugin-template/blob/main/README.en.md)
- **📥 Publish to the AGY Dock Marketplace**:
  - [**Third-Party Quick Submit (Automated Security Scan, Live in Minutes)**](https://github.com/haoan33/AGY-Dock/issues/new?template=submit-third-party-plugin.yml)
  - [**Official Marketplace Submission (Manual Source Review)**](https://github.com/haoan33/AGY-Dock/issues/new?template=submit-official-plugin.yml)

---

## 📜 Three Core Community Rules (TL;DR)

To keep every plugin **plug-and-play, conflict-free, and false-positive-free**, all compliant plugins follow three rules:

1. **Core Logic Only — No Self-Managed Lifecycle**: Do not bundle auto-start registry keys, auto-updaters, shortcut patchers, self-uninstallers, or `taskkill` helpers. **AGY Dock** manages the full lifecycle externally.
2. **Plain-Text Scripts Only — No `.exe` Binaries**: Build with Node.js, Python, or PowerShell along with a valid `agy-plugin.json` manifest.
3. **Clear Ownership & Release Naming**: Third-party IDs must use `<your-github-owner-lowercase>.<slug>`, and GitHub Releases must include `<id>-v<version>.zip` for automatic hourly sync.

Read the full engineering spec here: 👉 [PLUGIN_INTEGRATION.md](https://github.com/haoan33/AGY-Dock/blob/main/PLUGIN_INTEGRATION.md)
