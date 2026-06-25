# Configuration — `jump-menu` menu configuration files

`jump-menu` reads its menus from **INI-format** configuration files. A file is
either served over HTTP(S) and fetched by URL (`--url`), or read from disk
(`--file`). Both forms use the exact same syntax.

This document covers:

- [File format](#file-format)
- [Sections](#sections)
- [`[menu]` — the root section](#menu--the-root-section)
- [Item sections](#item-sections)
- [Keys](#keys)
- [Item types](#item-types)
  - [`script`](#script)
  - [`submenu`](#submenu)
  - [`internal`](#internal)
- [MAC auto-select](#mac-auto-select)
- [Variable expansion](#variable-expansion)
- [Validation rules](#validation-rules)
- [Worked examples](#worked-examples)

---

## File format

The parser is a simple, forgiving INI reader:

- **Section headers** are written as `[name]`.
- **Key/value pairs** are written as `key = value`.
- **Comments** may begin with `#` or `;`. Comment lines are ignored.
  (Inline comments after a value are *not* supported — the whole remainder of
  the line is taken as the value.)
- **Whitespace** around section names, keys, and values is stripped. Blank
  lines are ignored.
- **Order is preserved.** Menu items appear in the menu in the order their
  sections are defined in the file.
- **Case sensitivity.** Keys are matched case-sensitively (`Title` is not
  `title`). Section names are used verbatim as the menu tag and as the unique
  identifier for each item, so each section name should be unique within a
  file. Duplicated section names silently overwrite earlier ones.

Values are taken as literal strings (after trimming). There is no quoting or
escaping — keep values on a single line.

## Sections

Each configuration has exactly one special `[menu]` section, plus zero or more
**item sections**, each representing one row in the menu.

| Section | Role | Required? |
| --- | --- | --- |
| `[menu]` | Defines the menu title. Exactly one per file. | Yes |
| `[anything-else]` | One menu item / entry. | At least one item is required (otherwise the config is rejected). |

## `[menu]` — the root section

The `[menu]` section defines the window title shown at the top of the
`whiptail` menu. Only one key is recognized here:

| Key | Required | Description |
| --- | --- | --- |
| `title` | Yes | The menu window title. Subject to [variable expansion](#variable-expansion). |

Any other key inside `[menu]` is silently ignored.

## Item sections

Every other section is an item. The section name (the text between `[` and `]`)
serves two purposes:

1. It is the **unique identifier** of the item, used internally and shown as
   the `whiptail` menu tag.
2. It is used to name the temporary file when a `script` entry is downloaded
   (`script_<section>` in the private temp directory).

Choose stable, filesystem-safe names (e.g. `install-server`, `rescue`,
`advanced`). Avoid duplicate names within a single file.

## Keys

| Key | Applies to | Required? | Description |
| --- | --- | --- | --- |
| `title` | all items | Yes | Display label shown in the menu. |
| `type` | all items | Yes | One of `script`, `submenu`, `internal`. |
| `url` | `script`, `submenu` | Yes for those types | URL of the jump script (`script`) or the submenu config (`submenu`). |
| `arguments` | `script` | No | Space-separated arguments passed to the script. Tokenized by whitespace. |
| `mac` | `script` | No | Comma-separated list of MAC addresses for [auto-select](#mac-auto-select). |
| `action` | `internal` | Yes for that type | Either `back` or `reload`. |

All applicable values are subject to [variable expansion](#variable-expansion)
before validation.

## Item types

### `script`

Downloads the resource at `url`, makes it executable, and runs it. After it
finishes (regardless of exit code) control returns to the menu.

- **`url`** *(required)* — the script to download and execute. The downloaded
  file is placed in the private temp directory and `chmod +x`'d.
- **`arguments`** *(optional)* — space-separated tokens passed as argv to the
  script. Split on whitespace; no shell quoting/escaping is interpreted.
  If omitted, the script runs with no extra arguments.
- **`mac`** *(optional)* — see [MAC auto-select](#mac-auto-select).

If the script exits non-zero, a `whiptail` dialog reports the exit code, then
the menu resumes.

```ini
[install-server]
title  = Install Server (standard profile)
type   = script
url    = https://server.example.com/js/install-server.sh
arguments = --profile standard --disk /dev/sda
```

### `submenu`

Loads a *different* menu configuration file from `url` and displays it as a new
menu level. The previous menu source (URL or file) is pushed onto an internal
stack so the operator can navigate back.

- **`url`** *(required)* — URL of the submenu's INI configuration.

A `back` action (described below) pops the stack and returns to the previous
menu. Submenus can nest arbitrarily deep. The submenu config is itself a normal
INI file and supports the same keys, including its own submenus and MAC
auto-select entries.

```ini
[advanced]
title = Advanced Options
type  = submenu
url   = https://server.example.com/js/advanced-menu.ini
```

### `internal`

Performs a built-in action instead of running a script. The action is
specified by the `action` key:

| `action` | Menu label | Behaviour |
| --- | --- | --- |
| `back` | `(go back)` | Return to the previous menu. Pops the source stack and re-loads that source (re-fetching the URL or re-reading the file). If already at the top level, selecting `back` exits the program. |
| `reload` | `(reload)` | Re-load the *current* menu from its source (re-read the file or re-download the URL). Useful when the configuration on the server has changed. |

`internal` entries take no `url`, `arguments`, or `mac`.

```ini
[goback]
title  = Back
type   = internal
action = back

[refresh]
title  = Reload menu
type   = internal
action = reload
```

On failure to re-load the previous or current menu, `jump-menu` restores the
menu that was on screen and shows an error dialog rather than leaving the
operator stranded.

## MAC auto-select

After a menu configuration is loaded, `jump-menu` checks each **`script`** item
that has a `mac` field, **in declaration order**, comparing its entries to the
MAC address of the system's default-route interface. The **first match wins**
and that script runs automatically — the menu is not displayed first.

- `mac` accepts a **comma-separated list**; whitespace around each entry is
  trimmed. Any one matching MAC triggers the entry.
- MACs are compared after **normalization**: lowercased, and leading zeros
  stripped from each colon-separated octet. So `0A:0B:00:01:23:45`,
  `a:b:0:1:23:45`, and `A:B:0:1:23:45` are all treated as equal.
- Auto-select runs once after the initial menu loads. After the auto-selected
  script exits, `jump-menu` falls through to the normal interactive menu loop
  for any further manual interaction.

### Prerequisites and caveats

- A **default IPv4 route** must exist, because that is how `jump-menu` decides
  which interface to read the MAC from. If there is no default route (or the
  interface exposes no MAC), auto-select is **skipped** and a `whiptail` info
  box explains why. The interactive menu is then shown.
- Only `script` items participate. `submenu` and `internal` entries are
  ignored by auto-select even if they carry a `mac` field.
- Auto-select evaluates the **top-level** menu's entries. Entering a submenu
  does *not* re-run auto-select against the submenu's entries.
- If multiple `script` entries could match, the one appearing **earliest** in
  the file wins.
- The matched script runs exactly like a manually selected `script` entry
  (downloaded to the temp dir, made executable, run with its `arguments`).

```ini
[kiosk-deploy]
title  = Kiosk deployment (auto)
type   = script
url    = https://server.example.com/js/kiosk.sh
mac    = aa:bb:cc:dd:ee:ff, AA:BB:CC:DD:EE:01
```

## Variable expansion

Before validation, every config value (titles, URLs, arguments, etc.) is
scanned for `%name%` placeholders. Each placeholder is replaced with the value
of the variable `name`. Undefined variables are left **literally** as
`%name%` (no error).

### Built-in variables

Built-in variables are only defined when the menu was loaded from a **URL**
(file mode defines none):

| Variable | Value | Example |
| --- | --- | --- |
| `startbaseurl` | `scheme://host[:port]` — everything up to the first path component. | `http://example.com:8080` |
| `starturl` | `scheme://host[:port]/dirpath` — the *directory* containing the menu config (the URL with its filename removed). | `http://example.com:8080/js` |

So given a menu URL of `http://example.com:8080/js/menu.ini`:

- `%startbaseurl%` → `http://example.com:8080`
- `%starturl%` → `http://example.com:8080/js`

This lets a configuration refer to sibling resources without hardcoding the host:

```ini
[install-server]
title = Install Server
type  = script
url   = %starturl%/install-server.sh
```

### Notes on expansion semantics

- Expansion happens on the final parsed value of each key, after whitespace
  trimming and before validation.
- It applies to the `[menu]` title as well as to every item's keys.
- There is no recursive expansion: a variable's value is substituted verbatim
  and is not itself scanned for further placeholders.
- Because file-mode configs define no variables, `%starturl%` / `%startbaseurl%`
  in a file-mode config will remain literal. Author file-mode configs with
  fully qualified values, or avoid these placeholders there.

## Validation rules

After parsing and expansion, `jump-menu` validates the configuration. If any
rule below is violated, a `whiptail` error dialog lists **all** problems found
in one pass, and the load fails (the program exits for the initial menu, or the
previous menu/state is restored for submenus / back / reload).

1. **`[menu]` must exist and have a non-empty `title`.**
2. **Every item must have a `title`.**
3. **Every item must have a `type`.**
4. **The `type` must be one of** `script`, `submenu`, `internal`
   (anything else is reported as "unknown type").
5. **`script` and `submenu` types require a `url`.**
6. **`internal` types require an `action`**, and the action must be either
   `back` or `reload` (anything else is reported as "unknown action").
7. **At least one item must exist** — a config with only a `[menu]` section
   (or no items at all) is rejected as "No menu items found".

`mac` and `arguments` are not validated beyond being optional strings; an
invalid `mac` value simply never matches and is otherwise harmless.

## Worked examples

### Minimal menu

A top-level menu with two install options and a quit entry.

```ini
[menu]
title = Jumpstart Main Menu

[install-standard]
title = Install — Standard Profile
type  = script
url   = https://server.example.com/js/install.sh
arguments = --profile standard

[install-minimal]
title = Install — Minimal Profile
type  = script
url   = https://server.example.com/js/install.sh
arguments = --profile minimal

[quit]
title  = Quit
type   = internal
action = back
```

### Nested menus with variable expansion

A root menu offering a submenu and a hand-free deploy entry keyed to MAC.

```ini
[menu]
title = Jumpstart — %startbaseurl%

[autodeploy]
title = Auto-deploy this host
type  = script
url   = %starturl%/deploy.sh
mac   = aa:bb:cc:dd:ee:ff

[advanced]
title = Advanced Options
type  = submenu
url   = %starturl%/advanced.ini

[reload-menu]
title  = Reload
type   = internal
action = reload
```

### Submenu (`advanced.ini`) reached from above

```ini
[menu]
title = Advanced Options

[rescue]
title = Rescue Shell
type  = script
url   = https://server.example.com/js/rescue.sh

[back-root]
title  = Back
type   = internal
action = back
```

Selecting `Back` here returns to the root menu by re-loading its source.

---

See [CLI.md](CLI.md) for how configurations are located and loaded, and
[README.md](README.md) for the overview.