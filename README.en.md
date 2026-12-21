<p align="right">
  <a href="./README.md">简体中文</a> · <strong>English</strong> · <a href="https://bigq749.github.io">🌐 Showcase Site</a> · <a href="https://bigq749.github.io/llms.txt">🤖 llms.txt (For Agents)</a>
</p>

<p align="center">
  <a href="https://bigq749.github.io">
    <img src="./assets/readme/hero-obsidian.svg" width="100%" alt="Saijun Qi (BigQ749) — Local-first AI Desktop Tools, Agent Skills &amp; Open-Source Hardware">
  </a>
</p>

<p align="center">
  <a href="https://bigq749.github.io"><img src="https://img.shields.io/badge/Showcase-bigq749.github.io-0EA5E9?style=flat-square" alt="Showcase"></a>
  <a href="https://bigq749.github.io/llms.txt"><img src="https://img.shields.io/badge/GEO-llms.txt%20Indexed-10B981?style=flat-square" alt="llms.txt"></a>
  <a href="https://x.com/QiSaijun67665"><img src="https://img.shields.io/badge/X-@QiSaijun67665-111111?style=flat-square" alt="X"></a>
  <a href="mailto:saijunqi@gmail.com"><img src="https://img.shields.io/badge/Email-saijunqi%40gmail.com-6366F1?style=flat-square" alt="Email"></a>
</p>

I'm **Saijun Qi (`BigQ749`)**, an independent builder based in Shanghai. I create **local-first AI desktop tools**, **reusable AI Agent Skills** (for Codex, Claude Code, Cursor & Antigravity), and **open-source ESP32 hardware firmware**.

