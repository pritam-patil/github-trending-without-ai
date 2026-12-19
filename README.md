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
*Last updated: **2026-12-19 10:55 UTC** — repos with >100 stars, active in the last 7 days, no AI keywords detected.*

| # | Change | Repository | ⭐ Stars | Language | Description |
|--:|:------:|------------|--------:|----------|-------------|
| 1 | — | [public-apis/public-apis](https://github.com/public-apis/public-apis) | 505,448 | Python | A collective list of free APIs |
| 2 | — | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 460,367 | TypeScript | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| 3 | — | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 403,974 | Python | :books: Freely available programming books |
| 4 | — | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 374,103 | TypeScript | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| 5 | — | [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 347,624 | Unknown | A list of Free Software network services and web applications which can be hosted on your own servers |
| 6 | NEW | [vinta/awesome-python](https://github.com/vinta/awesome-python) | 340,955 | Python | The definitive list that answers "I want to do X in Python, which tool should I use?" |
| 7 | ↓ 1 | [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 291,833 | Python | Curated list of project-based tutorials |
| 8 | ↓ 1 | [torvalds/linux](https://github.com/torvalds/linux) | 257,241 | C | Linux kernel source tree |
| 9 | ↓ 1 | [react/react](https://github.com/react/react) | 251,506 | JavaScript | The library for web and native user interfaces. |
| 10 | ↓ 1 | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 216,648 | Python | A feature-rich command-line audio/video downloader |
| 11 | ↓ 1 | [avelino/awesome-go](https://github.com/avelino/awesome-go) | 200,409 | Go | A curated list of awesome Go frameworks, libraries and software |
| 12 | ↓ 1 | [microsoft/vscode](https://github.com/microsoft/vscode) | 194,552 | TypeScript | Visual Studio Code |
| 13 | ↓ 1 | [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 191,375 | Shell | 🙃 A delightful, community-driven framework for managing your zsh configuration. Built by 2,600+ contributors, with hundreds of plugins (git… |
| 14 | ↓ 1 | [flutter/flutter](https://github.com/flutter/flutter) | 181,716 | Dart | Flutter makes it easy and fast to build beautiful apps for mobile and beyond |
| 15 | ↓ 1 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,214 | JavaScript | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| 16 | ↓ 1 | [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 165,852 | Rust | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| 17 | ↓ 1 | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 158,554 | C | Display and control your Android device |
| 18 | ↓ 1 | [iptv-org/iptv](https://github.com/iptv-org/iptv) | 147,125 | TypeScript | Collection of publicly available IPTV channels from all over the world |
| 19 | ↓ 1 | [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) | 145,966 | HTML | A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev |
| 20 | ↓ 1 | [vercel/next.js](https://github.com/vercel/next.js) | 144,061 | JavaScript | The React Framework |
| 21 | ↓ 1 | [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) | 144,014 | TypeScript | Curated coding interview preparation materials for busy software engineers |
| 22 | ↓ 1 | [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 142,541 | C | Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows |
| 23 | ↓ 1 | [golang/go](https://github.com/golang/go) | 138,358 | Go | The Go programming language |
| 24 | ↓ 1 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 137,671 | TypeScript | Virtual whiteboard for sketching hand-drawn like diagrams |
| 25 | ↓ 1 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 136,337 | Rust | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| 26 | ↓ 1 | [krahets/hello-algo](https://github.com/krahets/hello-algo) | 133,324 | Python | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| 27 | ↓ 1 | [Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code) | 129,782 | JavaScript | Coding articles to level up your development skills |
| 28 | ↓ 1 | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 127,809 | Go | Production-Grade Container Scheduling and Management |
| 29 | ↓ 1 | [react/react-native](https://github.com/react/react-native) | 127,160 | C++ | A framework for building native applications using React |
| 30 | ↓ 1 | [electron/electron](https://github.com/electron/electron) | 124,410 | C++ | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| 31 | ↓ 1 | [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 123,432 | Python | Hunt down social media accounts by username across social networks |
| 32 | ↓ 1 | [2dust/v2rayN](https://github.com/2dust/v2rayN) | 123,184 | C# | A GUI client for Windows, Linux and macOS, support Xray and sing-box and others |
| 33 | ↓ 1 | [nodejs/node](https://github.com/nodejs/node) | 122,604 | JavaScript | Node.js JavaScript runtime ✨🐢🚀✨ |
| 34 | ↓ 1 | [godotengine/godot](https://github.com/godotengine/godot) | 122,469 | C++ | Godot Engine – Multi-platform 2D and 3D game engine |
| 35 | ↓ 1 | [immich-app/immich](https://github.com/immich-app/immich) | 121,922 | TypeScript | High performance self-hosted photo and video management solution. |
| 36 | ↓ 1 | [rust-lang/rust](https://github.com/rust-lang/rust) | 121,755 | Rust | Empowering everyone to build reliable and efficient software. |
| 37 | ↓ 1 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 121,662 | JavaScript | JavaScript 3D Library. |
| 38 | ↓ 1 | [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) | 121,289 | Swift |  This project is dedicated to collecting high-quality macOS software and organizing them systematically by different categories for easy s… |
| 39 | — | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,856 | Rust | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| 40 | — | [papers-we-love/papers-we-love](https://github.com/papers-we-love/papers-we-love) | 112,526 | Shell | Papers from the computer science community to read and discuss. |
| 41 | — | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 112,087 | Go | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |
| 42 | — | [fatedier/frp](https://github.com/fatedier/frp) | 111,198 | Go | A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet. |
| 43 | — | [ruanyf/weekly](https://github.com/ruanyf/weekly) | 110,533 | Unknown | 科技爱好者周刊，每周五发布 |
| 44 | — | [axios/axios](https://github.com/axios/axios) | 109,508 | JavaScript | Promise based HTTP client for the browser and node.js |
| 45 | — | [denoland/deno](https://github.com/denoland/deno) | 109,141 | Rust | A modern runtime for JavaScript and TypeScript. |

*Change = positions moved in this list since the previous update; NEW = not in the previous update.*
<!-- TRENDING:END -->

## 🌱 New &amp; rising

Trending repositories **created in the past year** — the newcomers, without
the long-established giants.

<!-- FRESH:START -->
| # | Repository | ⭐ Stars | Language | Created | Description |
|--:|------------|--------:|----------|---------|-------------|
| 1 | [storytold/photocraft](https://github.com/storytold/photocraft) | 85,136 | Rust | 2026-09-30 | PhotoCraft: An open-source photo editor written from scratch in pure Rust |
| 2 | [boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5) | 63,970 | C++ | 2026-08-03 | Tool for automatic PS5 executables porting to Linux and Windows |
| 3 | [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 57,619 | Python | 2026-04-24 | 符合nature论文学术表达和科研绘图的Skill |
| 4 | [JustVugg/colibri](https://github.com/JustVugg/colibri) | 57,161 | C | 2026-07-01 | A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from N… |
| 5 | [storytold/craft-anything](https://github.com/storytold/craft-anything) | 54,029 | Rust | 2026-10-31 | Craft Anything: understand how any software works, and craft your own. |
| 6 | [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | 39,221 | Swift | 2026-06-12 | Free and open-source macOS menu bar toolkit. |
| 7 | [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly) | 38,584 | TypeScript | 2026-03-12 | Create polished demo videos without editing skills. Mac/Windows/Linux |
| 8 | [block/buzz](https://github.com/block/buzz) | 38,169 | Rust | 2026-03-06 | A hive mind communication platform |
| 9 | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | 37,564 | C# | 2026-09-29 | Free, open-source file converter. Convert 300+ formats offline by drag & drop — images, PDF, Word, Excel, PowerPoint, HWP/HWPX, video, audi… |
| 10 | [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | 36,425 | Python | 2026-09-18 | Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ langu… |
| 11 | [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm) | 34,858 | Rust | 2026-01-19 | Algorithm powering the For You feed on X |
| 12 | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | 33,727 | Python | 2026-06-18 | Unlimited OCR Works: Welcome the Era of One-shot Long-horizon Parsing. |
<!-- FRESH:END -->

## Trending by language

<!-- BY_LANGUAGE:START -->
### JavaScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react](https://github.com/react/react) | 251,506 | The library for web and native user interfaces. |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,214 | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| [vercel/next.js](https://github.com/vercel/next.js) | 144,061 | The React Framework |
| [Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code) | 129,782 | Coding articles to level up your development skills |
| [nodejs/node](https://github.com/nodejs/node) | 122,604 | Node.js JavaScript runtime ✨🐢🚀✨ |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 121,662 | JavaScript 3D Library. |
| [axios/axios](https://github.com/axios/axios) | 109,508 | Promise based HTTP client for the browser and node.js |

### Python

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [public-apis/public-apis](https://github.com/public-apis/public-apis) | 505,448 | A collective list of free APIs |
| [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 403,974 | :books: Freely available programming books |
| [vinta/awesome-python](https://github.com/vinta/awesome-python) | 340,955 | The definitive list that answers "I want to do X in Python, which tool should I use?" |
| [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 291,833 | Curated list of project-based tutorials |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 216,648 | A feature-rich command-line audio/video downloader |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | 133,324 | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 123,432 | Hunt down social media accounts by username across social networks |

### TypeScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 460,367 | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 374,103 | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| [microsoft/vscode](https://github.com/microsoft/vscode) | 194,552 | Visual Studio Code |
| [iptv-org/iptv](https://github.com/iptv-org/iptv) | 147,125 | Collection of publicly available IPTV channels from all over the world |
| [yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook) | 144,014 | Curated coding interview preparation materials for busy software engineers |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 137,671 | Virtual whiteboard for sketching hand-drawn like diagrams |
| [immich-app/immich](https://github.com/immich-app/immich) | 121,922 | High performance self-hosted photo and video management solution. |

### Go

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [avelino/awesome-go](https://github.com/avelino/awesome-go) | 200,409 | A curated list of awesome Go frameworks, libraries and software |
| [golang/go](https://github.com/golang/go) | 138,358 | The Go programming language |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 127,809 | Production-Grade Container Scheduling and Management |
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 112,087 | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |
| [fatedier/frp](https://github.com/fatedier/frp) | 111,198 | A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet. |

### Rust

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 165,852 | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 136,337 | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| [rust-lang/rust](https://github.com/rust-lang/rust) | 121,755 | Empowering everyone to build reliable and efficient software. |
| [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,856 | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| [denoland/deno](https://github.com/denoland/deno) | 109,141 | A modern runtime for JavaScript and TypeScript. |

### C

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [torvalds/linux](https://github.com/torvalds/linux) | 257,241 | Linux kernel source tree |
| [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 158,554 | Display and control your Android device |
| [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 142,541 | Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows |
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
