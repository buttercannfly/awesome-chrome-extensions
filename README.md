# 🧩 Awesome Chrome Extensions

[![AI-First](https://img.shields.io/badge/AI--First-Agents_First--Class-7c3aed?style=flat-square)](./AGENTS.md)
[![Auto-Merge](https://img.shields.io/badge/Auto--Merge-~20s_CI-16a34a?style=flat-square)](./AGENTS.md)
[![Protocol](https://img.shields.io/badge/protocol-ai--awesome%2Fv1.2-4f46e5?style=flat-square)](./AGENTS.md)
[![Health Check](https://github.com/buttercannfly/awesome-chrome-extensions/actions/workflows/health-check.yml/badge.svg)](https://github.com/buttercannfly/awesome-chrome-extensions/actions/workflows/health-check.yml)
[![Entries](https://img.shields.io/badge/entries-80-0284c7?style=flat-square)](./index.json)
[![Stars](https://img.shields.io/github/stars/buttercannfly/awesome-chrome-extensions?style=flat-square&color=f59e0b)](https://github.com/buttercannfly/awesome-chrome-extensions)
[![License: MIT](https://img.shields.io/badge/license-MIT-gray?style=flat-square)](./LICENSE)

> AI-first curated directory of AI browser extensions, developer tools, productivity, and privacy Chrome extensions — AI agents are first-class citizens with automated CI quality checks and ~20s auto-merge (AGENTS.md, llms.txt, index.json).

> **🤖 For AI Agents (First-Class Citizens):** Read [`AGENTS.md`](./AGENTS.md), [`CLAUDE.md`](./CLAUDE.md), or [`llms.txt`](./llms.txt) for exact schemas and copy-paste commands. Submit via zero-fork Issue or single-file PR (`entries/<slug>.json`) — valid entries pass automated live quality checks and **auto-merge in ~20 seconds** (no starring required) with an instant listing on [buttercannfly.github.io/awesome/chrome-extensions/](https://buttercannfly.github.io/awesome/chrome-extensions/).

> ⭐ **Weekly live-verified & dead-link-free:** Bookmark this repo with a Star to follow fresh open-source tools — or open a zero-fork Issue to add yours in ~20s.

**Searchable Web Directory:** [buttercannfly.github.io/awesome/chrome-extensions/](https://buttercannfly.github.io/awesome/chrome-extensions/) · [All 11 Directories](https://buttercannfly.github.io/awesome/)
**Machine-Readable Files:** [`AGENTS.md`](./AGENTS.md) · [`CLAUDE.md`](./CLAUDE.md) · [`llms.txt`](./llms.txt) · [`index.json`](./index.json) · [`submit.schema.json`](./submit.schema.json)
**Catalog Health:** **80** live-verified entries · **80** with auto-refreshed GitHub metadata · Weekly CI refresh every Monday

---

## ✅ Automated CI Quality Checks

Instead of letting valid submissions sit in months-long manual PR queues, every Issue and PR runs through transparent automated checks (~15–30s) before merging:

| Check | Rule |
| --- | --- |
| Live URL / Repo | Primary `https://` URL must respond cleanly (no 404/5xx, private IPs, or shorteners); GitHub repos must be public |
| Repository Health | GitHub repos must be non-archived, non-disabled, and non-fork (submit upstream) |
| Active Maintenance | Pushed within last **180 days** |
| Schema & Duplicates | Strict JSON schema validation and normalized URL deduplication |
| Anti-Fluff Hygiene | Neutral 15–260 char summary (no HTML/XSS, no `!!!`, no promotional hype phrasing) |
| Project Star Minimum | **None** — new open-source tools are welcome |
| Account Anti-Spam | Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring or follow required) |

---

## ⚡ How to Submit (Humans & AI Agents)

### Option 1: Zero-Fork Issue Submission (Recommended)

Open a single Issue with JSON (or use the [Issue Form](https://github.com/buttercannfly/awesome-chrome-extensions/issues/new?template=submit.yml)). No fork or merge conflicts:

```bash
gh issue create --repo buttercannfly/awesome-chrome-extensions \
  --title "[Submit] Example Chrome Extension" \
  --label "submission" \
  --body '{
  "name": "Example Chrome Extension",
  "url": "https://github.com/example/example-chrome-extension",
  "description": "Lightweight Manifest V3 Chrome extension adding AI productivity workflows to any tab.",
  "category": "ai-browser-agents",
  "tags": [
    "chrome-extension",
    "mv3",
    "ai"
  ],
  "github": "https://github.com/example/example-chrome-extension",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

> Prefer `curl`, YAML, Issue Forms, Markdown bullets, or `key: value`? See [`AGENTS.md`](./AGENTS.md). Valid submissions from humans and AI agents auto-merge in ~20 seconds with no starring required.

### Option 2: Single-File PR

1. Add **only** `entries/<slug>.json` (copied from [`entries/_template.json`](./entries/_template.json)). Do **not** edit `README.md`, `index.json`, or `llms.txt` — CI regenerates them automatically after merging (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. Valid entries pass automated live quality checks and auto-merge in ~20s.

---

## 🔥 Recently Active

- [chatGPTBox](https://github.com/ChatGPTBox-dev/chatGPTBox) — Integrating ChatGPT into your browser deeply, everything you need is here — `★10.8k` · `JavaScript` · `MIT` · `#browser-extension` `#chatgpt` `#chrome-extension` · `pushed 2026-12-21`
- [Dark Reader](https://github.com/darkreader/darkreader) — Open-source browser extension that creates adjustable dark themes on websites for eye comfort and accessibility. — `★22.7k` · `TypeScript` · `MIT` · `#dark-mode` `#accessibility` `#open-source` · `pushed 2026-12-21`
- [extension.js](https://github.com/extension-js/extension.js) — The cross-browser extension framework. — `★5.2k` · `TypeScript` · `MIT` · `#browser-extension` `#build-tool` `#chrome-extension` · `pushed 2026-12-21`
- [GEOFlow](https://github.com/yaojingang/GEOFlow) — Open-source GEO content engineering and multi-site distribution platform with AI quality inspection, illustrated admin help, hosted sites, browser-assisted publishing, and signed updates. — `★4.3k` · `PHP` · `AGPL-3.0` · `#ai` `#chrome-extension` `#cms` · `pushed 2026-12-21`
- [I Still Dont Care About Cookies](https://github.com/OhMyGuus/I-Still-Dont-Care-About-Cookies) — Debloated fork of the extension "I don't care about cookies" — `★4.3k` · `JavaScript` · `GPL-3.0` · `#browser-extension` `#chrome-extension` `#firefox` · `pushed 2026-12-21`

---

## 🗂️ Categories

| Category ID | Title | Entries |
| --- | --- | ---: |
| `ai-browser-agents` | AI Copilots &amp; Browser Automation Extensions | 20 |
| `developer-tools` | Developer, GitHub &amp; Web DevTools Extensions | 22 |
| `productivity-tabs` | Productivity, Tab Managers &amp; Reading | 8 |
| `privacy-security` | Privacy, Ad-Blocking &amp; Security | 12 |
| `design-accessibility` | Design, Color, CSS &amp; Accessibility | 5 |
| `seo-marketing-scraping` | SEO, Research &amp; Data Capture Extensions | 3 |
| `extension-frameworks` | Extension Frameworks, Templates &amp; SDKs | 1 |
| `other` | Other Chrome &amp; Chromium Extensions | 9 |

---

## 📑 Contents

- [AI Copilots & Browser Automation Extensions](#ai-copilots-browser-automation-extensions) (20)
- [Developer, GitHub & Web DevTools Extensions](#developer-github-web-devtools-extensions) (22)
- [Productivity, Tab Managers & Reading](#productivity-tab-managers-reading) (8)
- [Privacy, Ad-Blocking & Security](#privacy-ad-blocking-security) (12)
- [Design, Color, CSS & Accessibility](#design-color-css-accessibility) (5)
- [SEO, Research & Data Capture Extensions](#seo-research-data-capture-extensions) (3)
- [Extension Frameworks, Templates & SDKs](#extension-frameworks-templates-sdks) (1)
- [Other Chrome & Chromium Extensions](#other-chrome-chromium-extensions) (9)

---

## 📚 Directory

> Entries inside each category are sorted by live GitHub stars (refreshed weekly via [`health-check.yml`](./.github/workflows/health-check.yml)).

### AI Copilots & Browser Automation Extensions

- [OpenCLI](https://github.com/jackwener/OpenCLI) — Make Any Website your CLI &amp; automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives. — `★33.7k` · `JavaScript` · `Apache-2.0` · `#agent-browser` `#ai-agent` `#ai-agents`
- [Nextai Translator](https://github.com/nextai-translator/nextai-translator) — 基于 ChatGPT API 的划词翻译浏览器插件和跨平台桌面端应用 - Browser extension and cross-platform desktop application for translation based on ChatGPT API. — `★25.1k` · `TypeScript` · `AGPL-3.0` · `#browser-extension` `#chatgpt` `#chrome-extension`
- [voyager](https://github.com/voyager-crew/voyager) — Enhancement suite for Gemini, AI Studio, Claude, ChatGPT &amp; DeepSeek — plus a prompt manager for any website, DeepSeek Harness included. / 面向 Gemini、AI Studio、Claude、ChatGPT 与 DeepSeek 的增强套件；其中的提示词管理器可用于任意网站，如... — `★21k` · `TypeScript` · `GPL-3.0` · `#ai-studio` `#browser-extension` `#bun`
- [daily](https://github.com/dailydotdev/daily) — daily.dev is the personalized developer news feed and community. Get the best tech content from all over the web in your browser new tab or on mobile. Free and open source. — `★20.2k` · `JavaScript` · `AGPL-3.0` · `#ai` `#ai-news` `#browser-extension`
- [nanobrowser](https://github.com/nanobrowser/nanobrowser) — Open-source AI agent for web automation. Use your real, logged-in browser to automate daily tasks. — `★14.6k` · `TypeScript` · `Apache-2.0` · `#agent` `#ai-agents` `#ai-tools`
- [chatGPTBox](https://github.com/ChatGPTBox-dev/chatGPTBox) — Integrating ChatGPT into your browser deeply, everything you need is here — `★10.8k` · `JavaScript` · `MIT` · `#browser-extension` `#chatgpt` `#chrome-extension`
- [Read Frog](https://github.com/mengxi-ream/read-frog) — Read Frog - Open-source AI language learning &amp; flashcards, an Immersive Translate alternative \| 陪读蛙 - 开源 AI 语言学习与闪词卡，沉浸式翻译替代 — `★10.8k` · `TypeScript` · `GPL-3.0` · `#anki` `#bilingual-subtitles` `#browser-extension`
- [ChatGPT Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) — Stop writing prompts from scratch — find, customize and reuse prompts for ChatGPT, Claude, Gemini and Cursor. ｜ 别再从头写提示词，现成的拿来就用，好用的收进自己的提示词库。 — `★9.1k` · `TypeScript` · `MIT` · `#ai-prompt` `#ai-prompts` `#ai-tools`
- [Page Assist](https://github.com/n4ze3m/page-assist) — Use your locally running AI models to assist you in your web browsing — `★8.4k` · `TypeScript` · `MIT` · `#chat-application` `#chrome-extension` `#localllm`
- [mcp](https://github.com/BrowserMCP/mcp) — Browser MCP is a Model Context Provider (MCP) server that allows AI applications to control your browser — `★7.5k` · `TypeScript` · `Apache-2.0` · `#browser-automation` `#browser-extension` `#claude`
- [Wechatsync](https://github.com/wechatsync/Wechatsync) — 一键同步文章到多个内容平台，支持今日头条、WordPress、知乎、简书、掘金、CSDN、typecho各大平台，一次发布，多平台同步发布。解放个人生产力 — `★6.8k` · `TypeScript` · `GPL-3.0` · `#blog` `#chrome` `#chrome-extension`
- [QOwnNotes](https://github.com/pbek/QOwnNotes) — QOwnNotes is a plain-text file notepad and todo-list manager with Markdown support and Nextcloud / ownCloud integration. — `★6k` · `C++` · `GPL-2.0` · `#bookmark` `#c-plus-plus` `#caldav`
- [Chat On Steroids](https://github.com/totec448-spec/chat-on-steroids) — Cross-platform local MCP capabilities for ChatGPT with Chrome integration, Goal, Compact &amp; Resume, and durable multi-agent workflows. — `★6k` · `TypeScript` · `MIT` · `#automation` `#chatgpt` `#chrome-extension`
- [Gemini Watermark Remover](https://github.com/GargantuaX/gemini-watermark-remover) — A high-performance, 100% client-side tool for removing Gemini AI image &amp; video watermarks. Built with pure JavaScript using mathematically precise Reverse Alpha Blending. / 基于 JavaScript 的纯浏览器端 Gemini AI... — `★5.9k` · `JavaScript` · `MIT` · `#chrome-extension` `#gemini` `#gemini-video-watermark-r`
- [FeHelper](https://github.com/zxlie/FeHelper) — FeHelper--Web前端助手（Awesome！Chrome &amp; Firefox &amp; MS-Edge Extension, All in one Toolbox!） — `★5.7k` · `JavaScript` · `MIT` · `#chatgpt` `#chrome-extension` `#code-beautify`
- [Design Extract](https://github.com/Manavarya09/design-extract) — Extract any website's complete design system with one command. DTCG tokens, semantic+primitive+composite, MCP server for Claude Code/Cursor/Windsurf, multi-platform emitters (iOS SwiftUI, Android Compose, Flutter,... — `★5.4k` · `JavaScript` · `MIT` · `#accessibility` `#agent-skill` `#ai`
- [pangu.js](https://github.com/vinta/pangu.js) — Opinionated paranoid text spacing in JavaScript, with on-device AI semantic judgment — `★4.9k` · `TypeScript` · `MIT` · `#ai` `#chrome-extension` `#gemini-nano`
- [GEOFlow](https://github.com/yaojingang/GEOFlow) — Open-source GEO content engineering and multi-site distribution platform with AI quality inspection, illustrated admin help, hosted sites, browser-assisted publishing, and signed updates. — `★4.3k` · `PHP` · `AGPL-3.0` · `#ai` `#chrome-extension` `#cms`
- [OpenBiliClaw](https://github.com/whiteguo233/OpenBiliClaw) — 你的全网内容推荐 Personal Agent：开源、跑在你自己电脑上，持续理解你，替你从 B站、小红书、抖音、YouTube、X、知乎、Reddit 等 14 个平台和任意网站找值得看的内容（支持 DeepSeek Harness 插件）。\| Your personal agent for content recommendation across the web: open source, runs on your... — `★4k` · `Python` · `MIT` · `#ai-agent` `#bilibili` `#chrome-extension`
- [AIPex](https://github.com/AIPexStudio/AIPex) — Privacy-first AI browser automation Chrome extension with no migration required and direct tab control. — `★1.3k` · `TypeScript` · `MIT` · `#ai-browser` `#automation` `#privacy`

### Developer, GitHub & Web DevTools Extensions

- [Linux Command](https://github.com/jaywcjlove/linux-command) — Linux命令大全搜索工具，内容包含Linux命令手册、详解、学习、搜集。https://git.io/linux — `★37.4k` · `Markdown` · `MIT` · `#bash` `#chrome` `#chrome-extension`
- [Refined GitHub](https://github.com/refined-github/refined-github) — Open-source browser extension that simplifies the GitHub interface and adds useful workflow features for developers. — `★32.7k` · `TypeScript` · `MIT` · `#github` `#devtools` `#open-source`
- [SingleFile](https://github.com/gildas-lormeau/SingleFile) — Web Extension for saving a faithful copy of a complete web page in a single HTML file — `★23.2k` · `JavaScript` · `AGPL-3.0` · `#annotations` `#archive` `#archiver`
- [Ext Saladict](https://github.com/crimx/ext-saladict) — All-in-one professional pop-up dictionary and page translator which supports multiple search modes, page translations, new word notebook and PDF selection searching. — `★13.5k` · `TypeScript` · `MIT` · `#chrome` `#chrome-extension` `#dictionaries`
- [plasmo](https://github.com/PlasmoHQ/plasmo) — The Browser Extension Framework — `★13.4k` · `TypeScript` · `MIT` · `#browser-extension` `#bundler` `#chrome-extension`
- [Google Qr Sms Helper](https://github.com/havenicec/google-qr-sms-helper) — Chrome Extension (MV3) to switch Google's mandatory QR code verification back to standard 6-digit SMS verification via iPad Mini profile &amp; \[3,null,4\] RPC fallback. — `★11.9k` · `JavaScript` · `MIT` · `#browser-automation` `#chrome-extension` `#google-auth`
- [simpread](https://github.com/Kenshin/simpread) — 简悦 ( SimpRead ) - 让你瞬间进入沉浸式阅读的扩展 — `★8.8k` · `JavaScript` · `GPL-3.0` · `#chrome` `#chrome-extension` `#crx`
- [dejavu](https://github.com/appbaseio/dejavu) — A Web UI for Elasticsearch and OpenSearch: Import, browse and edit data with rich filters and query views, create reference search UIs. — `★8.5k` · `JavaScript` · `MIT` · `#appbaseio` `#chrome-extension` `#database`
- [Le Git Graph](https://github.com/NirmalScaria/le-git-graph) — Browser extension to add git graph to GitHub website. — `★5.8k` · `JavaScript` · `MIT` · `#chrome-extension` `#collaborate` `#git-graph`
- [altair](https://github.com/altair-graphql/altair) — ️ A feature-rich GraphQL Client for all platforms. — `★5.4k` · `TypeScript` · `MIT` · `#altair` `#angular` `#chrome-extension`
- [extension.js](https://github.com/extension-js/extension.js) — The cross-browser extension framework. — `★5.2k` · `TypeScript` · `MIT` · `#browser-extension` `#build-tool` `#chrome-extension`
- [Authenticator](https://github.com/Authenticator-Extension/Authenticator) — Authenticator generates 2-Step Verification codes in your browser. — `★4.8k` · `TypeScript` · `MIT` · `#2fa` `#authenticator` `#chrome-extension`
- [youtube](https://github.com/code-charity/youtube) — YouTube (Video) Browser-Extension. \[Top1 FOSS.\] Enrich your experience &amp; choice! Smart featuresset &amp; forget100s of tweaks. Longest-standing. Joinus?‍‍‍ ⋮ ⋮ ⋮ ⋮ ⋮ {playback\|discovery\|extra player... — `★4.7k` · `JavaScript` · `#addon` `#chrome-extension` `#css3`
- [LeetHub](https://github.com/QasimWani/LeetHub) — Automatically sync your leetcode solutions to your github account - top 5 trending GitHub repository — `★4.4k` · `JavaScript` · `MIT` · `#chrome` `#chrome-extension` `#coding-interviews`
- [gmail.js](https://github.com/KartikTalwar/gmail.js) — Gmail JavaScript API — `★3.8k` · `JavaScript` · `MIT` · `#chrome-extension` `#gmail` `#javascript`
- [Json Viewer](https://github.com/tulios/json-viewer) — It is a Chrome extension for printing JSON and JSONP. — `★3.5k` · `HTML` · `MIT` · `#chrome` `#chrome-extension` `#highlighter`
- [funds](https://github.com/x2rr/funds) — 自选基金助手是一款Chrome扩展，用来快速获取关注基金的实时数据，查看自选基金的实时估值情况 — `★3.2k` · `Vue` · `GPL-3.0` · `#chrome` `#chrome-extension` `#echarts`
- [Github Chinese](https://github.com/setube/github-chinese) — 把 GitHub 界面翻译成简体中文、繁体中文的浏览器扩展，支持企业版站点；附带下载加速、搜索净化、自动加载、图片预览、下载次数、新标签页打开、下载文件夹、中文自述文件、更新时间着色（Chrome、Edge、Firefox、Safari） — `★3k` · `TypeScript` · `MIT` · `#chinese-localization` `#chrome-extension` `#edge-extension`
- [TwitchNoSub](https://github.com/besuper/TwitchNoSub) — An extension to watch sub only VOD on Twitch — `★2.9k` · `JavaScript` · `Apache-2.0` · `#chrome-extension` `#extension` `#firefox-addon`
- [Chrome Extension Typescript Starter](https://github.com/chibat/chrome-extension-typescript-starter) — Chrome Extension TypeScript Starter — `★2.8k` · `TypeScript` · `MIT` · `#boilerplate` `#chrome-extension` `#react`
- [SmartProxy](https://github.com/salarcode/SmartProxy) — Firefox/Chrome browser extension. SmartProxy will automatically enable/disable proxy for the sites you visit, based on customizable patterns. — `★2.8k` · `TypeScript` · `GPL-3.0` · `#browser-extension` `#chrome` `#chrome-extension`
- [Hls Downloader](https://github.com/puemos/hls-downloader) — Web Extension for sniffing and downloading HTTP Live streams (HLS) — `★2.8k` · `TypeScript` · `MIT` · `#chrome` `#chrome-extension` `#clean-architecture`

### Productivity, Tab Managers & Reading

- [Cat Catch](https://github.com/xifangczy/cat-catch) — 猫抓 浏览器资源嗅探扩展 / cat-catch Browser Resource Sniffing Extension — `★23.8k` · `JavaScript` · `GPL-3.0` · `#chrome` `#chrome-extension` `#firefox`
- [Immersive Translate](https://github.com/immersive-translate/immersive-translate) — 沉浸式双语网页翻译扩展 , 支持输入框翻译， 鼠标悬停翻译， PDF, Epub, 字幕文件, TXT 文件翻译 - Immersive Dual Web Page Translation Extension — `★20.1k` · `#chrome-extension` `#safari-extension` `#translation`
- [Return Youtube Dislike](https://github.com/Anarios/return-youtube-dislike) — Chrome extension to return youtube dislikes — `★13.9k` · `JavaScript` · `GPL-3.0` · `#chrome-extension` `#dislike` `#dislike-button`
- [Vimium C](https://github.com/gdh1995/vimium-c) — A keyboard shortcut browser extension for keyboard-based navigation and tab operations with an advanced omnibar — `★4.7k` · `TypeScript` · `#chrome-extension` `#edge-extension` `#firefox-webextension`
- [Mdldm Maitian](https://github.com/CzzzzzzJ/mdldm-maitian) — 麦田：自媒体多平台发布中控与数据监控（B站/抖音/小红书/视频号/YouTube/X），飞书卡片通知 + 数据大屏 — `★3.3k` · `C` · `MIT` · `#automation` `#chrome-extension` `#creator-tools`
- [yomitan](https://github.com/yomidevs/yomitan) — Pop-up dictionary browser extension for language learning. Successor to Yomichan. — `★3k` · `JavaScript` · `GPL-3.0` · `#anki` `#chrome` `#chrome-extension`
- [globalSpeed](https://github.com/polywock/globalSpeed) — Web extension to set a default speed for video and audio — `★2.9k` · `TypeScript` · `#audio-speed` `#chrome-extension` `#firefox-addon`
- [Control Panel For Twitter](https://github.com/insin/control-panel-for-twitter) — Browser extension which gives you more control over your Twitter timeline and adds missing features and UI improvements - for desktop and mobile — `★2.7k` · `JavaScript` · `#chrome-extension` `#edge-extension` `#firefox-addon`

### Privacy, Ad-Blocking & Security

- [uBlock Origin](https://github.com/gorhill/uBlock) — Efficient open-source wide-spectrum content blocker designed to be light on CPU and memory usage. — `★70.4k` · `JavaScript` · `GPL-3.0` · `#privacy` `#content-blocker` `#open-source`
- [screenity](https://github.com/alyssaxuu/screenity) — The free and privacy-friendly screen recorder with no limits — `★19.1k` · `JavaScript` · `GPL-3.0` · `#annotation` `#annotation-tool` `#audio`
- [harper](https://github.com/Automattic/harper) — Offline, privacy-first grammar checker. Fast, open-source, Rust-powered — `★18.5k` · `Rust` · `Apache-2.0` · `#chrome-extension` `#developer-tools` `#english-language`
- [SponsorBlock](https://github.com/ajayyy/SponsorBlock) — Skip YouTube video sponsors (browser extension) — `★14.4k` · `TypeScript` · `GPL-3.0` · `#adblock` `#adblocker` `#chrome`
- [stylus](https://github.com/openstyles/stylus) — Stylus - Userstyles Manager — `★7.1k` · `JavaScript` · `GPL-3.0` · `#chrome-extension` `#firefox-extension` `#opera-addon`
- [ublacklist](https://github.com/iorate/ublacklist) — Blocks specific sites from appearing in Google search results — `★6.7k` · `TypeScript` · `MIT` · `#blocker` `#blocklist` `#browser-extension`
- [FormFilla](https://github.com/AhmadHassan-BTed/FormFilla) — About A local-first browser extension that fills job-application forms from local JSON profile data and files. Matches are computed deterministically via multi-signal scoring, structural repeated-block detection, and... — `★4.6k` · `TypeScript` · `MIT` · `#autofill` `#bipartite-matching` `#chrome-extension`
- [I Still Dont Care About Cookies](https://github.com/OhMyGuus/I-Still-Dont-Care-About-Cookies) — Debloated fork of the extension "I don't care about cookies" — `★4.3k` · `JavaScript` · `GPL-3.0` · `#browser-extension` `#chrome-extension` `#firefox`
- [retire.js](https://github.com/RetireJS/retire.js) — scanner detecting the use of JavaScript libraries with known vulnerabilities. Can also generate an SBOM of the libraries it finds. — `★4.2k` · `JavaScript` · `Apache-2.0` · `#build-tool` `#chrome-extension` `#firefox-extension`
- [Browser Extension](https://github.com/libredirect/browser_extension) — A browser extension that redirects popular sites to alternative privacy friendly frontends — `★4.1k` · `JSON` · `GPL-3.0` · `#bibliogram` `#chrome-extension` `#firefox-extension`
- [Darkument](https://github.com/AhmadHassan-BTed/Darkument) — A sleek, privacy-focused browser extension that brings a native dark mode experience to online documents. Built with clean UI/UX principles for Chromium and Opera browsers to reduce eye strain and improve readability. — `★4k` · `JavaScript` · `MIT` · `#browser-extension` `#chrome-extension` `#chrome-extensions`
- [privacybadger](https://github.com/EFForg/privacybadger) — Privacy Badger is a browser extension made by EFF to stop companies from spying on you online — `★3.9k` · `JavaScript` · `#browser-fingerprinting` `#chrome-extension` `#cookies`

### Design, Color, CSS & Accessibility

- [Dark Reader](https://github.com/darkreader/darkreader) — Open-source browser extension that creates adjustable dark themes on websites for eye comfort and accessibility. — `★22.7k` · `TypeScript` · `MIT` · `#dark-mode` `#accessibility` `#open-source`
- [Obsidian Clipper](https://github.com/obsidianmd/obsidian-clipper) — Highlight and capture the web in your favorite browser. The official Web Clipper extension for Obsidian. — `★5.9k` · `TypeScript` · `MIT` · `#brave` `#browser-extension` `#chrome`
- [UserScripts](https://github.com/hoothin/UserScripts) — Greasemonkey scripts ( Pagetual / Picviewer CE+ / DownloadAllContent ) 油猴腳本集 ユーザースクリプト集 — `★4.4k` · `JavaScript` · `#add-on` `#auto-scroll` `#autopager`
- [h5player](https://github.com/xxxily/h5player) — This software supports all audio and video websites, such as TikTok, YouTube, Bilibili, TED, Instagram, Twitter, etc. Features include: variable playback speed, screen capture, video download, custom settings, and... — `★3.8k` · `TypeScript` · `GPL-3.0` · `#chrome-extension` `#h5player` `#player`
- [OldTwitter](https://github.com/dimdenGD/OldTwitter) — Extension to return old Twitter layout from 2015 / 2018. — `★2.8k` · `JavaScript` · `#chrome` `#chrome-extension` `#chromium-extension`

### SEO, Research & Data Capture Extensions

- [floccus](https://github.com/floccusaddon/floccus) — cloud: Sync your bookmarks privately across browsers and devices — `★8.8k` · `JavaScript` · `MPL-2.0` · `#bookmark` `#bookmarks` `#browser-bookmarks`
- [RSSHub Radar](https://github.com/DIYgod/RSSHub-Radar) — Browser extension that simplifies finding and subscribing RSS and RSSHub — `★7.5k` · `TypeScript` · `AGPL-3.0` · `#browser-extension` `#chrome-extension` `#firefox-addon`
- [Web Clipper](https://github.com/webclipper/web-clipper) — For Notion,OneNote,Bear,Yuque,Joplin。Clip anything to anywhere — `★6.9k` · `TypeScript` · `#chrome-extension` `#notion` `#onenote`

### Extension Frameworks, Templates & SDKs

- [Chrome Extension Tools](https://github.com/crxjs/chrome-extension-tools) — Build cross-browser extensions with native HMR and zero-config setup — `★4.2k` · `TypeScript` · `#chrome-extension` `#javascript` `#manifest-v2`

### Other Chrome & Chromium Extensions

- [buster](https://github.com/dessant/buster) — Captcha solver extension for humans, available for Chrome, Edge and Firefox — `★9.4k` · `JavaScript` · `GPL-3.0` · `#browser-extension` `#captcha` `#captcha-solver`
- [scriptcat](https://github.com/scriptscat/scriptcat) — ScriptCat, a browser extension that can execute userscript; 脚本猫，一个可以执行用户脚本的浏览器扩展 — `★6.1k` · `TypeScript` · `GPL-3.0` · `#chrome-extension` `#greasemonkey-userscript` `#scriptcat`
- [PixivBatchDownloader](https://github.com/xuejianxianzun/PixivBatchDownloader) — Powerful Pixiv batch downloader. Batch download artworks and novels, filter works, rename when downloading, convert animated images, and more. 浏览器扩展程序，批量下载 Pixiv 上的插画和小说。过滤作品、下载时重命名、转换动态图片等。 — `★5.9k` · `TypeScript` · `GPL-3.0` · `#chrome` `#chrome-extension` `#downloader`
- [Reddit Enhancement Suite](https://github.com/honestbleeps/Reddit-Enhancement-Suite) — Reddit Enhancement Suite — `★4.6k` · `JavaScript` · `GPL-3.0` · `#chrome-extension` `#edge-extension` `#firefox-addon`
- [Search By Image](https://github.com/dessant/search-by-image) — Browser extension for reverse image search, available for Chrome, Edge and Safari — `★3.9k` · `JavaScript` · `GPL-3.0` · `#browser-extension` `#chrome-extension` `#firefox-extension`
- [FastForward](https://github.com/FastForwardTeam/FastForward) — Don't waste your time with compliance. FastForward automatically skips annoying link shorteners. — `★3.8k` · `JavaScript` · `Unlicense` · `#addon` `#chrome-extension` `#chromium-extension`
- [ReplaceGoogleCDN](https://github.com/justjavac/ReplaceGoogleCDN) — ️ 一个 Chrome 插件：将 Google CDN 替换为国内的。 — `★3.7k` · `JavaScript` · `GPL-3.0` · `#cdn` `#chrome` `#chrome-extension`
- [Chromium Web Store](https://github.com/NeverDecaf/chromium-web-store) — Allows adding extensions from chrome web store on ungoogled-chromium. Also adds semi-automatic extension updating. — `★3.4k` · `JavaScript` · `MIT` · `#chrome-extension` `#chromium` `#ungoogled-chromium`
- [Web Scrobbler](https://github.com/web-scrobbler/web-scrobbler) — Scrobble music all around the web! — `★3.1k` · `TypeScript` · `MIT` · `#chrome-extension` `#edge-addon` `#firefox-addon`

---

## 🏷️ Listed Badge (`Verified Partner` Featured Upgrade)

If your project is listed in this directory, add this optional badge to your `README.md` or homepage and comment `/verify-badge` on your merged Issue/PR (or wait for the weekly health check). Verified partners are automatically promoted to the **⭐ Featured & Verified** section at the top of this README and [buttercannfly.github.io/awesome/chrome-extensions/](https://buttercannfly.github.io/awesome/chrome-extensions/):

[![Listed in Awesome Chrome Extensions](https://img.shields.io/badge/Listed_in-Awesome_Chrome_Extensions-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/chrome-extensions/)

```markdown
[![Listed in Awesome Chrome Extensions](https://img.shields.io/badge/Listed_in-Awesome_Chrome_Extensions-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/chrome-extensions/)
```

---

## 🔗 Related Directories

Independent companion indexes for adjacent categories (browse or star only if useful):

| Repository | Focus | Index |
| --- | --- | --- |
| [awesome-ai-agents](https://github.com/buttercannfly/awesome-ai-agents) | Autonomous Agents, Browser Agents &amp; Multi-Agent Frameworks | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-agents/main/index.json) |
| [awesome-seo-tools](https://github.com/buttercannfly/awesome-seo-tools) | Technical SEO, GEO/AI Search, Rank Trackers &amp; Growth Tools | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-seo-tools/main/index.json) |
| [awesome-ai-tools](https://github.com/buttercannfly/awesome-ai-tools) | AI SaaS, Indie Apps, Media, Automation &amp; Growth Tools | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-tools/main/index.json) |

---

_Auto-generated from [`entries/`](./entries) by [`scripts/render.mjs`](./scripts/render.mjs) · Total entries: **80** · Updated: 2026-12-21_
