<p align="center"><img src="./avatar-dots.svg" width="200" height="200" alt="Profile Avatar" /></p>

<div align="center">

<img src="assets/header.svg" width="100%" alt="Header Banner" />

# Systems & AI Infrastructure Engineer · Open-Source Maintainer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ojas_Sugur-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ojas-sugur-769a43375/)
[![GitHub](https://img.shields.io/badge/GitHub-ojassug-111827?style=flat-square&logo=github&logoColor=white)](https://github.com/ojassug)
[![Email](https://img.shields.io/badge/Email-ojas.sugur%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ojas.sugur@gmail.com)
[![Status](https://img.shields.io/badge/Status-Available_for_High--Impact_Roles-059669?style=flat-square)](https://www.linkedin.com/in/ojas-sugur-769a43375/)

<p align="center">
  <strong>Specializing in deterministic developer tooling, CI test intelligence, and verifiable AI systems.</strong><br/>
  Building zero-dependency static graph engines, context optimization proxies, human-gated agent workflows, and C++ graph algorithms designed for reproducible, zero-drift execution.
</p>

---

</div>

### 📌 Metadata & Focus

- 🔭 **Current Role:** Systems & AI Infrastructure Engineer / Open-Source Maintainer
- ⚙️ **Actively Building:** [Trommel](https://github.com/trommelci/trommel) (open-source CI test-selection engine — M1 static graph engine complete, M2 dynamic recording underway)
- 📦 **Recently Shipped:** [TokenDamper v2.0.0](https://github.com/ojassug/TokenDamper) (deterministic context optimization CLI/MCP/Gateway on [npm](https://www.npmjs.com/package/tokendamper)) · [Attest](https://github.com/ojassug/Attest) (healthcare prior-authorization multi-agent system)
- 🤝 **Open Source:** Upstream contributions in [mesa/mesa](https://github.com/mesa/mesa/pull/5098), [allenjoseph05/pithio](https://github.com/allenjoseph05/pithio/pull/14), and [mesa/mesa-examples](https://github.com/mesa/mesa-examples/issues/573)
- 🎯 **Technical Focus:** CI Test Intelligence · Static Analysis & Module Resolution · AI Developer Tooling · Graph Algorithms · Offline Verification

---

### 🚀 Proof of Work & Featured Flagship Projects

| Repository / Project | Role & Focus | Tech Stack | Key Metrics / Architecture Highlights |
| :--- | :--- | :--- | :--- |
| **[Trommel](https://github.com/trommelci/trommel)** | Creator & Maintainer<br/>*CI Test Intelligence* | `TypeScript`<br/>`Node.js >= 22.18`<br/>`SMAP v0 Binary`<br/>`Vitest` | Pre-release CI test-selection engine built around content-addressed closure equality where uncertainty widens the run set rather than risking silent escapes. **M1 complete**: zero-dependency git-object pipeline, custom TS/JS import lexer (12 import forms), union module resolver (`TypeScript`/`Vite`/`Jest`), npm/pnpm/yarn lockfile parsers, CSR reverse-BFS selector, cross-OS binary **SMAP v0** format, and golden-graph verification against TypeScript 6.0.3 across 6 OSS repos. **M2 underway** (`1,821` tests across 76 files; record core & shard merge landed in [#51](https://github.com/trommelci/trommel/pull/51)); paired with [trommel-corpus](https://github.com/trommelci/trommel-corpus) archiving CI history across 25 repos. |
| **[TokenDamper](https://github.com/ojassug/TokenDamper)** | Creator & Maintainer<br/>*Context Optimization Engine* | `TypeScript`<br/>`Node.js`<br/>`MCP Protocol`<br/>`Tree-sitter` · `Vitest` | Deterministic, zero-runtime-dependency context optimization engine (`CLI`, local HTTP `Gateway`, and `MCP` stdio server) shipped at **v2.0.0** on [npm](https://www.npmjs.com/package/tokendamper) alongside optional [`tokendamper-deep`](https://github.com/ojassug/TokenDamper/blob/main/packages/deep/README.md) for C/C#. Pairs imperative constraint preservation and 0/1 knapsack pruning with AST-aware elision, SHA-256 provenance markers, and byte-exact fail-open fallback (**504/504** corpus rows byte-identical; **1,283** tests across 119 files; 4 closed audits). |
| **[Attest](https://github.com/ojassug/Attest)** | Creator & Architect<br/>*Healthcare Prior-Auth Agent* | `Python 3.12`<br/>`Strands Agents`<br/>`Google Gemini`<br/>`Streamlit` · `Pytest` | Multi-agent system handling the prior-authorization lifecycle end-to-end: structures clinical notes, routes payer policy packs, matches criteria with a deterministic verbatim evidence verifier (**30/30** verdicts, **39/39** verbatim spans), and drafts appeals behind two `BeforeToolCallEvent.interrupt` clinician approval gates. Replays **380** tests offline from recorded cassettes (`--offline`, no API key/AWS account) and runs live at [attest.streamlit.app](https://attest.streamlit.app). |
| **[SeamCraft](https://github.com/ojassug/SeamCraft)** | Creator & Engine Developer<br/>*Computational Graphics* | `C++17`<br/>`SFML 3.0.2`<br/>`GCC 16 (UCRT64)`<br/>`tinyfiledialogs` | Interactive desktop application (Milestone 6 complete) for content-aware image resizing. Computes 2D Sobel gradient energy maps, builds deterministic pixel DAGs, and solves global minimum-energy vertical seams via min-heap Dijkstra with live overlay visualization, continuous auto-carving, and sequential PNG export. |

---

### 🤝 Open-Source Contributions

| Repository | Contribution | Scope & Verification |
| :--- | :--- | :--- |
| **[mesa/mesa](https://github.com/mesa/mesa)** | **Merged PR [#5098](https://github.com/mesa/mesa/pull/5098)** *(closes [#5048](https://github.com/mesa/mesa/issues/5048))* | Fixed `SolaraViz` `model_params` validation in `mesa/visualization/solara_viz.py` to reject only raw `solara.Element` widgets rather than blocking non-primitive fixed values (`tuple`, `list`, `None`, custom objects). Updated reset-contract docstrings and added regression tests (`3,126` passing). |
| **[allenjoseph05/pithio](https://github.com/allenjoseph05/pithio)** | **Merged PR [#14](https://github.com/allenjoseph05/pithio/pull/14)** *(closes [#5](https://github.com/allenjoseph05/pithio/issues/5))* | Hardened both `install.sh` (POSIX `sh`, `sha256sum` / `shasum -a 256`) and `install.ps1` (PowerShell 5.1, `Get-FileHash`) to verify downloaded archives against release `SHA256SUMS` before extraction and fail closed with zero leftover files across Linux x64/ARM, macOS, and Windows CI. |
| **[mesa/mesa-examples](https://github.com/mesa/mesa-examples)** | **Issue [#573](https://github.com/mesa/mesa-examples/issues/573)** *(open)* & **PR [#569](https://github.com/mesa/mesa-examples/pull/569)** verification | Audited and filed minimal reproductions for initial-model vs. control-default mismatches across 7 Solara example apps; verified seeded RNG reproducibility locally for `hotelling_law` (`28` tests passing). |

---

### 💻 System Specifications

| Component | Target / Environment |
| :--- | :--- |
| **Identity** | `ojassug` (Ojas Sugur) |
| **Role & Status** | Systems & AI Infrastructure Engineer · *Available for high-impact roles* |
| **Core Focus** | CI Test Intelligence • AI Developer Tooling • Static Analysis & Graph Engines |
| **Workstation OS** | Arch Linux x86_64 / Windows 11 (UCRT64) |
| **Runtime & Toolchain** | Node.js 22+ • Python 3.12 • GCC 16 (UCRT64, C++17) |
| **AI & Cloud Platforms** | Strands Agents SDK • Google Gemini • AWS • Microsoft Azure • Docker |
| **Databases & Formats** | PostgreSQL • Oracle SQL • Redis • Content-Addressed Binary (SMAP v0) |
| **Reliability Gate** | Zero-drift deterministic builds & offline cassette/golden-graph verification |

---

### 🛠️ Curated Tech Stack

<div align="center">

| Domain | Technologies & Tooling |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-111827?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B17-111827?style=flat-square&logo=c%2B%2B&logoColor=white) ![C](https://img.shields.io/badge/C-111827?style=flat-square&logo=c&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-111827?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-111827?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-111827?style=flat-square&logo=datagrip&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-111827?style=flat-square&logo=gnubash&logoColor=white) |
| **Cloud & Infrastructure** | ![AWS](https://img.shields.io/badge/AWS-111827?style=flat-square&logo=amazonwebservices&logoColor=white) ![Azure](https://img.shields.io/badge/Microsoft_Azure-111827?style=flat-square&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-111827?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-111827?style=flat-square&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/Git-111827?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux_POSIX-111827?style=flat-square&logo=linux&logoColor=white) |
| **Databases & Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111827?style=flat-square&logo=postgresql&logoColor=white) ![Oracle SQL](https://img.shields.io/badge/Oracle_SQL-111827?style=flat-square&logo=oracle&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-111827?style=flat-square&logo=redis&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic_v2-111827?style=flat-square&logo=pydantic&logoColor=white) |
| **AI & Core Tooling** | ![Node.js](https://img.shields.io/badge/Node.js-111827?style=flat-square&logo=nodedotjs&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-111827?style=flat-square&logo=googlegemini&logoColor=white) ![Strands Agents](https://img.shields.io/badge/Strands_Agents-111827?style=flat-square) ![MCP Protocol](https://img.shields.io/badge/MCP_Protocol-111827?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![Tree-sitter](https://img.shields.io/badge/Tree--sitter-111827?style=flat-square) ![SFML](https://img.shields.io/badge/SFML_3-111827?style=flat-square&logo=sfml&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-111827?style=flat-square&logo=streamlit&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-111827?style=flat-square&logo=vitest&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-111827?style=flat-square&logo=pytest&logoColor=white) |

</div>

---

### 📊 GitHub Activity & Metrics

<div align="center">

<a href="https://github.com/ojassug">
  <img src="https://streak-stats.demolab.com/?user=ojassug&theme=tokyonight&hide_border=true&background=0d1117&ring=7aa2f7&fire=7aa2f7&currStreakNum=c0caf5&sideNums=c0caf5&sideLabels=7aa2f7&currStreakLabel=7aa2f7" alt="GitHub Contributions & Streak" width="70%" />
</a>

<br/><br/>

[![Profile Views](https://komarev.com/ghpvc/?username=ojassug&color=7aa2f7&style=flat-square&label=Profile+Views)](https://github.com/ojassug)
[![Public Repos](https://img.shields.io/badge/Public_Repos-6-111827?style=flat-square&logo=github&logoColor=white)](https://github.com/ojassug?tab=repositories)
[![Followers](https://img.shields.io/github/followers/ojassug?label=Followers&style=flat-square&logo=github&logoColor=white&labelColor=111827&color=1f2937)](https://github.com/ojassug?tab=followers)
[![Code Frequency](https://img.shields.io/badge/Commits-Active-059669?style=flat-square&logo=git&logoColor=white)](https://github.com/ojassug)

</div>

---

### 📬 Connect & Collaborate

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ojas-sugur-769a43375/)
&nbsp;
[![Email](https://img.shields.io/badge/Email-ojas.sugur%40gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:ojas.sugur@gmail.com)
&nbsp;
[![GitHub](https://img.shields.io/badge/GitHub-ojassug-111827?style=flat-square&logo=github&logoColor=white)](https://github.com/ojassug)

```
"Deterministic execution, zero-drift contracts, offline-first reliability."
```

</div>
