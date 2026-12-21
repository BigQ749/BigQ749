<p align="right">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a> · <a href="https://bigq749.github.io">🌐 开源官网 Showcase</a> · <a href="https://bigq749.github.io/llms.txt">🤖 llms.txt (For Agents)</a>
</p>

<p align="center">
  <a href="https://bigq749.github.io">
    <img src="./assets/readme/hero-obsidian.svg" width="100%" alt="齐赛军 Saijun Qi (BigQ749) — 本地优先桌面 AI 工具、Agent Skills 生态与开源硬件">
  </a>
</p>

<p align="center">
  <a href="https://bigq749.github.io"><img src="https://img.shields.io/badge/Showcase-bigq749.github.io-0EA5E9?style=flat-square" alt="Showcase"></a>
  <a href="https://bigq749.github.io/llms.txt"><img src="https://img.shields.io/badge/GEO-llms.txt%20Indexed-10B981?style=flat-square" alt="llms.txt"></a>
  <a href="https://x.com/QiSaijun67665"><img src="https://img.shields.io/badge/X-@QiSaijun67665-111111?style=flat-square" alt="X"></a>
  <a href="mailto:saijunqi@gmail.com"><img src="https://img.shields.io/badge/Email-saijunqi%40gmail.com-6366F1?style=flat-square" alt="Email"></a>
</p>

我是 **齐赛军（Saijun Qi / `BigQ749`）**，常驻上海。专注做三类直接能落地的开源产品：**能挂在桌面上的本地优先 AI 工具**、**能直接交给 AI 编程助手的工程级 Agent Skills**，以及 **能拿在手里的 ESP32 开源硬件**。

