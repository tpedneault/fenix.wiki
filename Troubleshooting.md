# Troubleshooting

| Symptom | What to check |
|---|---|
| Escape doesn't reach Fenix (some remote-desktop or automation tools) | `Ctrl+Alt+Q` does everything `Esc` does |
| A setting has no effect | Change it from `SPC ,`, which checks it; a setting marked *Needs a restart* applies at the next launch |
| No language server, or the wrong environment | The project's `.fenix/tools.json`, and that the server is on `PATH`; see [Project tools](https://github.com/tpedneault/fenix/blob/master/docs/PROJECT_TOOLS.md) |
| An extension's page or key is missing | `SPC h x`: is it installed and switched on? `SPC h l` shows what code extensions reported |
| Keys clash after installing an extension | `SPC h K` lists where keys disagree; `SPC h e` opens your `keybindings.toml` |
| An agent won't start or stops replying | `SPC h a` shows what each agent connection sent and received; see [Coding agents](https://github.com/tpedneault/fenix/blob/master/docs/AGENTS.md) |
| Save reports the file changed on disk | Compare, then choose `:w!` (keep yours) or `:e!` (take the disk's) |
| Work missing after a crash | `SPC f v` lists recovery snapshots; see [Session restoration](https://github.com/tpedneault/fenix/blob/master/docs/SESSION_RESTORATION.md) |
| Git badges or remote branches look stale | Fetch (`SPC g f`); remote refs reflect the last fetch |
| Editor keys go to a terminal or VNC pane | Release keyboard capture with `Ctrl+\` |
| You want to see what Fenix prints (Windows) | Start it with `fenix --console` |

## Reporting a bug

Open an [issue](https://github.com/tpedneault/fenix/issues/new/choose)
with what you did, what you expected and what happened, the Fenix
version and your OS, and anything Fenix printed. Leave out tokens and
the contents of your session and recovery files.
