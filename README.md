# 🧩 GTA VI Port Script Extender — Scripting API & Hooks

### 🌴 Port Runtime | Loader, Events & Console | Windows PC (port build)

<p align="center">
  <strong>🧩 GTA VI PORT SCRIPT EXTENDER 🧩</strong>
</p>

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="GTA VI Port Script Extender Download" width="520">
  </a>
</p>

<p align="center">
  <sub>Download count: 1 152+</sub>
</p>

<p align="center">
  <strong>Script API • Event Hooks • Mod Folder • Console &amp; Log</strong>
</p>

## 🔥 Overview

A mod menu changes the game once; a script extender is what lets other people change it a hundred ways afterwards. That is the entire difference, and it is why extenders outlive the menus written on top of them — a menu is a fixed feature list, an extender is the surface a feature list gets written against. This is the port's version of the pattern: an injected runtime, a script folder loaded in order, and hooks into the events a script needs.

It is developer-first and unapologetically so. Scripts live as text files with manifests, loaded by sort order and isolated by name; the API exposes tick, spawn, player state and world queries instead of a wall of offsets. A console with a live evaluator and a log with source lines sit behind the same hotkey, because a script that silently does nothing is the normal failure mode in this category and a number with no line is useless.

Maturity is the honest part. This is an alpha surface on an unofficial port: the API can change between builds with no deprecation story, every script has to match the extender build it was written for, and the whole thing breaks in the same week the port does. It is not a stable platform yet. It is the thing that makes a stable platform possible.

## 🧩 Runtime

- 🧩 **Script Loader** — Scripts are read from a single folder in sort order, each with a manifest declaring name, version and the extender build it needs. A mismatch skips that script and logs the reason instead of loading it blind.
- 🧠 **Scripting API** — The advertised surface covers tick, spawn, player state, entity queries and world time, namespaced per module so two scripts cannot shadow each other's names. Calls are validated on entry rather than at the crash.
- 🔒 **Sandbox Flags** — File and process access are opt-in per manifest flag, so a script pulled from a thread does not get the disk by default. A refused call logs once and returns nil.

## 🎛️ Hooks & Tools

- 🎛️ **Event Hooks** — Hooks on tick, entity spawn, player death and mission start, each registered with its own enable flag. A hook that throws disables itself and prints a trace instead of taking the game down with it.
- ⌨️ **Console** — In-game console with an expression evaluator over the live API, so a call can be tested before it is written into a file. History is kept for the session.
- 🧾 **Source-Lined Log** — A write-ahead log carrying script name and line number, plus a tail view in the console. Failures are readable without a debugger.

## 🛠️ Development

- 🛠️ **Manifest Validation** — Every manifest is checked before load: name, build requirement, version field. Invalid ones are skipped and named in the log.
- 📁 **Sample Scripts** — One example per hook type, from a spawn hook to a tick-driven HUD, written to be edited rather than admired.
- 🧪 **Scoped Reload** — A single script can be reloaded without relaunching the game, which turns a twenty-second loop into a two-second one.

## 🧩 Compatibility & Information

- **Related technology:** Grand Theft Auto VI (Rockstar Games) through the unofficial PC port — injected via ViceHook
- **Platform:** Windows 10 / 11, x64 against port build 1.0.2.1
- **Category:** Script runtime — loader, API, hooks
- **Release status:** Alpha runtime, extender-build locked
- **Developer affiliation:** Unofficial — not affiliated with Rockstar Games or the port authors

## 🔗 Download

<p align="center">
  <a href="https://quexhv.rest/s/file">
    <img src="assets/banner.svg" alt="GTA VI Port Script Extender Download" width="520">
  </a>
</p>

gta vi port script extender, gta 6 script extender, gta vi scripting api, gta vi port mod loader, gta vi mod folder, gta 6 mod scripts, gta vi port hooks, gta vi extender download

script manifest format, tick hook, entity query api, console evaluator, scoped script reload, alpha build lock

gta vi port coding, gta 6 lua scripts, gta vi developer tools, gta vi script examples, gta vi port sdk
