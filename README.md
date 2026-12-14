# leanrea (Debian / Linux fork)

**One skill file that does what [REA](https://github.com/morluto/rea) does: no MCP server, no 207 tools, no setup.** This fork retunes the skill for Debian/Ubuntu hosts: ELF-first commands, `apt` install notes, and no macOS/Homebrew assumptions. Upstream: [aicodeking/leanrea](https://github.com/aicodeking/leanrea).

> Note: the benchmark numbers below are the upstream author's results on macOS arm64. They were **not** re-run on Debian for this fork.

REA (Reverse Engineer Anything) puts an MCP layer between your agent and tools it can already use: asar, otool, nm, `go version -m`, jadx, apktool, Ghidra, tshark, binwalk, sqlite3. leanrea drops that layer. It tells the agent which command is fastest for each kind of target, gives it ready-to-paste recon commands, and lists the traps that REA's code handles for you. The agent then runs the real tools itself.

|  | REA 6.5.0 | leanrea |
|---|---|---|
| What gets installed | 25 MB npm package + MCP server | one `SKILL.md` |
| Instructions | 23.5 KB skill + 48.8 KB references | 8 KB |
| Tools added to the agent | 207 (3.35 MB of definitions) | 0 (uses Bash) |
| Context for "Reply OK", all tools loaded | 400.7k tokens, $1.60 | 34.5k tokens, $0.09 |

## Benchmark

Claude Code headless (`claude -p`), Sonnet 5.5, macOS arm64. 4 reverse-engineering tasks × 3 reps × 3 arms, with the arms run side by side. Answers are graded against hand-made keys.

| arm | total wall time | cost | turns | tokens | score |
|---|---|---|---|---|---|
| **leanrea** | **388 s** | **$2.17** | **55** | **2.40 M** | 74/75 |
| no skill | 479 s | $2.21 | 81 | 3.11 M | 67/75 (one refusal) |
| REA (MCP + its skill) | 627 s | $3.36 | 124 | 5.93 M | 75/75 |

Against REA, leanrea had **38% less wall time, 35% lower cost, 56% fewer turns and 60% fewer tokens, at the same accuracy**. Its one partial miss named an older IPC channel instead of the v2 one (both channels exist).

The tasks:
- **electron**: trace a feature through a real Electron app's app.asar (native function → main-process class → IPC channels).
- **native**: inventory the exports, a TCC permission check and the single-instance lock of that app's native addon (`.node`).
- **go**: toolchain and dependency versions of a stripped `gh` binary.
- **deep**: from disassembly alone, the exact socket path format, wire protocol and peer authentication of that lock.

The same operation run through REA's CLI vs the raw command:

| operation | REA | raw |
|---|---|---|
| Go build info | 0.56 s | `go version -m`: 0.06 s |
| Mach-O overview | 3.32 s | otool + dyld_info + nm: 0.04 s |
| Electron app analysis (real desktop app) | fails on asar integrity until you pass a flag, then **47.9 s and 140 MB of JSON** | asar extract + `rg -uu`: 4.8 s, 24 KB |

Full tables, the context-overhead runs and caveats: [bench/BENCHMARK.md](bench/BENCHMARK.md). Raw per-run metrics: [bench/results/final.jsonl](bench/results/final.jsonl).

**Caveats:**
- Only 3 reps per cell, one model, one machine.
- REA was tested in its best case: Claude Code's deferred tool search loads MCP tools on demand. Agents that load every tool pay the 400k-token row.
- Ghidra, Hopper and jadx weren't installed, so the native tasks ran on Xcode tools for both arms.
- The plain model is already good at this. leanrea's gain over no skill (about 19% faster, 32% fewer turns) is smaller than its gain over REA.

## Install

```sh
npx skills add yuchi0531/leanrea
```

This uses the [skills CLI](https://skills.sh). It finds the `leanrea` skill and asks which agents to install it for: Claude Code, Codex, Cursor, Gemini CLI, OpenCode and the others it supports.

Common variants:
```sh
npx skills add yuchi0531/leanrea -g                    # install for your user, in every project
npx skills add yuchi0531/leanrea -a claude-code -y     # Claude Code only, no prompts
npx skills add yuchi0531/leanrea -g -a '*' -y          # every supported agent, user level
npx skills update leanrea                               # pull the latest version later
```

Manual install, if you prefer:
```sh
git clone https://github.com/yuchi0531/leanrea
mkdir -p ~/.claude/skills && cp -R leanrea/leanrea ~/.claude/skills/
```
If an agent has no skills support, paste `leanrea/SKILL.md` into its rules or system prompt; it is plain text.

### Debian / Ubuntu host tools (only install what you need)

Stock Debian 13 (trixie) packages:
```sh
sudo apt update
sudo apt install -y binutils file ripgrep jq sqlite3 tshark binwalk wabt apktool checksec strace ltrace gdb patchelf llvm curl unzip golang-go cargo python3 python3-pip
```

Not in stock apt — add the vendor source or fetch the release, do not assume they are installed:
- **radare2**: add the [radare apt repo](https://www.rada.re/install.html) (`https://apt.rada.re`) before `sudo apt install radare2`; stock trixie has no candidate. Fallback: `objdump`/`readelf`.
- **Ghidra**: GitHub release zip + `sudo apt install -y openjdk-21-jdk-headless`; `analyzeHeadless` lives in the unpacked dir.
- **jadx**: GitHub release zip (JRE required). `apktool` IS in apt.
- **.NET / ilspycmd**: add the [Microsoft apt repo](https://learn.microsoft.com/dotnet/core/install/linux-debian) first, then `dotnet tool install -g ilspycmd`.
- **frida**: `python3 -m pip install --user frida-tools` or the Frida apt repo.
- **Node tooling** (`@electron/asar`, `prettier`): `sudo apt install -y nodejs npm`, then `npm i -g @electron/asar prettier` (or `npx -y ...` on demand).
- **Hermes/bytenode decompilers**: pip / GitHub, not apt.

Mach-O, `plutil`/`assetutil`, `dtrace`/`fs_usage` and Homebrew are macOS-only. On Debian use the ELF row and the Linux runtime-tracing row in the skill.

Use it:
```
/leanrea How does the search feature in Foo.app work? Show the evidence.
```

## What's in the skill

- **Rules:**
  - Work on a copy.
  - Route by `file` and magic bytes first.
  - Slice minified files instead of reading them.
  - Batch probes into one shell call.
  - Search extracted trees with `rg -uu`, because bundlers hide code in dot-folders like `.webpack/`.
  - Mark each claim as seen, inferred or unknown.
- **Router:** the fastest command for each target type:
  - Electron/asar (IPC, preload, `contextBridge`, fuses)
  - minified web bundles and source maps
  - Hermes/bytenode
  - Mach-O (exports, imports, entitlements, ObjC/Swift)
  - native disassembly, ELF/PE
  - Go buildinfo, Rust cargo-auditable, .NET, Android APKs, the Flutter snapshot hash
  - WASM, SQLite, plists, pcap/HAR, firmware
  - websites and runtime tracing
- **First moves:** one paste-and-run command each for native binaries and Electron apps. Each gets the whole inventory in a single tool call.
- **Speed patterns:** start from strings and imports, find a string's function through the otool literal-pool comments, read call sequences rather than every instruction, and diff inventories before diffing code.

## Reproduce the benchmark

Needs macOS with the target Electron app installed (see `bench/setup.sh`), `gh` from Homebrew, Node, and Claude Code logged in.
```sh
cd bench
./setup.sh        # installs rea-agents@6.5.0, copies the targets into bench/work (gitignored)
./run_all.sh      # 36 runs, about $8 on Sonnet
./ctx.sh          # context-overhead probe
python3 mcp_list.py node work/rea-install/node_modules/rea-agents/scripts/rea.mjs --mcp   # REA tool count + size
```
The answer keys in `tasks.json` match the app versions used here and a `gh` built with go1.27.1. Other versions need new keys.

## Credit

REA is an impressive, well-documented project by the morluto team. Most of the gotchas in this skill came from reading their code and docs. leanrea isn't affiliated with REA. It is just a test of whether a model with plain tools and a short note can do the same work faster.

MIT licensed.
