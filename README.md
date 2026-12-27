<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/frontispiece-dark.webp" />
    <source media="(prefers-color-scheme: dark)" srcset="assets/frontispiece-dark-loop.webp" />
    <source media="(prefers-color-scheme: light)" srcset="assets/frontispiece-light.webp" />
    <img src="assets/frontispiece-light.webp" width="100%" alt="Plate I, The Observatory. An engraving of an engineer's observatory workshop: a long wooden bench holds a cable switchboard, a clockwork core with a glowing teal orb wired to every instrument, a seismograph drum, a magnifier and brass gauges, under tall arched windows and a domed telescope. Lettered: Celalettin Durğaç. Instruments for AI agents: MCP servers, context linters and small, sharp CLIs. TypeScript, Go, Rust, Python." />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg" />
    <img src="assets/header-light.svg" width="100%" alt="Celalettin Durğaç. Instruments for AI agents, from Türkiye. A typing line cycles through: building MCP servers that give agents their hands; linting the files agents read on every turn; measuring what AI agents do to a codebase; small, sharp CLIs in TypeScript, Go, Rust and Python; open source, zero dependencies, CI on every push." />
  </picture>
</p>

<p align="center">
  Computer programmer and IT specialist<br/>
  <sub><i>Plate I: The Observatory.</i> Instruments for AI agents: MCP servers, context linters and small, sharp CLIs.</sub>
</p>

<p align="center">
  <a href="https://celaldrg.github.io">celaldrg.github.io</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/celaldrg/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/celaldrg?tab=repositories">All repositories</a>
</p>

<p align="center">
  <sub><b>Plates</b> &nbsp;
  <a href="#ii-the-switchboard">II. The Switchboard</a> ·
  <a href="#iii-the-proofreaders-desk">III. The Proofreader's Desk</a> ·
  <a href="#iv-the-seismograph">IV. The Seismograph</a> ·
  <a href="#v-the-tool-roll">V. The Tool Roll</a></sub>
</p>

---

I'm a computer programmer and IT specialist from Türkiye. I build small, sharp developer tools:
MCP servers for AI agents and CLIs that catch problems before they ship. An agent is only as good
as what it is wired to and what it reads every turn, so most of my tools sit at those two seams:
the MCP servers and configs that give an agent its hands, and the instruction files that give it
its context. The rest measure what agents actually do to a codebase, plus the everyday CLIs I
reach for myself. Each one is a single binary or a zero-dependency package, with CI on every push
and real example output in its README.

<p align="center">
  <a href="https://github.com/celaldrg?tab=repositories">
    <img src="assets/showcase.webp" width="100%" alt="A slow slideshow of the cover art for eight of the tools: mcpaudit, hooklint, ctxlint, agentprs, turkiye-mcp, mcptax, aiblame and subagentlint." />
  </a>
</p>

<p align="center"><sub><i>The instruments, in motion:</i> mcpaudit · hooklint · ctxlint · agentprs · turkiye-mcp · mcptax · aiblame · subagentlint</sub></p>

## Flagship: Formpull

<p align="center">
  <a href="https://github.com/celaldrg/formpull">
    <img src="https://raw.githubusercontent.com/celaldrg/formpull/main/assets/banner.webp" width="100%" alt="Formpull — Open-Source Push/Pull 3D Modeler" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/celaldrg/formpull"><b>Formpull</b></a>
  &nbsp;·&nbsp;
  <a href="https://celaldrg.github.io/formpull/">Try the live browser demo</a>
</p>

