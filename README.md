<p align="center">
  <img src="assets/logo.svg" width="128" height="128" alt="RustWTM logo">
</p>

<h1 align="center">RustWTM</h1>

A Windows task manager and resource governor written in Rust. Inspect what
your PC is doing, diagnose slowdowns, and apply resource policies in the
background. The governor starts in dry-run mode so you can review its
decisions before turning on enforcement.

![RustWTM Performance view with CPU, memory, GPU, disk and network graphs](screenshots/performance.png)

[Process workspace](screenshots/processes.png) · [Compact layout](screenshots/processes-compact.png)

## Install

RustWTM supports 64-bit Windows 10 1809 or later and Windows 11.

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [RustWTM-Windows-x64.exe](../../releases) | Run installer → launch RustWTM |

## What you can do

- **Inspect processes.** Switch between a list, tree and app groups. Inspect
  threads, handles, modules, memory maps, hosted services and wait chains.
- **Diagnose usage.** Follow CPU, memory, GPU, disk and network activity,
  inspect historical samples, and see which processes own listening ports.
- **Protect responsiveness.** Preview CPU throttling, per-app budgets, rules
  and optional working-set trimming before enabling enforcement.
- **Place apps on cores.** Keep an app on chosen cores, keep apps apart
  while they run together, or reserve cores for one app.
- **Power while an app runs.** Switch to a power plan and keep the computer
  awake while a render or a call runs; the previous plan comes back after.
- **Manage Windows and local workloads.** Review startup entries, services,
  installed apps and packages, inspect disk usage and monitor local Docker
  containers.
- **Monitor hardware.** Read temperatures, power, fan RPM and clocks where the
  provider supports them. Compatible devices can use opt-in fan curves.
- **Use integrations.** The optional Telegram bot reports from allowed chats.
  Use the CLI's local MCP server or configure a per-user AI provider for
  reviewed diagnostic requests.

## Get started

Open **RustWTM** from the Start Menu. Right-click a process to see available
actions. Review **Events** before turning on automation in **Settings**.
The optional Ctrl+Shift+Esc integration lets an
administrator choose RustWTM as the Windows Task Manager entry point.

```powershell
wtm list --sort mem -n 20
wtm ports --known
wtm sensors --json
wtm config show
```

The service reads `%ProgramData%\RustWTM\config.toml`. Save changes from an
elevated app or validate and apply them with `wtm config check` and
`wtm config apply`.

## Architecture

| Crate | Purpose |
|---|---|
| `wtm-sys` | Safe Win32 and NT API wrappers, the workspace's only `unsafe` crate |
| `wtm-core` | Windows sampling, inspection, process controls and inventory |
| `wtm-policy` | Policy decisions, rule evaluation, settings and historical analysis |
| `wtm-ipc` | Local named-pipe protocol and client |
| `wtm-service` | Windows governor, executor, history and privileged request handlers |
| `wtm-ai` | Per-user AI provider settings, request construction and adapters |
| `wtm-gui` | egui desktop app (`rustwtm.exe`) |
| `wtm-cli` | CLI and local stdio MCP server (`wtm.exe`) |

The service runs as LocalSystem. Local pipe control requests require an
elevated administrator and process detail queries run with the caller's
rights.

## License

MIT. Maintained by OXOGNET OÜ, Estonia.
