---
name: leanrea-debian
description: Reverse engineer shipped software on Debian/Ubuntu with plain local CLI tools, no MCP needed. Covers ELF/PE, Electron/JS bundles, Go/Rust/.NET/Flutter/WASM binaries, APKs, SQLite, pcaps, firmware and websites. apt-based tool notes and Linux-first commands. Use to explain how a feature works, extract versions/deps, compare builds, or rebuild a feature.
---

# leanrea: fast path (Debian / Linux edition)

You already know these tools. This file only lists the fastest command for each target, and the traps.
This fork is tuned for Debian 13 (trixie) / Ubuntu hosts: ELF first, `apt` for installs, no macOS-only assumptions.
Upstream: https://github.com/aicodeking/leanrea

## Rules
- Work on a copy. On ext4/btrfs use `cp -a` (or `cp -a --reflink=auto` on btrfs) instead of macOS APFS `cp -c`. Put each extraction in its own dir under `${TMPDIR:-/tmp}/re/<name>`. Reuse an extraction if one exists.
- Route by `file -b T` and the magic bytes first. Run the cheapest inventory next. Only then decompile or read code.
- `rg` skips hidden and ignored files, and bundlers hide code (Electron: `.webpack/`, `.vite/`). Always search extracted trees with `rg -uu` (package: `ripgrep`).
- Never `cat` a big or minified file. Slice it: `rg -o '.{0,200}NEEDLE.{0,200}' F | head`. Dump a disassembly once to a file, then grep that file.
- Batch independent probes into ONE shell call with `;` and `echo '--- name'` markers (quote the marker: bash glob-expands an unquoted `==x`). Cap every output with `head` or `-m`.
- Answer from evidence. In the answer, mark each claim as **seen** (cite file:offset, or a symbol/string) or **inferred**. A fact you did not find is **unknown**, not "absent". Static reading is not observed execution.
- A missing tool is not a blocker. Use the fallback in the same row, or `sudo apt install <pkg>` if the user allows it. Do not assume macOS/Homebrew tools exist here.
- Turns cost more than bytes. Aim for 2–4 tool calls: one batched recon call, one or two targeted slices, then answer. Stop when every item you were asked has evidence. Do not re-verify what you already saw.

## First move: one call each, paste and run
Native ELF (the common case on Linux):
```sh
T=./bin; D=${TMPDIR:-/tmp}/re/$(basename $T); mkdir -p $D; file $T; echo '--- ELF'; readelf -hW $T; readelf -lW $T | head -60; echo '--- DYNAMIC'; readelf -dW $T | head -80; echo '--- EXPORTS'; nm -D --defined-only $T 2>/dev/null | head -150; echo '--- IMPORTS'; nm -D --undefined-only $T 2>/dev/null | head -150; echo '--- STRINGS'; strings -a -n 6 $T | head -400; objdump -d -M intel $T > $D/dis.txt; echo '--- FUNCS'; rg '^0[0-9a-f]+ <' $D/dis.txt | head -150
```
Then read one function: `awk '/^[0-9a-f]+ <NAME>:$/{p=1;next} p&&/^$/{exit} p' $D/dis.txt | head -80` (or `objdump -d --disassemble=NAME -M intel $T`).

Native Mach-O (only if `file` says Mach-O; needs macOS tools — not stock apt):
```sh
T=./bin; D=${TMPDIR:-/tmp}/re/$(basename $T); mkdir -p $D; file $T; lipo -info $T; otool -L $T; echo '--- EXPORTS'; nm -gU $T | head -150; echo '--- STRINGS'; strings -a -n 6 $T | head -400; otool -tV $T > $D/dis.txt
```
On a Linux-only host use `llvm-objdump -macho -d` / `llvm-nm` from the `llvm` package for a partial inventory, or state the limit.

Electron:
```sh
A=./app.asar; X=${TMPDIR:-/tmp}/re/asar; rm -rf -- "$X"; npx -y @electron/asar extract $A $X && jq '{name,version,main}' $X/package.json; find $X -path '*/node_modules' -prune -o -type f \( -name '*.js' -o -name '*.node' \) -print | head -60; ls ${A}.unpacked/node_modules 2>/dev/null; rg -uu -l --glob '!node_modules' 'exposeInMainWorld' $X
```
Then slice the needle across the bundle: `rg -uu -o --glob '!node_modules' '.{0,250}NEEDLE.{0,250}' $X | head -20`.

