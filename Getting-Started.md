# Getting started

## Install

**Windows:** download `fenix-<version>-x86_64-pc-windows-msvc-setup.exe`
from the [latest release](https://github.com/tpedneault/fenix/releases/latest)
and run it. It installs for you alone (no administrator needed) or for
everyone on the machine, adds Fenix to the Start menu and `PATH`, and can
add "Open with Fenix" to Explorer. Running a newer installer upgrades in
place; uninstalling leaves your settings and extensions. A portable zip
is published beside it.

Or with [Scoop](https://scoop.sh):

```powershell
scoop bucket add fenix https://github.com/tpedneault/scoop-fenix
scoop install fenix
```

**Linux:** install the `.deb` or `.rpm` from the
[latest release](https://github.com/tpedneault/fenix/releases/latest)
(`sudo apt install ./fenix_<version>_amd64.deb`, or
`sudo dnf install ./fenix-<version>-1.x86_64.rpm`), or unpack the
`.tar.gz` and run `fenix`.

**From source:** see
[Building](https://github.com/tpedneault/fenix/blob/master/docs/BUILDING.md).

## First launch

Run `fenix` to open Home, `fenix --project path/to/folder` to open a
project, or `fenix path/to/file:42` to open a file at a line. The first launch shows
a welcome page offering packs of extensions for different kinds of work;
you can come back to it with `SPC h w`.

## The two layers

- **Vim** for editing: Normal, Insert, Visual and the rest, with motions,
  operators, text objects, registers, macros and `:` commands.
- **`SPC`** for everything else: press it in Normal mode and a popup
  shows what each next key does. `SPC SPC` finds a file, `SPC p p` opens
  a project, `SPC /` searches it, `SPC g g` opens Git, `SPC ,` opens every
  setting.

## Learn as you go

- `SPC h T` opens the tutorial: short lessons in a practice buffer, for
  editing, Fenix's pages, Git, and the extensions you install.
- `SPC h k` says what a key runs, and `SPC h b` lists the keys bound where you are.
- [Keybindings](https://github.com/tpedneault/fenix/blob/master/docs/KEYBINDINGS.md)
  is the full reference.

## Your settings

Settings live in `settings.toml` (`%AppData%\fenix` on Windows,
`~/.config/fenix` on Linux), but you rarely need to open it: `SPC ,`
edits every setting on one page. A project can override some of them in
its own `.fenix/` folder. See
[Configuration](https://github.com/tpedneault/fenix/blob/master/docs/CONFIGURATION.md).
