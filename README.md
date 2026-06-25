# jump-menu

`jump-menu` is an interactive, `whiptail`-based menu system used in a
**jumpstart / provisioning** environment to present a user with a set of
installation options. Each option either runs a *jump script* with a particular
configuration, descends into a *submenu*, or performs an internal action
(go back / reload).

The goal is to remove guesswork from provisioning a new system: instead of
remembering long command lines, the operator boots the target machine, the
menu appears, and they simply pick a configuration. The chosen entry
downloads and runs the corresponding jump script with the right arguments.

## Where it fits

`jump-menu` is typically launched early in a PXE / network boot flow:

1. The installer kernel and initramfs are fetched over the network.
2. `jump-menu` starts (often as the init process or a login shell).
3. It obtains its menu configuration either:
   - from a **URL** passed on the command line (`--url`),
   - from the **kernel command line** (`menu-url=…` in `/proc/cmdline`), or
   - by **prompting** the operator interactively.
4. It detects the default-route interface and reads that interface's MAC
   address.
5. It checks whether any menu entry is bound to that MAC — if so, the matching
   script runs automatically (MAC auto-select) without showing the menu.
6. Otherwise the interactive menu is displayed, the operator selects an
   entry, and the associated script is downloaded and executed.

Because the configuration lives in plain INI files served over HTTP, menus and
scripts can be updated centrally without rebuilding boot media.

## Features

- **INI-format configuration** loaded from a URL or a local file.
- **Three entry types**: `script`, `submenu`, and `internal`.
- **Submenu navigation** with a source stack — drill down and go back up.
- **MAC auto-select** — bind a script to one or more MAC addresses so it runs
  hands-free on matching hardware.
- **Variable expansion** — `%variable%` placeholders in config values, with
  built-in `starturl` / `startbaseurl` derived from the menu URL.
- **Reload** action to refresh the menu mid-session.
- **Robust downloads** — uses `curl` with a `wget` fallback, bypassing proxies,
  and surfaces HTTP status codes on failure.
- **Debug mode** — `--debug` prints diagnostics to stderr.

## Requirements

- **`whiptail`** (from `newt`) — required for the UI.
- **`curl` *or* `wget`** — required to fetch remote configurations and scripts.
- A Linux environment with `/proc/cmdline` support for kernel-command-line
  URL discovery (optional but typical).

## Quick start

```sh
# Run from a local configuration file
./jump-menu --file ./menu.ini

# Run from a URL
./jump-menu --url https://server.example.com/js/menu.ini

# Debug mode (diagnostics to stderr)
./jump-menu --debug --url https://server.example.com/js/menu.ini

# Kernel command line (PXE): append
#   menu-url=https://server.example.com/js/menu.ini
```

## Documentation

| Document | Contents |
| --- | --- |
| [CLI.md](CLI.md) | Command-line options, URL/file resolution order, exit codes, dependencies. |
| [CONFIG.md](CONFIG.md) | Configuration file format: sections, keys, item types, MAC auto-select, variable expansion, validation rules, and worked examples. |

## License

See the repository for license information.