Go: `go version -m T` alone usually answers the question (package `golang-go`).

## Router
| Target (detect) | Fastest path |
|---|---|
| Electron app (`resources/app.asar`) | `npx -y @electron/asar extract app.asar X` (also see `app.asar.unpacked/` for `.node` addons). Entry point: `jq .main X/package.json`. Surface: `rg -n -o '.{0,120}(ipcMain\.(handle|handleOnce|on|once)|ipcRenderer\.(invoke|send|sendSync|on)|contextBridge\.exposeIn(Main|Isolated)World|webPreferences|preload:|nodeIntegration|contextIsolation|sandbox|\.node\b).{0,160}' -uu X --glob '!node_modules'`. App-specific IPC wrappers often hide the channels, so also run `rg -uu -o '"[a-z]+:[a-z0-9:-]+"' X/<main> \| sort -u`. Fuses: `npx -y @electron/fuses read --app A.app`. |
| Web bundle / minified JS | Find `sourceMappingURL`. If the map has `sourcesContent`, dump the sources: `jq -r '.sources[]'`. For webpack, grep the module ids, then slice around the hit. For pretty-print: `npx -y prettier --parser babel F > F.pretty.js`, then read with line ranges. |
| Hermes / bytenode / V8 snapshot | Hermes magic is `c6 1f bc 03` (`index.android.bundle`): use `hermes-dec` / `hbc-decompiler`. `.jsc` (bytenode) cannot be decompiled: use strings and runtime hooks. |
| Mach-O (`file`: Mach-O) | macOS only in stock setups. On macOS: `lipo -info`, `otool -L`, `xcrun dyld_info -exports -imports`, `nm -gU`/`nm -u`, `codesign -d --entitlements :- T`. On Debian: `llvm-objdump -macho -d` / `llvm-nm` (package `llvm`) give a partial inventory; say so rather than inventing results. |
| Native code logic (ELF) | `objdump -d -M intel T > $D/dis.txt` (or `llvm-objdump -d --no-show-raw-insn -C`). Find the function: `rg -n '<Name>:' $D/dis.txt`; or `objdump -d --disassemble=Name -M intel T`. Read the call/string trail: `awk '/<NAME>:$/{p=1} p&&/^$/{exit} p' dis.txt \| rg 'call\|cmp\|lea\|mov'`. For real pseudocode: Ghidra `analyzeHeadless` (manual install, see Install) or `r2 -qc 'aaa; pdc @ sym.X' T` (radare2 from its own apt repo). |
| ELF / PE | `readelf -hW`, `readelf -lW`, `readelf -SW`, `readelf -dW` (NEEDED), `nm -D --defined-only`, `objdump -d -M intel`. Hardening: `checksec --file=T` (package `checksec`). PE: `objdump -x`, `wrestool` for resources. `patchelf --print-rpath/--print-interpreter` for loader paths. |
| Go (`__go_buildinfo`, `.go.buildinfo`) | `go version -m T` gives the toolchain, path, mod, deps and build flags in one call. Without Go: `strings -a T \| rg -m1 -A200 'Go buildinf'`. Symbols survive stripping: `go tool nm T \| rg main\.`. |
| Rust | Deps (cargo-auditable): `cargo audit bin T`, or extract `.dep-v0` / `.dep-v0` section and zlib-inflate it. Compiler: `strings -a T \| rg -o '/rustc/[0-9a-f]{40}' \| sort -u`. Crates from paths: `strings -a T \| rg -o '[a-z0-9_-]+-[0-9]+\.[0-9]+\.[0-9]+/src' \| sort -u`. |
| .NET (`file`: Mono/.Net) | `ilspycmd -p -o X T.dll` (install: `dotnet tool install -g ilspycmd`; needs the Microsoft apt repo — `dotnet-sdk` is not in stock Debian). Then `rg`. P/Invoke: `rg DllImport X`. NativeAOT/IL2CPP are native: use the native rows. |
| Android APK | `jadx -d X --show-bad-code a.apk` (jadx is not in apt — grab the release zip) then `rg`. Resources/manifest only: `apktool d --no-src -o X a.apk` (apt: `apktool`). Quick look: `unzip -l a.apk`. `lib/*/libflutter.so` means Flutter (Dart AOT: `blutter`); `libhermes.so` means React Native (Hermes row). |
| Flutter snapshot hash | In `libapp.so`, find magic `f5 f5 dc dc`; the 32 hex chars at +20 are the snapshot hash. Map it to a Dart version. |
| WASM | `wasm-objdump -x`, `wasm2wat`, `wasm-decompile` (apt: `wabt`). |
| SQLite | Copy the db, plus the `-wal` file if present. `sqlite3 'file:C?mode=ro' '.schema'`, then `SELECT * FROM t LIMIT 20`. |
| plist / car (mostly macOS artifacts) | On macOS: `plutil -p F`, `assetutil --info Assets.car`. On Debian: `python3 -c 'import plistlib,sys; print(plistlib.load(open(sys.argv[1],"rb")))' F` for plists; CAR files need `actool`/macOS — state the limit. |
| pcap / HAR | `tshark -r C -q -z conv,tcp`; `tshark -r C -T fields -e dns.qry.name -e tls.handshake.extensions_server_name -e http.request.full_uri \| sort -u`. HAR: `jq -r '.log.entries[].request \| .method+" "+.url'`. |
| Firmware | `binwalk -e F` (apt: `binwalk`) or `unblob`. Then route each extracted binary through this table. |
| Website | `curl -sL URL` for the HTML and script srcs, then fetch the JS and slice it. For runtime behavior, use a headless browser with a network log (Playwright `page.on('request')`) or Chrome `--remote-debugging-port`. |
| Running app / runtime (Linux) | `strace -f -e trace=file,network -p PID`, `ltrace -p PID`, `gdb -p PID`, `/proc/PID/maps` and `/proc/PID/fd`. Electron main: `--inspect` (only if the RunAsNode/inspect fuses allow it). Android: `adb logcat`, `frida -U -f pkg -l hook.js`. |