**[Formpull](https://github.com/celaldrg/formpull)** is a fast, open-source SketchUp-style push/pull 3D modeler powered by a pure Rust B-Rep kernel. Draw planar faces, push or pull them into solids, cut real through-openings, import native SketchUp (`.skp`) files, and export STL, OBJ, glTF and DXF. It runs in the browser with no install ([live demo](https://celaldrg.github.io/formpull/)) and as a desktop app on Linux, macOS and Windows.

## The Instruments at a Glance

<p align="center"><sub>All 38 tools: the Formpull flagship above, plus 37 in four sectors. Each strip opens its plate below.</sub></p>

<p align="center"><a href="#ii-the-switchboard"><img src="assets/sector-01.svg" width="100%" alt="Sector 01: MCP, what an agent is wired to. 10 tools: mcpaudit, mcpdiff, mcptax, toolrank, schemafit, mcpprobe, mcpblint, mcpsnap, mcpshake, turkiye-mcp. Opens Plate II, The Switchboard." /></a></p>

<p align="center"><sub>Every MCP server is a cable plugged into the agent. These tools check what is on the other end:<br/>its config, its schema, its cost in tokens, and whether it is the right one for the job.</sub></p>

<p align="center"><a href="#iii-the-proofreaders-desk"><img src="assets/sector-02.svg" width="100%" alt="Sector 02: Instruction files, what an agent reads. 9 tools: ctxlint, skillcheck, subagentlint, hooklint, permlint, a2alint, llmslint, invisigrep, tokmap. Opens Plate III, The Proofreader's Desk." /></a></p>

<p align="center"><sub>An agent reads its instruction files on every turn, and believes them.<br/>These linters check those files against the real repo: stale paths, hidden characters, broken links, token weight.</sub></p>

<p align="center"><a href="#iv-the-seismograph"><img src="assets/sector-03.svg" width="100%" alt="Sector 03: Git, what an agent leaves behind. 3 tools: agentprs, aiblame, aichurn. Opens Plate IV, The Seismograph." /></a></p>

<p align="center"><sub>Agents now write a real share of the code. These tools read git history to measure it:<br/>who wrote today’s lines, how fast agent code gets rewritten, and how agents’ pull requests fare.</sub></p>

<p align="center"><a href="#v-the-tool-roll"><img src="assets/sector-04.svg" width="100%" alt="Sector 04: Everyday CLIs. 15 tools: shush, undoguard, flakehound, dumpveil, testsift, envguard, lockdiff, certpeek, todoage, csvglance, turkcekit, realdeps, settingstack, tailnames, agentattic. Opens Plate V, The Tool Roll." /></a></p>

<p align="center"><sub>Not every instrument is for agents. Small, single-purpose CLIs for the everyday parts of the job:<br/>an undo button for agents, backups of agent sessions, flaky tests, PII in database dumps, test selection, hallucinated packages, editor settings, tailnet DNS, secrets, env files, lockfiles, certificates, old TODOs, CSVs and Turkish text.</sub></p>

## II. The Switchboard

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-switchboard-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-switchboard-light.svg" />
    <img src="assets/divider-switchboard-light.svg" width="100%" alt="MCP servers, configs, schemas, token cost" />
  </picture>
</p>

<p align="center">
  <img src="assets/plate-2-switchboard.webp" width="100%" alt="Plate II, The Switchboard. An engraving of a brass patch-panel switchboard: a hand plugs a braided cable into one of many jacks, and cables run from both panels into a clockwork core with a glowing teal orb. A pressure gauge sits on top and a padlock hangs from one side." />
</p>

<p align="center"><sub><b>Plate II: The Switchboard.</b> Every MCP server is a cable plugged into the agent.<br/>These tools check what is on the other end: its config, its schema, its cost in tokens, and whether it is the right one for the job.</sub></p>

| Repository | Language |
|---|---|
| **[mcpaudit](https://github.com/celaldrg/mcpaudit)**: Audit MCP configs (.mcp.json, Cursor, VS Code, Gemini, Claude Desktop) for hardcoded secrets, unpinned npx/uvx/docker servers, plain-HTTP remotes and broken entries. Zero-dep TypeScript CLI + CI gate. | TypeScript |
| **[mcpdiff](https://github.com/celaldrg/mcpdiff)**: Catch breaking changes in MCP server tool schemas: diff two tools/list snapshots, fail CI on breaking changes. Zero-dependency Go CLI. | Go |
| **[mcptax](https://github.com/celaldrg/mcptax)**: What does your MCP server cost an agent's context window? Per-tool token estimates, bloat warnings and a CI budget gate. TypeScript, zero deps. | TypeScript |
| **[toolrank](https://github.com/celaldrg/toolrank)**: Rank MCP tools/list against a natural-language task with keyword heuristics (no LLM) | Go |
| **[schemafit](https://github.com/celaldrg/schemafit)**: Will your JSON Schema survive strict mode? Check schemas, tool arrays and MCP tools/list against OpenAI Structured Outputs and Claude strict tool use before the API returns a 400; `fix` rewrites them. Zero-dep Go CLI. | Go |
| **[mcpprobe](https://github.com/celaldrg/mcpprobe)**: Start a stdio MCP server the way MCP 2026-07-28 (`server/discover`) and 2025-11-25 (`initialize`) clients do and see what breaks: protocol era, stdout noise, missing cache hints, tool shape, unknown-method and shutdown behaviour. Never calls tools. Zero-dep Python CLI. | Python |
| **[mcpblint](https://github.com/celaldrg/mcpblint)**: Lint MCP Bundles (.mcpb, formerly .dxt) before anyone installs them: strict manifest checks for every spec version, `mcp_config` vs `user_config` wiring, leaked keys and `.env` files, missing entry points and unbundled deps, for a folder or a packed archive. Zero-dep Go CLI. | Go |
| **[mcpsnap](https://github.com/celaldrg/mcpsnap)**: Snapshot tests for MCP servers: record a real stdio session once, replay it on every change and fail when tool descriptions, schemas, results or errors drift, or a stray print hits stdout. Tools matched by name, `--ignore` paths, `--update`. Zero-dep Rust CLI. | Rust |
| **[mcpshake](https://github.com/celaldrg/mcpshake)**: Property-based tests for MCP servers: call every tool with schema-generated valid and invalid arguments and catch crashes, hangs, stdout noise, leaked stack traces and `outputSchema` lies, with the exact arguments that broke it. Restarts the server and keeps going; skips destructive tools. Zero-dep Python CLI. | Python |
| **[turkiye-mcp](https://github.com/celaldrg/turkiye-mcp)**: MCP server for Türkiye: TCMB exchange rates, AFAD/Kandilli earthquakes, holidays & business days, IBAN/TCKN/VKN validation, provinces, prayer times, weather. No API keys. | TypeScript |

## III. The Proofreader's Desk

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-proofreader-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-proofreader-light.svg" />
    <img src="assets/divider-proofreader-light.svg" width="100%" alt="AGENTS.md, CLAUDE.md, skills, hooks, llms.txt" />
  </picture>
</p>

<p align="center">
  <img src="assets/plate-3-proofreading-desk.webp" width="100%" alt="Plate III, The Proofreader's Desk. An engraving of a desk covered in manuscript stacks and an unrolled scroll: a magnifying lens on an articulated arm reads one stack, a balance scale weighs a few pages against brass weights, and a teal pen beside an inkwell marks the margin." />
</p>

<p align="center"><sub><b>Plate III: The Proofreader's Desk.</b> An agent reads its instruction files on every turn, and believes them.<br/>These linters proofread those files against the real repo: stale paths, hidden characters, broken links, and pages that weigh too many tokens.</sub></p>

| Repository | Language |
|---|---|
| **[ctxlint](https://github.com/celaldrg/ctxlint)**: Lint AGENTS.md, CLAUDE.md, .cursorrules and copilot-instructions.md against your real repo: stale paths, missing scripts, leaked secrets, token bloat. Zero-dependency Python CLI. | Python |
| **[skillcheck](https://github.com/celaldrg/skillcheck)**: Lint Agent Skills (SKILL.md folders) before Claude Code, Codex, Cursor or Copilot loads them: name and description rules, strict frontmatter, broken file links, context-size warnings. Zero dependencies. | Python |
| **[subagentlint](https://github.com/celaldrg/subagentlint)**: Lint Claude Code subagent files (.claude/agents) before they fail silently: frontmatter typos, missing descriptions, duplicate names, broken hook scripts, description token budget. Zero-dependency Python CLI. | Python |
| **[hooklint](https://github.com/celaldrg/hooklint)**: Lint Claude Code hooks (settings.json, plugin hooks.json) before they silently fail: unknown events, case-sensitive matchers that match nothing, missing scripts, PreToolUse guards that exit 1 and never block. Rust, zero deps. | Rust |
| **[permlint](https://github.com/celaldrg/permlint)**: Lint Claude Code permission rules (allow/ask/deny in .claude/settings.json) before they let too much through: single-slash paths and `:*` patterns that never match, allow rules shadowed by deny/ask, risky wildcards like `Bash(git * main)`, and `explain` to see which rule decides a command. Zero-dep TypeScript CLI. | TypeScript |
| **[a2alint](https://github.com/celaldrg/a2alint)**: Lint A2A (Agent2Agent) Agent Cards (/.well-known/agent-card.json) from a file or URL: 1.0 vs 0.3 layout, missing fields, bad bindings and media types, undefined security schemes, leaked secrets, hidden text. Zero-dep TypeScript CLI. | TypeScript |
| **[llmslint](https://github.com/celaldrg/llmslint)**: Lint llms.txt files before AI agents read them: structure, links, dead URLs and size, for a file, URL or whole domain. One Go binary. | Go |
| **[invisigrep](https://github.com/celaldrg/invisigrep)**: Find invisible Unicode (zero-width, bidi, tag-char smuggling) that hides prompt injections in AGENTS.md, rules files and code. Zero-dep Go CLI. | Go |
| **[tokmap](https://github.com/celaldrg/tokmap)**: See where your repo's tokens go before an AI agent reads it: a token budget map of files and folders, with lockfile/minified/generated hints and a CI budget check. Rust, zero deps. | Rust |

## IV. The Seismograph

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-seismograph-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-seismograph-light.svg" />
    <img src="assets/divider-seismograph-light.svg" width="100%" alt="Git history, blame, churn, pull requests" />
  </picture>
</p>

<p align="center">
  <img src="assets/plate-4-seismograph.webp" width="100%" alt="Plate IV, The Seismograph. An engraving of a brass seismograph whose paper drum records a teal wave, beside a branching tree drawn like a river delta, its sepia and teal strands splitting and merging, with small survey flags planted on several branch tips." />
</p>

<p align="center"><sub><b>Plate IV: The Seismograph.</b> Agents now write a real share of the code. The question is what happens to it afterwards.<br/>These tools read git history to measure it: who wrote today's lines, how fast agent code gets rewritten, and how agents' pull requests fare.</sub></p>

| Repository | Language |
|---|---|
| **[agentprs](https://github.com/celaldrg/agentprs)**: How do AI agents' pull requests fare in your repo? Share, merge rate and time to merge for Copilot, Claude Code, Codex, Cursor, Devin, Jules & more vs humans. One Go binary, zero deps. | Go |
| **[aiblame](https://github.com/celaldrg/aiblame)**: How much of this repo did AI write? git blame for the agent era: Claude Code, Cursor, Copilot, Codex, Aider, Devin & more. One command, zero deps. | TypeScript |
| **[aichurn](https://github.com/celaldrg/aichurn)**: Does AI-written code get rewritten faster? Two-week churn, copy/paste and moved code from your git history, split by AI-assisted vs human commits. Single Rust binary. | Rust |

## V. The Tool Roll

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-toolroll-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-toolroll-light.svg" />
    <img src="assets/divider-toolroll-light.svg" width="100%" alt="Secrets, env files, lockfiles, certificates, TODOs, CSV, Türkçe" />
  </picture>
</p>

<p align="center">
  <img src="assets/plate-5-tool-roll.webp" width="100%" alt="Plate V, The Tool Roll. An overhead engraving of an unrolled leather tool roll holding, in separate pockets, a key, a stethoscope with teal tubing, a pair of dividers, a pocket watch, a small latch lock, a tuning fork, a magnifier and a fine brush." />
</p>

<p align="center"><sub><b>Plate V: The Tool Roll.</b> Not every instrument is for agents.<br/>Small, single-purpose CLIs for the everyday parts of the job: an undo button for agents, flaky tests, PII in database dumps, test selection, secrets, env files, lockfiles, certificates, old TODOs, CSVs and Turkish text.</sub></p>

| Repository | Language |
|---|---|
| **[shush](https://github.com/celaldrg/shush)**: Cut the noise from command output before it reaches your AI agent. Errors always kept, full output one call away. MCP server + CLI for any agent. MIT. | TypeScript |
| **[undoguard](https://github.com/celaldrg/undoguard)**: A safety belt for AI coding agents: blocks destructive shell commands (`rm -rf` outside the project, `git push --force`, `DROP TABLE`, disk tools) before they run, snapshots what allowed commands and edit tools touch, and `undoguard undo` puts it back. Hooks for Claude Code, Codex and Gemini CLI. Single Go binary. | Go |
| **[flakehound](https://github.com/celaldrg/flakehound)**: Find flaky tests and prove it with numbers: repeats your test command or ingests CI reports (JUnit, `go test -json`, TAP, Jest), ranks tests that pass and fail on the same commit with failure rate, 95% interval and likely cause, then quarantines them and gates CI so flakes stop blocking merges. Single Go binary, stdlib only. | Go |
| **[dumpveil](https://github.com/celaldrg/dumpveil)**: Scrub personal data out of PostgreSQL, MySQL and SQLite dumps before they leave production: finds emails, phones, cards (Luhn), IBANs (mod-97), keys and PII inside free text, swaps them for consistent keyed fakes so joins still work, and `verify` proves nothing real is left. Streaming, byte-exact, zero-dependency Rust CLI. | Rust |
| **[testsift](https://github.com/celaldrg/testsift)**: Run only the tests a change can affect: builds an import graph for Python, JS/TS, Go, Rust and Java/Kotlin, adds naming, fixture and git co-change signals, and prints the tests to run with the exact chain that selected each one. `backtest` measures recall on your own commits. Zero-dependency Python CLI, MIT. | Python |
| **[realdeps](https://github.com/celaldrg/realdeps)**: Catch AI-hallucinated, slopsquatted and brand-new packages before they install: checks manifests, READMEs, agent skills and CI scripts against npm, PyPI, crates.io, the Go proxy and RubyGems (does it exist, is it a lookalike of a top package, is it days old, a malware placeholder or an install-script risk), and blocks bad `npm`/`pip`/`npx`/`uvx` installs as a Claude Code or Gemini CLI hook. SARIF, GitHub Action. Single Go binary. | Go |
| **[settingstack](https://github.com/celaldrg/settingstack)**: One layered settings stack for VS Code, Cursor, Windsurf and VSCodium: base, per-OS, per-editor, per-machine and git-ignored local layers with `$extends`, conditions and variables, rendered into every editor's settings.json, keybindings and extensions. Detects edits made in the Settings UI and absorbs them back into a layer with comments preserved. Workspace mode for shared + personal `.vscode` settings. Zero-dependency Node.js CLI. | JavaScript |
| **[tailnames](https://github.com/celaldrg/tailnames)**: Custom DNS records, wildcards and CNAMEs for a Tailscale or Headscale tailnet: a from-scratch authoritative DNS server that turns tailnet devices into names under your own domain (`$PEERS {name}` → `nas.home.arpa`), with RFC 1035 zone files, RFC 4592 wildcards, CNAMEs into MagicDNS names, tag round-robin, PTR, hot reload and split-DNS setup. Answers the 1,300+ thumbs-up asks in tailscale/tailscale#1543 and #4221. Zero-dependency Go binary. | Go |
| **[agentattic](https://github.com/celaldrg/agentattic)**: Back up Claude Code, Codex, Gemini CLI and Cursor sessions before the agents delete them, keep the ones already deleted, and restore them so the agent can resume. Local web UI with search and replay. Single Go binary. | Go |
| **[envguard](https://github.com/celaldrg/envguard)**: Catch .env mistakes before they ship: missing keys vs .env.example, broken quotes, duplicates, and real secrets committed to example files. Zero-dependency Python CLI + pre-commit hook. | Python |
| **[lockdiff](https://github.com/celaldrg/lockdiff)**: Readable diffs for lockfiles: what was upgraded, downgraded, added or removed, with major bumps first. npm, pnpm, yarn, Cargo, Go, Poetry, uv, Pipenv, Composer, Bundler. Text, Markdown for PRs, JSON. Zero dependencies. | TypeScript |
| **[certpeek](https://github.com/celaldrg/certpeek)**: Check TLS certificates from the command line: expiry, hostname, trust chain and TLS version for one host or hundreds, with JSON output and exit codes for cron/CI. Single Go binary, stdlib only. | Go |
| **[todoage](https://github.com/celaldrg/todoage)**: How old are your TODOs? Finds TODO/FIXME/HACK comments in a git repo and uses git blame to show who wrote each one and how long ago. Oldest-first table, JSON, CI gate. Fast Rust CLI. | Rust |
| **[csvglance](https://github.com/celaldrg/csvglance)**: Know a CSV before you load it: types, missing values, distinct counts, ranges and top values for every column in one streaming pass. Detects delimiters, gzip, decimal commas. Parallel, single Go binary. | Go |
| **[turkcekit](https://github.com/celaldrg/turkcekit)**: Turkish text done right in Python: correct İ/ı casing, URL slugs, Turkish alphabetical sorting, numbers and lira amounts in words, 1.234,50 ₺ formatting. Zero dependencies, CLI included. | Python |

## Also in the Drawer

- [`kovan`](https://github.com/celaldrg/kovan): an AI operations command center. AI agents in six departments, drawn as bees in a living 3D honeycomb, take tasks, read your Markdown notes and file results back, with live metrics, an agents view and approvals for anything outbound. Runs locally on your own Claude Code login, or offline in demo mode. TypeScript, three.js.
- [`awesome-turkiye-dev`](https://github.com/celaldrg/awesome-turkiye-dev): curated resources for developers in Türkiye: open-source projects, Turkish NLP, APIs and open data, communities, events and jobs.
- [`celaldrg.github.io`](https://github.com/celaldrg/celaldrg.github.io): source of my portfolio site, hand-written HTML/CSS with no framework and no JavaScript.

## What I work on

- **Tools for AI agents:** MCP servers that give agents better context with less noise
- **Developer tooling:** small single-binary CLIs that fit into CI, cron and pre-commit
- **Turkish developer ecosystem:** open data, local APIs and curated resources

**On the bench:** `TypeScript` `Python` `Go` `Rust` `JavaScript` `Node.js` `GitHub Actions` `Linux` `Git`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg" />
    <img src="assets/stack-light.svg" width="560" alt="TypeScript, Go, Rust, Python, JavaScript, Node.js, GitHub Actions, Linux and Git icons" />
  </picture>
</p>

## The Field Log

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/celaldrg/celaldrg/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/celaldrg/celaldrg/output/snake-light.svg" />
    <img src="https://raw.githubusercontent.com/celaldrg/celaldrg/output/snake-light.svg" width="100%" alt="A snake moving across my GitHub contribution graph and eating the squares in order" />
  </picture>
</p>

<p align="center"><sub>Every square is a day at the bench. A small GitHub Action redraws this log each night.</sub></p>

## Contributing

Issues and pull requests are welcome on any of these projects. Issues labeled
[`good first issue`](https://github.com/search?q=user%3Acelaldrg+label%3A%22good+first+issue%22+state%3Aopen&type=issues)
are a good place to start. My own tools are MIT-licensed unless noted; the unofficial editions of other projects keep their upstream licenses.

## Colophon

Five plates, made for this profile and stored in this repo under `assets/`. They are drawn as
engravings from an imaginary observatory-workshop where the instruments serve an automated mind:
a switchboard for its connections, a proofreader's desk for what it reads, a seismograph for what
it leaves behind, and a tool roll for everything else. The frontispiece comes in a day and a night
edition, swapped by `<picture>` to match your GitHub theme. Every caption is repeated as real text
under its plate, because lettering inside an image is lost on a phone and to a screen reader.

The night edition of the frontispiece moves: a six-second loop of the same engraving, with a
still version for anyone who has reduced motion turned on. The name, the typing line, the
section rules and the four sector strips are hand-written SVG animations with their fonts embedded. The tool covers in the
slideshow come from each tool's own README. The stack icons are from
[skill-icons](https://github.com/tandpfun/skill-icons) (MIT) and are stored here too. The field
log is drawn from my contribution graph each night by [Platane/snk](https://github.com/Platane/snk)
and published to this repo's `output` branch. No badge services, no counters, no third-party requests.

<p align="center"><sub>Türk geliştiriciler için açık kaynak araçlar</sub></p>
