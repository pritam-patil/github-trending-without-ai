# 🚫🤖 GitHub Trending, Minus the AI

[![Update trending list](https://github.com/pritam-patil/github-trending-without-ai/actions/workflows/update.yml/badge.svg)](https://github.com/pritam-patil/github-trending-without-ai/actions/workflows/update.yml)
[![License](https://img.shields.io/github/license/pritam-patil/github-trending-without-ai)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/pritam-patil/github-trending-without-ai)](https://github.com/pritam-patil/github-trending-without-ai/stargazers)

**A non-AI view of GitHub Trending.**

Discover **trending open-source repositories, developer tools, libraries,
frameworks, and programming languages** — with AI/LLM-focused repositories
filtered out by a transparent keyword rule, so you can find interesting
tools, languages, and libraries again.

> Daily updates · Open source · MIT
>
> 🌐 **Browse the list on the website:**
> [pritam-patil.github.io/github-trending-without-ai](https://pritam-patil.github.io/github-trending-without-ai/)
> · [RSS feed](https://pritam-patil.github.io/github-trending-without-ai/feed.xml)

## ⭐ What you'll find here

- 🔥 Trending open-source repositories, refreshed every day
- 🧰 Developer tools, libraries, and frameworks
- 🦀 Rust, Go, Python, TypeScript, C++, and more
- 🔍 A transparent, configurable keyword filter — AI-focused repos excluded
- 🤝 Community-tunable: the keyword list lives in one file, open to PRs

## Why?

GitHub Trending currently features a lot of AI- and LLM-focused projects.
That's useful when you're looking for AI — but open source is bigger than
any one topic, and sometimes you just want to see what's happening across
the rest of it.

This project is a daily discovery feed for those days.

## How it works

A daily GitHub Action queries the GitHub Search API for repositories with
**more than 100 stars** that were **pushed to in the last 7 days**, then sets
aside any repo whose name, description, or topics match AI keywords (`ai`,
`llm`, `gpt`, `agent`, `rag`, `langchain`, and friends — matched on word
boundaries, so `email` and `maintain` survive). What's left lands in the
table below. A second query with the same criteria plus a `created:` window
feeds the [New &amp; rising](#-new--rising) section.

## Trending non-AI repositories

<!-- TRENDING:START -->
*Last updated: **2026-11-26 15:33 UTC** — repos with >100 stars, active in the last 7 days, no AI keywords detected.*

| # | Change | Repository | ⭐ Stars | Language | Description |
|--:|:------:|------------|--------:|----------|-------------|
| 1 | ↑ 1 | [public-apis/public-apis](https://github.com/public-apis/public-apis) | 501,612 | Python | A collective list of free APIs |
| 2 | ↑ 1 | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,669 | TypeScript | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| 3 | ↑ 1 | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,331 | Python | :books: Freely available programming books |
| 4 | ↑ 1 | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 372,816 | TypeScript | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| 5 | ↑ 1 | [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 340,697 | Unknown | A list of Free Software network services and web applications which can be hosted on your own servers |
| 6 | ↑ 1 | [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,540 | Python | Curated list of project-based tutorials |
| 7 | ↑ 1 | [torvalds/linux](https://github.com/torvalds/linux) | 256,837 | C | Linux kernel source tree |
| 8 | ↑ 1 | [react/react](https://github.com/react/react) | 252,987 | JavaScript | The library for web and native user interfaces. |
| 9 | ↑ 1 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 210,908 | Python | A feature-rich command-line audio/video downloader |
| 10 | ↑ 1 | [avelino/awesome-go](https://github.com/avelino/awesome-go) | 196,098 | Go | A curated list of awesome Go frameworks, libraries and software |
| 11 | ↑ 1 | [microsoft/vscode](https://github.com/microsoft/vscode) | 195,836 | TypeScript | Visual Studio Code |
| 12 | ↑ 1 | [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 190,909 | Shell | 🙃 A delightful community-driven (with 2,500+ contributors) framework for managing your zsh configuration. Includes 300+ optional plugins (r… |
| 13 | ↑ 1 | [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 186,604 | JavaScript | :books: 技术面试必备基础知识、Leetcode、计算机操作系统、计算机网络、系统设计 |
| 14 | ↑ 1 | [flutter/flutter](https://github.com/flutter/flutter) | 181,525 | Dart | Flutter makes it easy and fast to build beautiful apps for mobile and beyond |
| 15 | ↑ 1 | [github/gitignore](https://github.com/github/gitignore) | 176,470 | Unknown | A collection of useful .gitignore templates |
| 16 | ↑ 1 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,139 | JavaScript | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| 17 | ↑ 1 | [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 160,901 | TypeScript | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| 18 | ↑ 1 | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 155,806 | C | Display and control your Android device |
| 19 | ↑ 1 | [iptv-org/iptv](https://github.com/iptv-org/iptv) | 144,755 | TypeScript | Collection of publicly available IPTV channels from all over the world |
| 20 | ↑ 1 | [vercel/next.js](https://github.com/vercel/next.js) | 143,743 | JavaScript | The React Framework |
| 21 | ↑ 1 | [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) | 143,724 | HTML | A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev |
| 22 | ↑ 1 | [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 141,431 | C | Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows |
| 23 | ↑ 1 | [golang/go](https://github.com/golang/go) | 140,149 | Go | The Go programming language |
| 24 | ↑ 1 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,353 | TypeScript | Virtual whiteboard for sketching hand-drawn like diagrams |
| 25 | ↑ 1 | [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,759 | Python | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| 26 | ↑ 1 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 131,605 | Rust | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| 27 | ↑ 1 | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,372 | Go | Production-Grade Container Scheduling and Management |
| 28 | ↑ 1 | [react/react-native](https://github.com/react/react-native) | 127,009 | C++ | A framework for building native applications using React |
| 29 | ↑ 1 | [electron/electron](https://github.com/electron/electron) | 124,111 | C++ | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| 30 | ↑ 1 | [nodejs/node](https://github.com/nodejs/node) | 124,033 | JavaScript | Node.js JavaScript runtime ✨🐢🚀✨ |
| 31 | ↑ 1 | [rust-lang/rust](https://github.com/rust-lang/rust) | 122,508 | Rust | Empowering everyone to build reliable and efficient software. |
| 32 | ↑ 1 | [2dust/v2rayN](https://github.com/2dust/v2rayN) | 121,522 | C# | A GUI client for Windows, Linux and macOS, support Xray and sing-box and others |
| 33 | ↑ 1 | [godotengine/godot](https://github.com/godotengine/godot) | 120,875 | C++ | Godot Engine – Multi-platform 2D and 3D game engine |
| 34 | ↑ 1 | [immich-app/immich](https://github.com/immich-app/immich) | 120,166 | TypeScript | High performance self-hosted photo and video management solution. |
| 35 | ↑ 2 | [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) | 119,482 | Swift |  This project is dedicated to collecting high-quality macOS software and organizing them systematically by different categories for easy s… |
| 36 | — | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 119,458 | JavaScript | JavaScript 3D Library. |
| 37 | ↑ 1 | [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 117,911 | Python | Hunt down social media accounts by username across social networks |
| 38 | ↑ 1 | [d3/d3](https://github.com/d3/d3) | 114,019 | Shell | Bring data to life with SVG, Canvas and HTML. :bar_chart::chart_with_upwards_trend::tada: |
| 39 | ↑ 1 | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,204 | Rust | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| 40 | ↑ 1 | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 111,914 | Go | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |
| 41 | ↑ 1 | [axios/axios](https://github.com/axios/axios) | 109,461 | JavaScript | Promise based HTTP client for the browser and node.js |
| 42 | ↑ 1 | [ruanyf/weekly](https://github.com/ruanyf/weekly) | 108,788 | Unknown | 科技爱好者周刊，每周五发布 |
| 43 | ↑ 1 | [microsoft/terminal](https://github.com/microsoft/terminal) | 105,524 | C++ | The new Windows Terminal and the original Windows console host, all in the same place! |
| 44 | ↑ 1 | [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105,051 | Python | FastAPI framework, high performance, easy to learn, fast to code, ready for production |
| 45 | ↑ 1 | [neovim/neovim](https://github.com/neovim/neovim) | 103,958 | Vim Script | Vim-fork focused on extensibility and usability |
| 46 | ↑ 1 | [angular/angular](https://github.com/angular/angular) | 101,603 | TypeScript | Deliver web apps with confidence 🚀 |
| 47 | ↑ 1 | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) | 101,422 | Java | Ghidra is a software reverse engineering (SRE) framework |
| 48 | NEW | [microsoft/playwright](https://github.com/microsoft/playwright) | 101,115 | TypeScript | Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API. |

*Change = positions moved in this list since the previous update; NEW = not in the previous update.*
<!-- TRENDING:END -->

## 🌱 New &amp; rising

Trending repositories **created in the past year** — the newcomers, without
the long-established giants.

<!-- FRESH:START -->
| # | Repository | ⭐ Stars | Language | Created | Description |
|--:|------------|--------:|----------|---------|-------------|
| 1 | [storytold/photocraft](https://github.com/storytold/photocraft) | 81,639 | Rust | 2026-09-30 | PhotoCraft: An open-source photo editor written from scratch in pure Rust |
| 2 | [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter) | 77,694 | HTML | 2026-09-07 | 高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。 |
| 3 | [boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5) | 61,856 | C++ | 2026-08-03 | Tool for automatic PS5 executables porting to Linux and Windows |
| 4 | [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 55,164 | Python | 2026-04-24 | 符合nature论文学术表达和科研绘图的Skill |
| 5 | [JustVugg/colibri](https://github.com/JustVugg/colibri) | 53,562 | C | 2026-07-01 | A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from N… |
| 6 | [chenglou/pretext](https://github.com/chenglou/pretext) | 51,105 | TypeScript | 2026-03-07 | Fast, accurate & comprehensive text measurement & layout |
| 7 | [storytold/craft-anything](https://github.com/storytold/craft-anything) | 43,961 | Rust | 2026-10-31 | Craft Anything: understand how any software works, and craft your own. |
| 8 | [block/buzz](https://github.com/block/buzz) | 37,779 | Rust | 2026-03-06 | A hive mind communication platform |
| 9 | [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly) | 37,513 | TypeScript | 2026-03-12 | Create polished demo videos without editing skills. Mac/Windows/Linux |
| 10 | [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | 36,489 | Swift | 2026-06-12 | Free and open-source macOS menu bar toolkit. |
| 11 | [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | 35,989 | Python | 2026-09-18 | Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ langu… |
| 12 | [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) | 34,440 | Rust | 2026-01-19 | Algorithm powering the For You feed on X |
<!-- FRESH:END -->

## Trending by language

<!-- BY_LANGUAGE:START -->
### TypeScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,669 | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 372,816 | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| [microsoft/vscode](https://github.com/microsoft/vscode) | 195,836 | Visual Studio Code |
| [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 160,901 | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| [iptv-org/iptv](https://github.com/iptv-org/iptv) | 144,755 | Collection of publicly available IPTV channels from all over the world |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,353 | Virtual whiteboard for sketching hand-drawn like diagrams |
| [immich-app/immich](https://github.com/immich-app/immich) | 120,166 | High performance self-hosted photo and video management solution. |
| [angular/angular](https://github.com/angular/angular) | 101,603 | Deliver web apps with confidence 🚀 |
| [microsoft/playwright](https://github.com/microsoft/playwright) | 101,115 | Playwright is a framework for Web Testing and Automation. It allows testing Chromium, Firefox and WebKit with a single API. |

### JavaScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react](https://github.com/react/react) | 252,987 | The library for web and native user interfaces. |
| [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 186,604 | :books: 技术面试必备基础知识、Leetcode、计算机操作系统、计算机网络、系统设计 |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,139 | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| [vercel/next.js](https://github.com/vercel/next.js) | 143,743 | The React Framework |
| [nodejs/node](https://github.com/nodejs/node) | 124,033 | Node.js JavaScript runtime ✨🐢🚀✨ |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 119,458 | JavaScript 3D Library. |
| [axios/axios](https://github.com/axios/axios) | 109,461 | Promise based HTTP client for the browser and node.js |

### Python

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [public-apis/public-apis](https://github.com/public-apis/public-apis) | 501,612 | A collective list of free APIs |
| [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,331 | :books: Freely available programming books |
| [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,540 | Curated list of project-based tutorials |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 210,908 | A feature-rich command-line audio/video downloader |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,759 | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 117,911 | Hunt down social media accounts by username across social networks |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105,051 | FastAPI framework, high performance, easy to learn, fast to code, ready for production |

### C++

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react-native](https://github.com/react/react-native) | 127,009 | A framework for building native applications using React |
| [electron/electron](https://github.com/electron/electron) | 124,111 | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| [godotengine/godot](https://github.com/godotengine/godot) | 120,875 | Godot Engine – Multi-platform 2D and 3D game engine |
| [microsoft/terminal](https://github.com/microsoft/terminal) | 105,524 | The new Windows Terminal and the original Windows console host, all in the same place! |

### Go

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [avelino/awesome-go](https://github.com/avelino/awesome-go) | 196,098 | A curated list of awesome Go frameworks, libraries and software |
| [golang/go](https://github.com/golang/go) | 140,149 | The Go programming language |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,372 | Production-Grade Container Scheduling and Management |
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 111,914 | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |

### C

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [torvalds/linux](https://github.com/torvalds/linux) | 256,837 | Linux kernel source tree |
| [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 155,806 | Display and control your Android device |
| [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 141,431 | Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows |
<!-- BY_LANGUAGE:END -->

## 🔍 How the filter works

This project does not attempt to determine whether a repository "really is
AI." Instead, it uses transparent keyword matching against:

- repository name
- description
- topics

Keywords are matched on word boundaries (so `ai` never matches `email` or
`maintain`), and the full list is configurable in
[trending.py](trending.py).

This intentionally favors a **simple, reproducible rule** over subjective
classification. That means some AI repos will slip through and some non-AI
repos will be excluded by accident — [open an issue](../../issues) if you
spot either.

## Run it yourself

Requires [uv](https://docs.astral.sh/uv/):

```bash
uv sync
uv run trending.py
```

The script rewrites the table above in place. Authentication is optional but
raises the API rate limit — it uses `GITHUB_TOKEN` if set, otherwise falls
back to the [gh CLI](https://cli.github.com/)'s stored login (`gh auth
token`), otherwise runs anonymously.

Tune `MIN_STARS`, `DAYS_BACK`, and `AI_KEYWORDS` at the top of
[trending.py](trending.py).

To preview the website locally:

```bash
uv run build_site.py
python3 -m http.server 8712 --directory docs
```

then open <http://localhost:8712>. Pass
`--input tests/fixtures/trending.json` to render from the test fixture
without fetching live data.

## Contributing

- **Filter misses** (AI repo in the list) or **false positives** (non-AI repo
  wrongly excluded): open an issue or PR against `AI_KEYWORDS` in
  [trending.py](trending.py).
- Ideas for better trending signals (star velocity, `created:` windows,
  language sections) are welcome.

## License

[MIT](LICENSE)

---

**If you use GitHub Trending and want a non-AI view of open source, give
this repo a ⭐** — it helps other developers find it.

Spot a filter miss? [Open an issue](../../issues).
