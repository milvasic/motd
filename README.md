# motd

A single-file Bash script that displays a system information dashboard at login (Message of the Day).

Shows hostname, distro, kernel, health summary, CPU load, memory, disk, uptime, and more. Supports a `--full` mode for extended output including swap, Docker containers, logged-in users, private/public IP, last login, and failed SSH logins.

## Install

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/milvasic/motd/refs/heads/main/install.sh)"
```

This installs `motd` to `/usr/local/bin`. If a previous version is already installed, the installer will prompt you to upgrade.

For non-interactive environments (CI, scripts), pass `--yes` to auto-approve upgrades:

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/milvasic/motd/refs/heads/main/install.sh)" -- --yes
```

`wget` is also supported if `curl` is not available.

## Uninstall

```sh
bash -c "$(curl -fsSL https://raw.githubusercontent.com/milvasic/motd/refs/heads/main/install.sh)" -- --uninstall
```

This removes `motd` from `/usr/local/bin`.

## Usage

```
motd [show] [--full | -f]
motd install
motd update
motd completions <shell>
motd version | --version | -v
motd help | --help | -h
```

| Command                      | Description                                                              |
| ---------------------------- | ------------------------------------------------------------------------ |
| `show`                       | Display the system dashboard (default — `motd` with no args runs `show`) |
| `install`                    | Install optional tools (figlet, lm-sensors, curl) used by `--full` mode  |
| `update`                     | Self-update `motd` to the latest version via its installer               |
| `completions bash\|zsh`      | Output a shell completion script for the given shell                     |
| `version`, `--version`, `-v` | Print the installed version                                              |
| `help`, `--help`, `-h`       | Show usage help                                                          |

Run `motd` with no arguments for the standard view. Pass `--full` (or `-f`) for the extended view.

> **Note:** `motd install` installs _optional tools_ (figlet, lm-sensors, curl)
> that `motd` uses for extra output. This is unrelated to `install.sh`, which
> installs/updates/uninstalls the `motd` binary itself (see [Install](#install)
> and [Uninstall](#uninstall) below).

### Standard output

| Field           | Description                                                                                                                                                                                   |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Health          | OK or WARNING, with reasons (load/memory/disk/etc.)                                                                                                                                           |
| Load avg        | 1m / 5m / 15m load averages with process count                                                                                                                                                |
| Memory          | Used vs total in GiB with percentage bar                                                                                                                                                      |
| Disk            | Root filesystem used vs total with percentage bar                                                                                                                                             |
| Uptime          | Human-readable uptime                                                                                                                                                                         |
| Pending updates | Available and security updates (ESM Apps excluded); reads `update-notifier` cache when present, otherwise falls back to `apt-get` (cached 3 hours). ESM counts are included in `--full` mode. |

### Full mode (`--full` / `-f`)

Includes everything in the standard view, plus:

| Field      | Description                                                           |
| ---------- | --------------------------------------------------------------------- |
| CPU temp   | CPU temperature (via `sensors` or `/sys/class/thermal`, if available) |
| Swap       | Swap used vs total with percentage bar                                |
| Docker     | Number of running containers (if Docker is present)                   |
| Users      | Logged-in users and unique count                                      |
| Private IP | First IP from `hostname -I`                                           |
| Public IP  | Public IP address (requires `curl`, cached 3 hours)                   |
| Last login | Last login time for the current user                                  |
| Failed SSH | Failed SSH login attempts in the last 10 days (requires `journalctl`) |

### Auto-run on login

To show the dashboard automatically on each login, add to `~/.bashrc` or `~/.zshrc`:

```sh
motd
```

Or for full mode:

```sh
motd --full
```

### Self-update

```sh
motd update
```

Downloads and runs the latest installer from GitHub, replacing the installed binary.

### Shell completions

`motd` can generate completion scripts for bash and zsh.

**Bash** — add to `~/.bashrc`:

```sh
source <(motd completions bash)
```

**Zsh** — add to `~/.zshrc`:

```sh
source <(motd completions zsh)
```

Or install to a completions directory on your `$fpath`:

```sh
motd completions zsh > "${fpath[1]}/_motd"
```

## Optional dependencies

`motd` works without any extra packages. The following are used when available:

| Tool         | Purpose                                              |
| ------------ | ---------------------------------------------------- |
| `figlet`     | Renders the hostname as a large ASCII banner         |
| `curl`       | Fetches public IP (in `--full` mode, cached 3 hours) |
| `lm-sensors` | CPU temperature in `--full` mode                     |

If optional tools are missing and the terminal is interactive, `motd` will offer to install them via `apt`.

## Contributing

Issues and pull requests are welcome. Please keep changes minimal and focused.

## License

[MIT](LICENSE)
