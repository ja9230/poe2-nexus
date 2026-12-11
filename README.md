# PoE2 Nexus

Path of Exile 2 工具箱：喺 AI 聊天程式用中文或英文問，Nexus 幫你查價錢、機制、寶石、底材，睇 build、計洗裝機率，同埋睇而家邊個昇華最熱門。
A Path of Exile 2 toolbox for AI chat apps: ask in Chinese or English about prices, mechanics, gems and base items, check builds, work out crafting odds, and see which ascendancies are popular right now.

| AI | 點用 / How |
|---|---|
| Claude Desktop, ChatGPT desktop / Codex, Claude Code, Cursor, VS Code, Gemini CLI, Antigravity, Grok Build, LM Studio | 安裝時自動接駁，直接問 / connected by the installer, just ask |
| Gemini, Grok, ChatGPT web, any other AI | Dashboard「複製畀 AI」掣，貼去對話框 / Dashboard "Copy for AI" button, paste into the chat |

## 安裝 / Install

1. 先裝 Path of Building Community (PoE2)，同一個 AI 程式（建議 Claude Desktop，免費版都得）。
   Install Path of Building Community (PoE2) and an AI app (Claude Desktop recommended; the free plan works).
   PoB2 要更新到 v0.25.0，計 build 先用得。
   PoB2 must be v0.25.0 for build calculations.
2. 喺右邊 **Releases** 下載最新 `PoE2-Nexus-<版本>.zip`，然後解壓。
   Download the latest `PoE2-Nexus-<version>.zip` from **Releases** and unzip it.
3. Double-click `安裝 Install.cmd`，跟住畫面做。
   Double-click `安裝 Install.cmd` and follow the prompts.
4. 完全關閉 AI 程式再開，然後問：「用 poe2-nexus 查 Divine Orb 幾錢」。
   Fully quit and reopen the AI app, then ask: "Use poe2-nexus: how much is a Divine Orb?"

詳細說明喺 zip 入面嘅 `Guide.html`，或者喺開始選單揀「PoE2 Nexus - Guide」。
The full guide is `Guide.html` in the zip, or Start menu → "PoE2 Nexus - Guide".

## 更新 / Updates

已安裝嘅 Nexus 每日讀一次呢個 repo 嘅 `releases.json`。有新版本就會彈視窗通知；喺 Releases 下載新 zip，再行一次 `安裝 Install.cmd` 就更新到，價錢記錄會保留。
Installed copies read `releases.json` from this repository once a day and show a message when a new version is out. Download the new zip from Releases and run `安裝 Install.cmd` again; your price history is kept.

## 授權 / License

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain).
GPL-3.0-only. See `LICENSE` and `NOTICE.md` in the release zip.
Fan-made tool; not affiliated with or endorsed by Grinding Gear Games.
玩家自製工具，同 Grinding Gear Games 冇關係。
