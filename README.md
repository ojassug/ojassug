<p align="center"><img src="./avatar-dots.svg" width="200" height="200" alt="Profile Avatar" /></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg"><img src="./assets/header-light.svg" width="100%" alt="Ojas Sugur"></picture></p>

<p align="center">
<strong>Systems and AI infrastructure engineer. Open-source maintainer.</strong><br>
I build developer tools that give the same answer every time: test selection, context optimization, and agents with a human in the loop.
</p>

<p align="center">
<a href="https://www.linkedin.com/in/ojas-sugur-769a43375/">LinkedIn</a> &nbsp;/&nbsp;
<a href="mailto:ojas.sugur@gmail.com">Email</a> &nbsp;/&nbsp;
<a href="https://www.npmjs.com/package/tokendamper">npm</a> &nbsp;/&nbsp;
Available for high-impact roles
</p>

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/trommelci/trommel"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/trommel-dark.svg"><img src="./assets/trommel-light.svg" width="100%" alt="Dependency graph where one changed file selects only what it can reach"></picture></a>
<h3><a href="https://github.com/trommelci/trommel">Trommel</a></h3>
<p>Picks which CI tests to run from what changed. When it is unsure, it runs more tests instead of risking a missed failure.</p>
<p>The static graph engine is complete and checked against TypeScript 6.0.3 on 6 open-source repos. Dynamic recording is in progress.</p>
<p><sub>TypeScript, Node.js 22, Vitest</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ojassug/TokenDamper"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/tokendamper-dark.svg"><img src="./assets/tokendamper-light.svg" width="100%" alt="Noisy signal damped to flat lines while one line passes through unchanged"></picture></a>
<h3><a href="https://github.com/ojassug/TokenDamper">TokenDamper</a></h3>
<p>Trims the context sent to language models, and gives the same output for the same input every time. If anything fails, your original text goes through untouched.</p>
<p>v2.0.0 is on <a href="https://www.npmjs.com/package/tokendamper">npm</a> as a CLI, a local HTTP gateway and an MCP server.</p>
<p><sub>TypeScript, Node.js, Tree-sitter, MCP</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ojassug/Attest"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/attest-dark.svg"><img src="./assets/attest-light.svg" width="100%" alt="Many lines of evidence passing through two approval gates"></picture></a>
<h3><a href="https://github.com/ojassug/Attest">Attest</a></h3>
<p>Handles healthcare prior authorization from clinical note to appeal. Every piece of evidence is quoted word for word, and a clinician approves at two gates.</p>
<p>Try the <a href="https://attest.streamlit.app">live demo</a>, or replay it offline with no API key.</p>
<p><sub>Python 3.12, Strands Agents, Gemini, Streamlit</sub></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/ojassug/SeamCraft"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/seamcraft-dark.svg"><img src="./assets/seamcraft-light.svg" width="100%" alt="Energy field drawn in dots with two minimum-energy seams"></picture></a>
<h3><a href="https://github.com/ojassug/SeamCraft">SeamCraft</a></h3>
<p>Resizes images on the desktop by removing the paths that matter least, so the subject keeps its shape.</p>
<p>Shows each seam live as it carves, and exports to PNG.</p>
<p><sub>C++17, SFML 3</sub></p>
</td>
</tr>
</table>

<details>
<summary><strong>Engineering notes</strong></summary>

**Trommel**
- Compares content-addressed dependency closures, and widens the run set whenever a result is uncertain.
- Milestone 1: zero-dependency git-object pipeline, custom TS/JS import lexer (12 import forms), module resolver for TypeScript, Vite and Jest, lockfile parsers for npm, pnpm and yarn, reverse-BFS selector, and SMAP v0, a binary format that works across operating systems.
- Milestone 2: the record core and shard merge landed in [trommel#51](https://github.com/trommelci/trommel/pull/51). 1,821 tests across 76 files.
- [trommel-corpus](https://github.com/trommelci/trommel-corpus) archives CI history from 25 repos.

**TokenDamper**
- Preserves imperative constraints, prunes with a 0/1 knapsack, elides code by syntax tree, and marks provenance with SHA-256.
- Zero runtime dependencies. The byte-exact fallback holds on 504 of 504 corpus rows. 1,283 tests across 119 files.
- [tokendamper-deep](https://github.com/ojassug/TokenDamper/blob/main/packages/deep/README.md) adds optional C and C# support.

**Attest**
- Structures clinical notes, routes payer policy packs, matches criteria, and drafts appeals.
- A deterministic verifier checks evidence: 30 of 30 verdicts and 39 of 39 verbatim spans.
- 380 tests replay offline from recorded cassettes.

**SeamCraft**
- Builds Sobel energy maps and pixel graphs, then finds the global minimum-energy vertical seam with min-heap Dijkstra.

</details>

## Open source

| Project | Contribution |
| :--- | :--- |
| [mesa](https://github.com/mesa/mesa) | Merged [#5098](https://github.com/mesa/mesa/pull/5098): `SolaraViz` now accepts fixed values such as tuples, lists and `None` in `model_params`, and rejects only raw Solara elements. |
| [pithio](https://github.com/allenjoseph05/pithio) | Merged [#14](https://github.com/allenjoseph05/pithio/pull/14): both installers verify downloads against `SHA256SUMS` before extracting, and leave no files behind if the check fails. |
| [mesa-examples](https://github.com/mesa/mesa-examples) | Opened [#573](https://github.com/mesa/mesa-examples/issues/573): 7 example apps start with a different model than their controls show. Also verified the seeded-RNG fix in [#569](https://github.com/mesa/mesa-examples/pull/569). |

## Toolbox

| Area | Tools |
| :--- | :--- |
| **Languages** | Python, TypeScript, C++17, C, Java, SQL, Bash |
| **AI** | Strands Agents, Google Gemini, MCP, Tree-sitter, Pydantic |
| **Infrastructure** | AWS, Azure, Docker, GitHub Actions, Linux |
| **Data** | PostgreSQL, Oracle SQL, Redis |
| **Testing and UI** | Vitest, Pytest, Streamlit, SFML |

## Activity

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=ojassug&amp;hide_border=true&amp;background=0d1117&amp;ring=dcdaf5&amp;fire=ff6f5e&amp;currStreakNum=dcdaf5&amp;sideNums=dcdaf5&amp;currStreakLabel=dcdaf5&amp;sideLabels=9a97c4&amp;dates=9a97c4&amp;stroke=9a97c4"><img src="https://streak-stats.demolab.com/?user=ojassug&amp;hide_border=true&amp;background=ffffff&amp;ring=2f2a86&amp;fire=d9483b&amp;currStreakNum=2f2a86&amp;sideNums=2f2a86&amp;currStreakLabel=2f2a86&amp;sideLabels=6b68a0&amp;dates=6b68a0&amp;stroke=6b68a0" width="70%" alt="GitHub contributions and streak"></picture>
</p>
