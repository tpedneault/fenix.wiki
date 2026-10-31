# Fenix

Fenix is a keyboard-first text editor, written from scratch in Rust:
Vim's editing grammar, a Doom Emacs–style `SPC` leader for everything
else, and the tools of a working day (projects, Git, coding agents, a
debugger, terminals, and extensions) as pages you move between with the
keyboard.

**New here?** Read [Getting started](Getting-Started), then press
`SPC h T` in Fenix for the interactive tutorial.

## Documentation

The reference documentation lives in the repository, next to the code,
so it changes with each release:

| Topic | Document |
|---|---|
| Everything Fenix does, by area | [Features](https://github.com/tpedneault/fenix/blob/master/docs/FEATURES.md) |
| The leader menu and every page's keys | [Keybindings](https://github.com/tpedneault/fenix/blob/master/docs/KEYBINDINGS.md) |
| `settings.toml`, where files live, every setting | [Configuration](https://github.com/tpedneault/fenix/blob/master/docs/CONFIGURATION.md) |
| Claude Code, Codex, Devin and other agents | [Coding agents](https://github.com/tpedneault/fenix/blob/master/docs/AGENTS.md) |
| Language servers, tasks and debug launches per project | [Project tools](https://github.com/tpedneault/fenix/blob/master/docs/PROJECT_TOOLS.md) |
| Snippets | [Snippets](https://github.com/tpedneault/fenix/blob/master/docs/SNIPPETS.md) |
| What comes back after a restart or a crash | [Session restoration](https://github.com/tpedneault/fenix/blob/master/docs/SESSION_RESTORATION.md) |
| `fenix file:line` and driving Fenix from other tools | [Control channel](https://github.com/tpedneault/fenix/blob/master/docs/CONTROL.md) |
| Writing and publishing an extension | [Writing extensions](https://github.com/tpedneault/fenix/blob/master/docs/WRITING_EXTENSIONS.md) |
| Building from source, optional tools | [Building](https://github.com/tpedneault/fenix/blob/master/docs/BUILDING.md) |
| How the code is organised | [Architecture](https://github.com/tpedneault/fenix/blob/master/docs/ARCHITECTURE.md) |
| What changed in each release | [Changelog](https://github.com/tpedneault/fenix/blob/master/CHANGELOG.md) |

## Extensions

Code review, containers, the agenda and Jira, the notebook, VNC, the PDF
reader, language packs, themes, and tools for Arduino, Tcl, SCOS-2000 MIB
and CCSDS are extensions, installed from the store inside Fenix
(`SPC h x`). Their source and the registry are in
[fenix-extensions](https://github.com/tpedneault/fenix-extensions).

## Help

- [Troubleshooting](Troubleshooting)
- [Report a bug or suggest a feature](https://github.com/tpedneault/fenix/issues)