## Speed patterns
- Strings and imports first. On a small ELF, `nm -D -u` + `strings` + the export list usually answer "what does it do" with no disassembly.
- To find who uses a string: get its address from `objdump -s -j .rodata` / `readelf -p .rodata`, then find the referencing function in `objdump -d`. On macOS, `otool -tV` "literal pool for" comments do this inline.
- A C++ name in a `call` target already tells you the protocol. Read the call sequence, not every instruction.
- For JS, go from the native/JS boundary inward: find the native call, then its caller class, then the IPC registration, then the renderer/preload.
- Comparing versions: diff the inventories (`nm`, the module list, `go version -m`) before you diff any code.
- Rebuilding: write the minimal reimplementation, then test it against the original (same inputs, same outputs).

## Install (only on request — apt / Debian)
Stock Debian 13 (trixie) `main`/`contrib`:
```sh
sudo apt update
sudo apt install -y binutils file ripgrep jq sqlite3 tshark binwalk wabt apktool checksec strace ltrace gdb patchelf llvm curl unzip golang-go cargo python3 python3-pip
```
Not in stock apt — add the vendor source or download, do not pretend it is installed:
- **radare2**: `sudo apt install -y radare2` works only after adding the radare apt repo (`https://apt.rada.re`, see rada.re); stock trixie has no candidate. Fallback: `objdump`/`readelf` rows above.
- **Ghidra**: no apt package. Download the release zip from GitHub, needs `sudo apt install -y openjdk-21-jdk-headless`, then `analyzeHeadless` from the unpacked dir.
- **jadx**: no apt package. Download the release zip from GitHub (needs a JRE). `apktool` IS in apt.
- **.NET SDK / ilspycmd**: add the Microsoft apt repo first, then `dotnet tool install -g ilspycmd`.
- **frida**: `python3 -m pip install --user frida-tools` (or use the Frida apt repo).
- **Node tooling** (`@electron/asar`, `prettier`): needs `nodejs`/`npm` from apt, then `npm i -g @electron/asar prettier` (or `npx -y ...` on demand).
- **Hermes/bytenode decompilers** (`hermes-dec`, `hbc-decompiler`): pip / GitHub, not apt.
