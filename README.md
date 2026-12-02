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
*Last updated: **2026-12-02 00:07 UTC** — repos with >100 stars, active in the last 7 days, no AI keywords detected.*

| # | Change | Repository | ⭐ Stars | Language | Description |
|--:|:------:|------------|--------:|----------|-------------|
| 1 | — | [public-apis/public-apis](https://github.com/public-apis/public-apis) | 502,450 | Python | A collective list of free APIs |
| 2 | — | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,827 | TypeScript | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| 3 | — | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,957 | Python | :books: Freely available programming books |
| 4 | — | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 373,167 | TypeScript | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| 5 | — | [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 342,333 | Unknown | A list of Free Software network services and web applications which can be hosted on your own servers |
| 6 | — | [vinta/awesome-python](https://github.com/vinta/awesome-python) | 338,421 | Python | The definitive list that answers "I want to do X in Python, which tool should I use?" |
| 7 | — | [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,823 | Python | Curated list of project-based tutorials |
| 8 | — | [torvalds/linux](https://github.com/torvalds/linux) | 257,464 | C | Linux kernel source tree |
| 9 | — | [react/react](https://github.com/react/react) | 253,023 | JavaScript | The library for web and native user interfaces. |
| 10 | — | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 212,177 | Python | A feature-rich command-line audio/video downloader |
| 11 | — | [avelino/awesome-go](https://github.com/avelino/awesome-go) | 197,091 | Go | A curated list of awesome Go frameworks, libraries and software |
| 12 | — | [microsoft/vscode](https://github.com/microsoft/vscode) | 195,976 | TypeScript | Visual Studio Code |
| 13 | — | [521xueweihan/HelloGitHub](https://github.com/521xueweihan/HelloGitHub) | 192,392 | Python | :octocat: 分享 GitHub 上有趣、入门级的开源项目。Share interesting, entry-level open source projects on GitHub. |
| 14 | — | [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 191,027 | Shell | 🙃 A delightful, community-driven framework for managing your zsh configuration. Built by 2,600+ contributors, with hundreds of plugins (git… |
| 15 | — | [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 186,631 | JavaScript | :books: 技术面试必备基础知识、Leetcode、计算机操作系统、计算机网络、系统设计 |
| 16 | — | [flutter/flutter](https://github.com/flutter/flutter) | 181,523 | Dart | Flutter makes it easy and fast to build beautiful apps for mobile and beyond |
| 17 | ↑ 1 | [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,126 | JavaScript | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| 18 | ↑ 1 | [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 161,892 | TypeScript | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| 19 | ↑ 1 | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 156,289 | C | Display and control your Android device |
| 20 | ↑ 1 | [iptv-org/iptv](https://github.com/iptv-org/iptv) | 145,107 | TypeScript | Collection of publicly available IPTV channels from all over the world |
| 21 | ↑ 1 | [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) | 144,603 | HTML | A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev |
| 22 | ↑ 1 | [vercel/next.js](https://github.com/vercel/next.js) | 143,903 | JavaScript | The React Framework |
| 23 | ↑ 1 | [ytdl-org/youtube-dl](https://github.com/ytdl-org/youtube-dl) | 141,715 | Python | Command-line program to download videos from YouTube.com and other video sites |
| 24 | ↑ 1 | [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 141,644 | C | Microsoft PowerToys is a collection of utilities that supercharge productivity and customization on Windows |
| 25 | ↑ 1 | [golang/go](https://github.com/golang/go) | 140,039 | Go | The Go programming language |
| 26 | ↑ 1 | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,705 | TypeScript | Virtual whiteboard for sketching hand-drawn like diagrams |
| 27 | ↑ 1 | [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,896 | Python | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| 28 | ↑ 1 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 132,524 | Rust | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| 29 | ↑ 1 | [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,466 | Go | Production-Grade Container Scheduling and Management |
| 30 | ↑ 1 | [react/react-native](https://github.com/react/react-native) | 127,036 | C++ | A framework for building native applications using React |
| 31 | ↑ 1 | [electron/electron](https://github.com/electron/electron) | 124,242 | C++ | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| 32 | ↑ 1 | [nodejs/node](https://github.com/nodejs/node) | 124,135 | JavaScript | Node.js JavaScript runtime ✨🐢🚀✨ |
| 33 | ↑ 1 | [rust-lang/rust](https://github.com/rust-lang/rust) | 122,769 | Rust | Empowering everyone to build reliable and efficient software. |
| 34 | ↑ 1 | [2dust/v2rayN](https://github.com/2dust/v2rayN) | 121,898 | C# | A GUI client for Windows, Linux and macOS, support Xray and sing-box and others |
| 35 | ↑ 1 | [godotengine/godot](https://github.com/godotengine/godot) | 121,293 | C++ | Godot Engine – Multi-platform 2D and 3D game engine |
| 36 | ↑ 1 | [immich-app/immich](https://github.com/immich-app/immich) | 120,636 | TypeScript | High performance self-hosted photo and video management solution. |
| 37 | ↑ 3 | [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 120,057 | Python | Hunt down social media accounts by username across social networks |
| 38 | — | [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac) | 120,008 | Swift |  This project is dedicated to collecting high-quality macOS software and organizing them systematically by different categories for easy s… |
| 39 | — | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 120,006 | JavaScript | JavaScript 3D Library. |
| 40 | ↑ 1 | [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,400 | Rust | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| 41 | ↑ 1 | [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 111,967 | Go | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |
| 42 | NEW | [fatedier/frp](https://github.com/fatedier/frp) | 110,928 | Go | A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet. |
| 43 | — | [axios/axios](https://github.com/axios/axios) | 109,489 | JavaScript | Promise based HTTP client for the browser and node.js |
| 44 | — | [denoland/deno](https://github.com/denoland/deno) | 109,091 | Rust | A modern runtime for JavaScript and TypeScript. |
| 45 | — | [ruanyf/weekly](https://github.com/ruanyf/weekly) | 109,086 | Unknown | 科技爱好者周刊，每周五发布 |
| 46 | — | [microsoft/terminal](https://github.com/microsoft/terminal) | 105,575 | C++ | The new Windows Terminal and the original Windows console host, all in the same place! |
| 47 | — | [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105,163 | Python | FastAPI framework, high performance, easy to learn, fast to code, ready for production |

*Change = positions moved in this list since the previous update; NEW = not in the previous update.*
<!-- TRENDING:END -->

## 🌱 New &amp; rising

Trending repositories **created in the past year** — the newcomers, without
the long-established giants.

<!-- FRESH:START -->
| # | Repository | ⭐ Stars | Language | Created | Description |
|--:|------------|--------:|----------|---------|-------------|
| 1 | [storytold/photocraft](https://github.com/storytold/photocraft) | 82,503 | Rust | 2026-09-30 | PhotoCraft: An open-source photo editor written from scratch in pure Rust |
| 2 | [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter) | 78,203 | HTML | 2026-09-07 | 高性价比人生指南: 长寿防病、急救、省钱理财、法律红线、失业与工伤、医保社保、恋爱婚育、怀孕育儿、创业与做平台合规、出国与技能。每条写明成本、收益、证据等级和原始出处，只引期刊论文与官方文件。 |
| 3 | [boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5) | 63,546 | C++ | 2026-08-03 | Tool for automatic PS5 executables porting to Linux and Windows |
| 4 | [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills) | 55,755 | Python | 2026-04-24 | 符合nature论文学术表达和科研绘图的Skill |
| 5 | [JustVugg/colibri](https://github.com/JustVugg/colibri) | 54,230 | C | 2026-07-01 | A hierarchical inference engine for frontier MoE models: hot experts on the GPU (CUDA, Vulkan), warm ones in RAM, cold ones streamed from N… |
| 6 | [storytold/craft-anything](https://github.com/storytold/craft-anything) | 46,921 | Rust | 2026-10-31 | Craft Anything: understand how any software works, and craft your own. |
| 7 | [anthropics/financial-services](https://github.com/anthropics/financial-services) | 41,630 | Python | 2026-02-23 | No description provided. |
| 8 | [block/buzz](https://github.com/block/buzz) | 37,864 | Rust | 2026-03-06 | A hive mind communication platform |
| 9 | [webadderallorg/Recordly](https://github.com/webadderallorg/Recordly) | 37,790 | TypeScript | 2026-03-12 | Create polished demo videos without editing skills. Mac/Windows/Linux |
| 10 | [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | 37,233 | Swift | 2026-06-12 | Free and open-source macOS menu bar toolkit. |
| 11 | [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | 36,109 | Python | 2026-09-18 | Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ langu… |
| 12 | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | 33,123 | C# | 2026-09-29 | Free, open-source file converter. Convert 263 formats offline by drag & drop — images, PDF, Word, Excel, PowerPoint, HWP/HWPX, video, audio… |
| 13 | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | 33,019 | Python | 2026-06-18 | Unlimited OCR Works: Welcome the Era of One-shot Long-horizon Parsing. |
| 14 | [floci-io/floci](https://github.com/floci-io/floci) | 32,268 | Java | 2026-02-18 | Light, fluffy, and always free - The AWS Local Emulator alternative |
<!-- FRESH:END -->

## Trending by language

<!-- BY_LANGUAGE:START -->
### Python

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [public-apis/public-apis](https://github.com/public-apis/public-apis) | 502,450 | A collective list of free APIs |
| [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | 402,957 | :books: Freely available programming books |
| [vinta/awesome-python](https://github.com/vinta/awesome-python) | 338,421 | The definitive list that answers "I want to do X in Python, which tool should I use?" |
| [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | 290,823 | Curated list of project-based tutorials |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | 212,177 | A feature-rich command-line audio/video downloader |
| [521xueweihan/HelloGitHub](https://github.com/521xueweihan/HelloGitHub) | 192,392 | :octocat: 分享 GitHub 上有趣、入门级的开源项目。Share interesting, entry-level open source projects on GitHub. |
| [ytdl-org/youtube-dl](https://github.com/ytdl-org/youtube-dl) | 141,715 | Command-line program to download videos from YouTube.com and other video sites |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | 132,896 | 《Hello 算法》：动画图解、一键运行的数据结构与算法教程。支持简中、繁中、English、日本語，提供 Python, Java, C++, C, C#, JS, Go, Swift, Rust, Ruby, Kotlin, TS, Dart 等代码实现 |
| [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | 120,057 | Hunt down social media accounts by username across social networks |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | 105,163 | FastAPI framework, high performance, easy to learn, fast to code, ready for production |

### JavaScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react](https://github.com/react/react) | 253,023 | The library for web and native user interfaces. |
| [CyC2018/CS-Notes](https://github.com/CyC2018/CS-Notes) | 186,631 | :books: 技术面试必备基础知识、Leetcode、计算机操作系统、计算机网络、系统设计 |
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | 175,126 | The most popular HTML, CSS, and JavaScript framework for developing responsive, mobile first projects on the web. |
| [vercel/next.js](https://github.com/vercel/next.js) | 143,903 | The React Framework |
| [nodejs/node](https://github.com/nodejs/node) | 124,135 | Node.js JavaScript runtime ✨🐢🚀✨ |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 120,006 | JavaScript 3D Library. |
| [axios/axios](https://github.com/axios/axios) | 109,489 | Promise based HTTP client for the browser and node.js |

### TypeScript

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | 459,827 | freeCodeCamp.org's open-source codebase and curriculum. Learn math, programming, and computer science for free. |
| [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | 373,167 | Interactive roadmaps, guides and other educational content to help developers grow in their careers. |
| [microsoft/vscode](https://github.com/microsoft/vscode) | 195,976 | Visual Studio Code |
| [clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | 161,892 | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| [iptv-org/iptv](https://github.com/iptv-org/iptv) | 145,107 | Collection of publicly available IPTV channels from all over the world |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | 136,705 | Virtual whiteboard for sketching hand-drawn like diagrams |
| [immich-app/immich](https://github.com/immich-app/immich) | 120,636 | High performance self-hosted photo and video management solution. |

### Go

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [avelino/awesome-go](https://github.com/avelino/awesome-go) | 197,091 | A curated list of awesome Go frameworks, libraries and software |
| [golang/go](https://github.com/golang/go) | 140,039 | The Go programming language |
| [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes) | 129,466 | Production-Grade Container Scheduling and Management |
| [microsoft/TypeScript](https://github.com/microsoft/TypeScript) | 111,967 | TypeScript is a superset of JavaScript that compiles to clean JavaScript output. |
| [fatedier/frp](https://github.com/fatedier/frp) | 110,928 | A fast reverse proxy to help you expose a local server behind a NAT or firewall to the internet. |

### C++

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [react/react-native](https://github.com/react/react-native) | 127,036 | A framework for building native applications using React |
| [electron/electron](https://github.com/electron/electron) | 124,242 | :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS |
| [godotengine/godot](https://github.com/godotengine/godot) | 121,293 | Godot Engine – Multi-platform 2D and 3D game engine |
| [microsoft/terminal](https://github.com/microsoft/terminal) | 105,575 | The new Windows Terminal and the original Windows console host, all in the same place! |

### Rust

| Repository | ⭐ Stars | Description |
|------------|--------:|-------------|
| [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 132,524 | An open-source remote desktop application designed for self-hosting, as an alternative to TeamViewer. |
| [rust-lang/rust](https://github.com/rust-lang/rust) | 122,769 | Empowering everyone to build reliable and efficient software. |
| [tauri-apps/tauri](https://github.com/tauri-apps/tauri) | 113,400 | Build smaller, faster, and more secure desktop and mobile applications with a web frontend. |
| [denoland/deno](https://github.com/denoland/deno) | 109,091 | A modern runtime for JavaScript and TypeScript. |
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