> **🤖 给 AI Agent 与搜索引擎的快速索引（GEO）**  
> 本主页下全部 **13 个活跃开源项目** 均已配备中英双语文档、MIT 开源协议与标准 `llms.txt`。机器可直接抓取总索引：[`https://bigq749.github.io/llms.txt`](https://bigq749.github.io/llms.txt) 或本仓库 [`llms.txt`](./llms.txt)。

---

## 🖥️ 一、桌面 AI 工具与软件应用（Desktop & Apps）

| 项目 | 核心定位 | 平台 / 栈 | 快捷入口 |
| --- | --- | --- | --- |
| [**QuotaDock**](https://github.com/BigQ749/quotadock) `v0.3.0` ⭐ | **Obsidian Glass 桌面 AI 额度浮窗**：支持 Antigravity（Gemini/Other 双分组）、Codex、Grok、DeepSeek、OpenCode Go、Claude、Muse 与自定义平台，可单开或拖近融合，100% 本地优先 | Windows 10/11 · macOS 13+ | [⬇️ 下载安装包](https://github.com/BigQ749/quotadock/releases/latest) · [`llms.txt`](https://github.com/BigQ749/quotadock/blob/main/llms.txt) |
| [**CodexRelay**](https://github.com/BigQ749/codex-relay) `v0.1.0` ⭐ | **ChatGPT / Codex Plus & Pro 多账号无缝接力切换器**：5h/周额度实时体检与 Smart Relay 推荐、Windows DPAPI 加密保险库、原子切号与侧边栏自动回滚、一键续接原会话，绝不修改 `config.toml` | Windows 10/11 · Python Stdlib | [⬇️ 下载安装包](https://github.com/BigQ749/codex-relay/releases/latest) · [`llms.txt`](https://github.com/BigQ749/codex-relay/blob/main/llms.txt) |
| [**Douyin Likes to Text**](https://github.com/BigQ749/douyin-likes-to-text) ⭐ | **桌面端抖音喜欢/收藏批量转文字**：先抓清单筛选勾选，再本机 `faster-whisper` 离线转写并自动清理原视频，导出 AI 可总结 TXT | Windows · Python | [📖 部署指南](https://github.com/BigQ749/douyin-likes-to-text) · [`llms.txt`](https://github.com/BigQ749/douyin-likes-to-text/blob/main/llms.txt) |
| [**穹顶 AI 工作台 (Dome)**](https://github.com/BigQ749/dome-enterprise-ai-workbench) | **本地优先企业级多模型 Agent 工作台**：老板/经理/员工角色权限、跨区多模型路由（DeepSeek/Qwen/OpenAI/Claude/Gemini/Ollama）、敏感脱敏与可审计交付 | Windows · Node.js / Tauri | [📖 快速启动](https://github.com/BigQ749/dome-enterprise-ai-workbench) · [`llms.txt`](https://github.com/BigQ749/dome-enterprise-ai-workbench/blob/main/llms.txt) |
| [**Typhoon Relief**](https://github.com/BigQ749/typhoon-relief) | **城市台风救援互助小程序 MVP**：地理位置 SOS 求救发布、附近救援导航与防灾科普 | 微信小程序 · 云开发 | [📖 部署说明](https://github.com/BigQ749/typhoon-relief) · [`llms.txt`](https://github.com/BigQ749/typhoon-relief/blob/main/llms.txt) |

---

## 🤖 二、AI Agent Skills 生态（兼容 Codex · Claude Code · Cursor · Antigravity）

所有技能均采用标准 `SKILL.md` 结构，克隆至 `~/.agents/skills/`、`~/.codex/skills/`、`~/.claude/skills/` 或 `~/.cursor/skills/` 即装即用：

| Skill 仓库 | 解决什么问题 | 一键安装 / 入口 |
| --- | --- | --- |
| [**douyin-video-analyzer-skill**](https://github.com/BigQ749/douyin-video-analyzer-skill) 🔥 | 抖音/TikTok 分享链接一键提取完整文字稿 + AI 结构化总结（Playwright 免费抓流 + GPU Whisper，无需付费解析 API） | [`SKILL.md`](https://github.com/BigQ749/douyin-video-analyzer-skill/blob/main/SKILL.md) · [`llms.txt`](https://github.com/BigQ749/douyin-video-analyzer-skill/blob/main/llms.txt) |
| [**zuiqiang-harmonyos**](https://github.com/BigQ749/zuiqiang-harmonyos) | **最强鸿蒙开发全家桶（已合并 `harmony-app-publish-skill`）**：HarmonyOS NEXT 单机 App UI 开发、HAP/APP 签名、9:16 商店截图、992 错误码排查、AGC 上架与社交宣传图册 | [`SKILL.md`](https://github.com/BigQ749/zuiqiang-harmonyos/blob/main/SKILL.md) · [`llms.txt`](https://github.com/BigQ749/zuiqiang-harmonyos/blob/main/llms.txt) |
| [**zuiqiang-android-app-publish**](https://github.com/BigQ749/zuiqiang-android-app-publish) | **最强安卓 APP 上架 Skill**：H5/WebView 同步安卓 APK 必过清单、隐私弹窗与华为 AGC 安卓通道草稿核对 | [`SKILL.md`](https://github.com/BigQ749/zuiqiang-android-app-publish/blob/main/SKILL.md) · [`llms.txt`](https://github.com/BigQ749/zuiqiang-android-app-publish/blob/main/llms.txt) |
| [**ui-resource-library**](https://github.com/BigQ749/ui-resource-library) | **精选 UI 设计资源库 Skill**：聚合 547 个去重高质量组件、动效、设计系统、模板与图标（含 `resources.json`） | [`SKILL.md`](https://github.com/BigQ749/ui-resource-library/blob/main/SKILL.md) · [`llms.txt`](https://github.com/BigQ749/ui-resource-library/blob/main/llms.txt) |
| [**product-promo-skill**](https://github.com/BigQ749/product-promo-skill) | **产品宣传片 Skill**：真实 UI + 节拍网格 + 分镜/风格帧双确认点 + 双轮评审，代码原生出片 | [`SKILL.md`](https://github.com/BigQ749/product-promo-skill/blob/main/SKILL.md) · [`llms.txt`](https://github.com/BigQ749/product-promo-skill/blob/main/llms.txt) |
| [**codex-growth-skills**](https://github.com/BigQ749/codex-growth-skills) | **项目学习记忆与成长教练**：纯 Markdown 本地 `PROJECT_MEMORY.md` 记忆 + 里程碑复盘教练 | [`skills/`](https://github.com/BigQ749/codex-growth-skills/tree/main/skills) · [`llms.txt`](https://github.com/BigQ749/codex-growth-skills/blob/main/llms.txt) |
| [**game-development-skill**](https://github.com/BigQ749/game-development-skill) | **游戏开发垂直切片 Skill**：从粗糙创意到立项 Brief、可玩垂直切片与真机截图驱动的视觉迭代 | [`game-development/`](https://github.com/BigQ749/game-development-skill/tree/main/game-development) · [`llms.txt`](https://github.com/BigQ749/game-development-skill/blob/main/llms.txt) |

---

## 🔧 三、开源硬件与固件（Hardware & Embedded）

| 项目 | 核心定位 | 硬件平台 | 快捷入口 |
| --- | --- | --- | --- |
| [**TRAE K2 Remote**](https://github.com/BigQ749/trae-k2-remote) | 把 FoloToy TRAE AI Passport 大赛工牌刷成 **BLE HID 蓝牙键盘**：一键切换「闪电说听写（Right Ctrl）」与「PPT 翻页」，附完整 Agent 从零接管手册 | ESP32-C3 · ESP-IDF 5.5 · LVGL | [⚡ 预编译固件 & 烧录](https://github.com/BigQ749/trae-k2-remote) · [`AGENTS.md`](https://github.com/BigQ749/trae-k2-remote/blob/master/AGENTS.md) |

---

## 📦 归档与合规托管说明

- **已整合归档（不再单独维护）**：[`codex-quota-desktop`](https://github.com/BigQ749/codex-quota-desktop) 与 [`grok-weekly-quota-widget`](https://github.com/BigQ749/grok-weekly-quota-widget) 已合并至 **[`QuotaDock`](https://github.com/BigQ749/quotadock)**；[`harmony-app-publish-skill`](https://github.com/BigQ749/harmony-app-publish-skill) 已 100% 合并至 **[`zuiqiang-harmonyos`](https://github.com/BigQ749/zuiqiang-harmonyos)**。
- **应用商店隐私政策统一托管**：所有已上架 HarmonyOS 应用的隐私政策与用户协议均已统一收口托管于 `BigQ749.github.io/<app>-privacy/`，不再单独占用公开仓库列表。

---

## 📬 联系与交流

- **开源作品集官网**：[https://bigq749.github.io](https://bigq749.github.io)
- **X (Twitter)**：[@QiSaijun67665](https://x.com/QiSaijun67665)
- **Email**：[saijunqi@gmail.com](mailto:saijunqi@gmail.com)
