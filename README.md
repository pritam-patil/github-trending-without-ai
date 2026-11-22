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
*Last updated: **2026-11-22 13:30 UTC** — repos with >100 stars, active in the last 7 days, no AI keywords detected.*

| # | Change | Repository | ⭐ Stars | Language | Description |
|--:|:------:|------------|--------:|----------|-------------|
| 1 | — | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | 564,631 | Markdown | Master programming by recreating your favorite technologies from scratch. |
| 2 | — | [public-apis/public-apis](https://github.com/public-apis/public-apis) | 500,757 | Python | A collective list of free APIs |
| 3 | — | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,470 | TypeScript | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| 4 | NEW | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,071 | Python | :books: Freely available programming books |
| 5 | ↓ 1 | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 372,544 | TypeScript | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| 6 | ↓ 1 | [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 339,420 | Unknown | A list of Free Software network services and web applications which can be hosted on your own servers |
| 7 | ↓ 1 | [vinta/awesome-python](https://github.com/vinta/awesome-python) | 336,391 | Python | The definitive list that answers "I want to do X in Python, which tool should I use?" |
| 8 | ↓ 1 | [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,250 | Python | Curated list of project-based tutorials |
| 9 | ↓ 1 | [torvalds/linux](https://github.com/torvalds/linux) | 256,415 | C | Linux kernel source tree |
| 10 | ↓ 1 | [react/react](https://github.com/react/react) | 252,896 | JavaScript | The library for web and native user interfaces. |
| 11 | ↓ 1 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 209,835 | Python | A feature-rich command-line audio/video downloader |
| 12 | ↓ 1 | [microsoft/vscode](https://github.com/microsoft/vscode) | 195,758 | TypeScript | Visual Studio Code |
| 13 | ↓ 1 | [avelino/awesome-go](https://github.com/avelino/awesome-go) | 195,341 | Go | A curated list of awesome Go frameworks, libraries and software |
| 14 | ↓ 1 | [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 190,815 | Shell | 🙃 A delightful community-driven (with 2,500+ contributors) framework for managing your zsh configuration. Includes 300+ optional plugins (r… |
| 15 | ↓ 1 | [flutter/flutter](https://github.com/flutter/flutter) | 181,422 | Dart | Flutter makes it easy and fast to build beautiful apps for mobile and beyond |
| 16 | ↓ 1 | [github/gitignore](https://github.com/github/gitignore) | 176,425 | Unknown | A collection of useful .gitignore templates |
| 17 | ↓ 1 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,114 | JavaScript | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| 18 | ↓ 1 | [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 159,911 | TypeScript | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| 19 | ↓ 1 | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 155,389 | C | Display and control your Android device |
| 20 | ↓ 1 | [iptv-org/iptv](https://github.com/iptv-org/iptv) | 144,490 | TypeScript | Collection of publicly available IPTV channels from all over the world |
| 21 | ↓ 1 | [vercel/next.js](https://github.com/vercel/next.js) | 143,605 | JavaScript | The React Framework |
| 22 | ↓ 1 | [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) | 143,366 | HTML | A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev |
| 23 | ↓ 1 | [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 141,291 | C | Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows |
| 24 | ↓ 1 | [golang/go](https://github.com/golang/go) | 140,143 | Go | The Go programming language |
| 25 | ↓ 1 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,108 | TypeScript | Virtual whiteboard for sketching hand-drawn like diagrams |
| 26 | ↓ 1 | [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,574 | Python | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| 27 | ↓ 1 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 130,733 | Rust | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| 28 | ↓ 1 | [Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code) | 129,602 | JavaScript | Coding articles to level up your development skills |
| 29 | ↓ 1 | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,351 | Go | Production-Grade Container Scheduling and Management |
| 30 | ↓ 1 | [react/react-native](https://github.com/react/react-native) | 126,995 | C++ | A framework for building native applications using React |
| 31 | ↓ 1 | [electron/electron](https://github.com/electron/electron) | 124,047 | C++ | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| 32 | ↓ 1 | [nodejs/node](https://github.com/nodejs/node) | 123,899 | JavaScript | Node.js JavaScript runtime ✨🐢🚀✨ |
| 33 | ↓ 1 | [rust-lang/rust](https://github.com/rust-lang/rust) | 122,377 | Rust | Empowering everyone to build reliable and efficient software. |
| 34 | ↓ 1 | [2dust/v2rayN](https://github.com/2dust/v2rayN) | 121,170 | C# | A GUI client for Windows, Linux and macOS, support Xray and sing-box and others |
| 35 | ↓ 1 | [godotengine/godot](https://github.com/godotengine/godot) | 120,574 | C++ | Godot Engine – Multi-platform 2D and 3D game engine |
| 36 | ↓ 1 | [immich-app/immich](https://github.com/immich-app/immich) | 119,845 | TypeScript | High performance self-hosted photo and video management solution. |
| 37 | ↓ 1 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 119,127 | JavaScript | JavaScript 3D Library. |
| 38 | ↓ 1 | [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) | 119,119 | Swift |  This project is dedicated to collecting high-quality macOS software and organizing them systematically by different categories for easy s… |
| 39 | ↓ 1 | [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 115,698 | Python | Hunt down social media accounts by username across social networks |
| 40 | ↓ 1 | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,113 | Rust | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| 41 | ↓ 1 | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 111,868 | Go | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |
| 42 | ↓ 1 | [axios/axios](https://github.com/axios/axios) | 109,450 | JavaScript | Promise based HTTP client for the browser and node.js |
| 43 | ↓ 1 | [denoland/deno](https://github.com/denoland/deno) | 109,053 | Rust | A modern runtime for JavaScript and TypeScript. |
| 44 | ↓ 1 | [ruanyf/weekly](https://github.com/ruanyf/weekly) | 108,536 | Unknown | 科技爱好者周刊，每周五发布 |
| 45 | ↓ 1 | [microsoft/terminal](https://github.com/microsoft/terminal) | 105,471 | C++ | The new Windows Terminal and the original Windows console host, all in the same place! |
| 46 | ↓ 1 | [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105,017 | Python | FastAPI framework, high performance, easy to learn, fast to code, ready for production |
| 47 | ↓ 1 | [Anduin2017/HowToCook](https://github.com/Anduin2017/HowToCook) | 104,185 | Unknown | Programmer's guide about how to cook at home. |
| 48 | ↓ 1 | [neovim/neovim](https://github.com/neovim/neovim) | 103,983 | Vim Script | Vim-fork focused on extensibility and usability |
| 49 | ↓ 1 | [angular/angular](https://github.com/angular/angular) | 101,534 | TypeScript | Deliver web apps with confidence 🚀 |

*Change = positions moved in this list since the previous update; NEW = not in the previous update.*
<!-- TRENDING:END -->

## 🌱 New &amp; rising

Trending repositories **created in the past year** — the newcomers, without
the long-established giants.

<!-- FRESH:START -->
| # | Repository | ⭐ Stars | Language | Created | Description |
|--:|------------|--------:|----------|---------|-------------|
| 1 | [storytold/photocraft](https://github.com/storytold/photocraft) | 80,974 | Rust | 2026-09-30 | PhotoCraft: An open-source photo editor written from scratch in pure Rust |
| 2 | [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter) | 77,036 | HTML | 2026-09-07 | 高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。 |
| 3 | [boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5) | 59,954 | C++ | 2026-08-03 | Tool for automatic PS5 executables porting to Linux and Windows |
| 4 | [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 54,535 | Python | 2026-04-24 | 符合nature论文学术表达和科研绘图的Skill |
| 5 | [JustVugg/colibri](https://github.com/JustVugg/colibri) | 52,817 | C | 2026-07-01 | A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from N… |
| 6 | [chenglou/pretext](https://github.com/chenglou/pretext) | 51,087 | TypeScript | 2026-03-07 | Fast, accurate & comprehensive text measurement & layout |
| 7 | [storytold/craft-anything](https://github.com/storytold/craft-anything) | 40,842 | Rust | 2026-10-31 | Craft Anything: understand how any software works, and craft your own. |
| 8 | [block/buzz](https://github.com/block/buzz) | 37,653 | Rust | 2026-03-06 | A hive mind communication platform |
| 9 | [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly) | 37,234 | TypeScript | 2026-03-12 | Create polished demo videos without editing skills. Mac/Windows/Linux |
| 10 | [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | 35,825 | Python | 2026-09-18 | Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ langu… |
| 11 | [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | 35,704 | Swift | 2026-06-12 | Free and open-source macOS menu bar toolkit. |
| 12 | [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) | 34,372 | Rust | 2026-01-19 | Algorithm powering the For You feed on X |
| 13 | [lbjlaq/Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | 33,615 | Rust | 2025-11-26 | Professional Antigravity Account Manager & Switcher. One-click seamless account switching for Antigravity Tools. Built with Tauri v2 + Reac… |
<!-- FRESH:END -->

## Trending by language

<!-- BY_LANGUAGE:START -->
### Python

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [public-apis/public-apis](https://github.com/public-apis/public-apis) | 500,757 | A collective list of free APIs |
| [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,071 | :books: Freely available programming books |
| [vinta/awesome-python](https://github.com/vinta/awesome-python) | 336,391 | The definitive list that answers "I want to do X in Python, which tool should I use?" |
| [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,250 | Curated list of project-based tutorials |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 209,835 | A feature-rich command-line audio/video downloader |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,574 | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 115,698 | Hunt down social media accounts by username across social networks |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105,017 | FastAPI framework, high performance, easy to learn, fast to code, ready for production |

### TypeScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,470 | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 372,544 | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| [microsoft/vscode](https://github.com/microsoft/vscode) | 195,758 | Visual Studio Code |
| [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 159,911 | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| [iptv-org/iptv](https://github.com/iptv-org/iptv) | 144,490 | Collection of publicly available IPTV channels from all over the world |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,108 | Virtual whiteboard for sketching hand-drawn like diagrams |
| [immich-app/immich](https://github.com/immich-app/immich) | 119,845 | High performance self-hosted photo and video management solution. |
| [angular/angular](https://github.com/angular/angular) | 101,534 | Deliver web apps with confidence 🚀 |

### JavaScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react](https://github.com/react/react) | 252,896 | The library for web and native user interfaces. |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,114 | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| [vercel/next.js](https://github.com/vercel/next.js) | 143,605 | The React Framework |
| [Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code) | 129,602 | Coding articles to level up your development skills |
| [nodejs/node](https://github.com/nodejs/node) | 123,899 | Node.js JavaScript runtime ✨🐢🚀✨ |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 119,127 | JavaScript 3D Library. |
| [axios/axios](https://github.com/axios/axios) | 109,450 | Promise based HTTP client for the browser and node.js |

### C++

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react-native](https://github.com/react/react-native) | 126,995 | A framework for building native applications using React |
| [electron/electron](https://github.com/electron/electron) | 124,047 | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| [godotengine/godot](https://github.com/godotengine/godot) | 120,574 | Godot Engine – Multi-platform 2D and 3D game engine |
| [microsoft/terminal](https://github.com/microsoft/terminal) | 105,471 | The new Windows Terminal and the original Windows console host, all in the same place! |

### Go

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [avelino/awesome-go](https://github.com/avelino/awesome-go) | 195,341 | A curated list of awesome Go frameworks, libraries and software |
| [golang/go](https://github.com/golang/go) | 140,143 | The Go programming language |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,351 | Production-Grade Container Scheduling and Management |
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 111,868 | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |

### Rust

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 130,733 | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| [rust-lang/rust](https://github.com/rust-lang/rust) | 122,377 | Empowering everyone to build reliable and efficient software. |
| [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,113 | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| [denoland/deno](https://github.com/denoland/deno) | 109,053 | A modern runtime for JavaScript and TypeScript. |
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