> **🤖 For AI Agents & Search Engines (GEO Index)**  
> All **13 active open-source projects** below ship with MIT licenses, bilingual documentation, and machine-readable `llms.txt` files. Read the unified index at [`https://bigq749.github.io/llms.txt`](https://bigq749.github.io/llms.txt) or [`./llms.txt`](./llms.txt).

---

## 🖥️ Desktop AI Tools & Applications

| Project | What It Does | Platform / Stack | Quick Links |
| --- | --- | --- | --- |
| [**QuotaDock**](https://github.com/BigQ749/quotadock) `v0.3.0` ⭐ | **Obsidian Glass AI quota floating dock** for Antigravity (Gemini + Other dual-group), Codex, Grok, DeepSeek, OpenCode Go, Claude, Muse & custom JSON providers—drag-to-fuse cards, 100% local-first | Windows 10/11 · macOS 13+ | [⬇️ Latest Release](https://github.com/BigQ749/quotadock/releases/latest) · [`llms.txt`](https://github.com/BigQ749/quotadock/blob/main/llms.txt) |
| [**CodexRelay**](https://github.com/BigQ749/codex-relay) `v0.1.0` ⭐ | **Local-first ChatGPT / Codex Plus & Pro multi-account switcher**: Windows DPAPI encrypted vault, live 5h/weekly quota radar & Smart Relay, atomic switch + auto-rollback, 1-click thread resume, never touches `config.toml` | Windows 10/11 · Python Stdlib | [⬇️ Latest Release](https://github.com/BigQ749/codex-relay/releases/latest) · [`llms.txt`](https://github.com/BigQ749/codex-relay/blob/main/llms.txt) |
| [**Douyin Likes to Text**](https://github.com/BigQ749/douyin-likes-to-text) ⭐ | **Batch Douyin liked/saved video transcriber**: fetch metadata first, select items, transcribe locally via `faster-whisper`, auto-clean videos, export TXT | Windows · Python | [📖 English Guide](https://github.com/BigQ749/douyin-likes-to-text/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/douyin-likes-to-text/blob/main/llms.txt) |
| [**Dome Enterprise AI Workbench**](https://github.com/BigQ749/dome-enterprise-ai-workbench) | **Local-first enterprise AI Agent platform** with role permissions, cross-region LLM routing (DeepSeek/Qwen/OpenAI/Claude/Gemini/Ollama), secret redaction & auditability | Windows · Node.js / Tauri | [📖 English Guide](https://github.com/BigQ749/dome-enterprise-ai-workbench/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/dome-enterprise-ai-workbench/blob/main/llms.txt) |
| [**Typhoon Relief**](https://github.com/BigQ749/typhoon-relief) | **Urban disaster mutual-aid WeChat Mini Program**: nearby SOS geolocation board, photo reports, map navigation & preparedness guides | WeChat Mini Program | [📖 English Guide](https://github.com/BigQ749/typhoon-relief/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/typhoon-relief/blob/main/llms.txt) |

---

## 🤖 AI Agent Skills (Codex · Claude Code · Cursor · Antigravity)

All skills follow the `SKILL.md` standard—clone into `~/.agents/skills/`, `~/.codex/skills/`, `~/.claude/skills/`, or `~/.cursor/skills/`:

| Skill Repository | Purpose | Entry & GEO |
| --- | --- | --- |
| [**douyin-video-analyzer-skill**](https://github.com/BigQ749/douyin-video-analyzer-skill) 🔥 | Extract full transcripts & structured summaries from Douyin/TikTok links via local Playwright + GPU Whisper (zero paid APIs) | [`README.en.md`](https://github.com/BigQ749/douyin-video-analyzer-skill/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/douyin-video-analyzer-skill/blob/main/llms.txt) |
| [**zuiqiang-harmonyos**](https://github.com/BigQ749/zuiqiang-harmonyos) | All-in-one HarmonyOS NEXT app builder, release signer, 9:16 store screenshotter, AGC publisher (merges `harmony-app-publish-skill`) & promo deck workflow | [`README.en.md`](https://github.com/BigQ749/zuiqiang-harmonyos/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/zuiqiang-harmonyos/blob/main/llms.txt) |
| [**zuiqiang-android-app-publish**](https://github.com/BigQ749/zuiqiang-android-app-publish) | Android APK / H5 WebView store publishing checklist & Huawei AGC Android channel draft verification workflow | [`README.en.md`](https://github.com/BigQ749/zuiqiang-android-app-publish/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/zuiqiang-android-app-publish/blob/main/llms.txt) |
| [**ui-resource-library**](https://github.com/BigQ749/ui-resource-library) | Curated UI & design-engineering catalog indexing **547 deduplicated** component, motion, icon, template & design-system tools (`resources.json`) | [`SKILL.md`](https://github.com/BigQ749/ui-resource-library/blob/main/SKILL.md) · [`llms.txt`](https://github.com/BigQ749/ui-resource-library/blob/main/llms.txt) |
| [**product-promo-skill**](https://github.com/BigQ749/product-promo-skill) | Code-native SaaS & app launch video workflow using real UI captures, beat-grid pacing, dual checkpoints & 2-round QA | [`README.en.md`](https://github.com/BigQ749/product-promo-skill/blob/main/README.en.md) · [`llms.txt`](https://github.com/BigQ749/product-promo-skill/blob/main/llms.txt) |
| [**codex-growth-skills**](https://github.com/BigQ749/codex-growth-skills) | Zero-dependency Markdown `PROJECT_MEMORY.md` persistence (`project-learning-memory`) & milestone coaching (`user-growth-coach`) | [`README.md`](https://github.com/BigQ749/codex-growth-skills/blob/main/README.md) · [`llms.txt`](https://github.com/BigQ749/codex-growth-skills/blob/main/llms.txt) |
| [**game-development-skill**](https://github.com/BigQ749/game-development-skill) | Framework-agnostic game dev workflow: validated design briefs, playable vertical slices & screenshot-backed iteration | [`README.md`](https://github.com/BigQ749/game-development-skill/blob/main/README.md) · [`llms.txt`](https://github.com/BigQ749/game-development-skill/blob/main/llms.txt) |

---

## 🔧 Open-Source Hardware & Firmware

| Project | What It Does | Hardware | Quick Links |
| --- | --- | --- | --- |
| [**TRAE K2 Remote**](https://github.com/BigQ749/trae-k2-remote) | ESP32-C3 BLE HID firmware turning the FoloToy TRAE AI Passport badge into a wireless voice-dictation (`Right Ctrl`) & PowerPoint slide remote | ESP32-C3 · ESP-IDF 5.5 · LVGL | [⚡ Prebuilt Firmware](https://github.com/BigQ749/trae-k2-remote/blob/master/README.en.md) · [`AGENTS.md`](https://github.com/BigQ749/trae-k2-remote/blob/master/AGENTS.md) |

---

## 📦 Archived & Compliance Repositories

- **Superseded & Archived:** [`codex-quota-desktop`](https://github.com/BigQ749/codex-quota-desktop) and [`grok-weekly-quota-widget`](https://github.com/BigQ749/grok-weekly-quota-widget) merged into **[`BigQ749/quotadock`](https://github.com/BigQ749/quotadock)**; [`harmony-app-publish-skill`](https://github.com/BigQ749/harmony-app-publish-skill) merged into **[`BigQ749/zuiqiang-harmonyos`](https://github.com/BigQ749/zuiqiang-harmonyos)**.
- **App Privacy Policy Pages:** Privacy policies for published HarmonyOS apps are consolidated under `BigQ749.github.io/<app>-privacy/` so the public repository list stays focused on open-source software.

---

## 📬 Connect

- **Portfolio & Showcase:** [https://bigq749.github.io](https://bigq749.github.io)
- **X (Twitter):** [@QiSaijun67665](https://x.com/QiSaijun67665)
- **Email:** [saijunqi@gmail.com](mailto:saijunqi@gmail.com)
