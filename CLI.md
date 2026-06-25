# CLI — `jump-menu` command-line reference

## Synopsis

```sh
./jump-menu [-d|--debug] [-u|--url URL] [-f|--file PATH] [-h|--help]
```

## Options

| Option | Argument | Description |
| --- | --- | --- |
| `-d`, `--debug` | *(none)* | Enable debug logging. Diagnostic messages are printed to **stderr**. Useful for troubleshooting MAC auto-select, network detection, variable expansion, and download failures. |
| `-u`, `--url` | `URL` | Load the menu configuration from the given **URL** (an INI file served over HTTP/HTTPS). |
| `-f`, `--file` | `PATH` | Load the menu configuration from a **local INI file** at `PATH`. |
| `-h`, `--help` | *(none)* | Print a usage summary to stdout and exit `0`. |

### Mutually exclusive options

`--url` and `--file` cannot be used together. Supplying both causes the script
to print an error and exit.

### Argument validation

- `--url` and `--file` each require their argument. Passing the flag without a
  value prints an error and exits.
- Unknown options print `Unknown option: …` and exit with a non-zero status.

## How the configuration source is resolved

`jump-menu` needs a configuration source — either a URL or a local file. The
resolution differs slightly for each:

### File mode (`--file`)

When `--file` is given, the local file is used directly. No URL discovery or
prompting occurs. The configuration is copied into a private temporary directory
and parsed from there, so the original file is only *read*.

### URL mode

When no `--file` is given, a URL is required. It is resolved in this order:

1. **Command line** — a value supplied with `--url` is used directly.
2. **Kernel command line** — if `--url` was not given, `jump-menu` inspects
   `/proc/cmdline` for a `menu-url=` token and uses its value.
   Example kernel command line fragment:

   ```
   menu-url=https://server.example.com/js/menu.ini
   ```

3. **Interactive prompt** — if neither of the above yields a URL, `jump-menu`
   prompts the operator via a `whiptail` input box. If the prompt is cancelled,
   or `whiptail` is unavailable, the script prints an error and exits.

In URL mode, built-in variables `starturl` and `startbaseurl` are derived from
the resolved URL (see [CONFIG.md](CONFIG.md) § *Variable expansion*). In file
mode these built-in variables are **not** defined.

## Behaviour at startup

Regardless of how the source is resolved, `jump-menu` then:

1. Verifies dependencies (`whiptail`; and `curl` *or* `wget`).
2. Detects the default-route interface and reads its IPv4 address and MAC
   address (shown in the menu's backtitle).
3. Downloads (URL mode) or copies (file mode) the configuration into a private
   temporary directory, parses it, expands variables, and validates it.
4. Runs **MAC auto-select** — if a `script` entry's `mac` field matches the
   system's MAC, that script runs automatically and the menu is skipped until
   afterward.
5. Enters the interactive menu loop.

See [CONFIG.md](CONFIG.md) for the configuration format and behaviour.

## Debug output

With `--debug`, diagnostic lines are written to **stderr** in the form:

```
jump-menu: [DEBUG] <message>
```

They cover network detection, MAC normalization and comparison, variable
expansion, and other internal state. Redirect stderr to a log when capturing
output, e.g.:

```sh
./jump-menu --debug --url https://server.example.com/js/menu.ini 2>menu.log
```

## Dependencies

`jump-menu` exits at startup if a required tool is missing:

- **`whiptail`** — required. Without it the UI cannot run.
- **`curl` *or* `wget`** — at least one is required. `curl` is preferred when
  both are present; `wget` is used as a fallback.

These checks are performed by `check_dependencies` before any menu logic.

## Exit codes

The script exits `0` on a clean shutdown (operator cancels the menu, or selects
an internal `back` at the top level). It exits non-zero when:

- A dependency is missing.
- A command-line option is invalid or misused.
- An error dialog is shown and the only sensible action is to abort (e.g. no
  URL available, initial menu download/parse/validation failure).

Errors from individual menu actions (a script returning non-zero, a failed
submenu load, etc.) are reported via `whiptail` dialogs and the menu loop
continues — they do not terminate the program.

## Help text

`--help` prints:

```
Usage: jump-menu [-d|--debug] [-u|--url URL] [-f|--file PATH]
  -d, --debug      Enable debug output (printed to stderr)
  -u, --url URL     Menu configuration URL
  -f, --file PATH   Menu configuration file (local)
  -h, --help        Show this help message

If no URL or file is provided, the URL is read from
/proc/cmdline (menu-url=...) or prompted via whiptail.

The --url and --file options are mutually exclusive.

Use --debug to troubleshoot MAC auto-select and other issues.
```