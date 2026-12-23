# server-guardian

A bash script that monitors server health and sends Telegram alerts when:

- CPU load average exceeds the number of cores
- RAM usage exceeds a configured threshold
- A systemd service has failed
- Disk usage exceeds a configured threshold

> 🎬 Video walkthrough: [server-guardian: Linux server monitoring with Telegram alerts in one Bash script](https://www.youtube.com/watch?v=Vh-EhlVGXL8)

> 📖 Full write-up (how it works, design choices, limitations): [alfiosalanitri.it/projects/server-guardian](https://www.alfiosalanitri.it/projects/server-guardian)

---

## Requirements

- `bash`, `curl`, `systemd`, `make`
- A Telegram bot token and chat ID ([how to create a bot](https://core.telegram.org/bots#how-do-i-create-a-bot))

---

## Install

### 1. Download and extract the latest release

```bash
curl -LO https://github.com/alfiosalanitri/server-guardian/releases/latest/download/server-guardian.tar.gz
tar -xzf server-guardian.tar.gz
sudo mv server-guardian-v*/ /opt/server-guardian
cd /opt/server-guardian
```

> The extracted folder must stay at this path after installation — the systemd units are symlinked directly from it.

### 2. Run the installer

```bash
sudo make install
```

`install.sh` refuses to run without root — `make install` (without `sudo`) stops immediately with an error.

The installer is interactive and will ask you, one step at a time:

- Telegram bot token and chat id ([how to create a bot](https://core.telegram.org/bots#how-do-i-create-a-bot))
- Minutes between repeated alerts
- Whether to monitor CPU, RAM, systemd services and disk space, and their thresholds

Your answers are written to `.env` (`chmod 600`, root-only). Re-running `sudo make install` later detects the existing `.env` and asks whether to reconfigure it, so upgrades don't require answering the questions again.

> Upgrading from an install that predates this file? If a `.config` from a previous version is found and no `.env` exists yet, the installer migrates it to `.env` automatically — no need to re-enter your Telegram credentials.

Besides writing `.env`, the installer also:

1. Sets ownership (`root:root`) and file permissions
2. Generates `systemd/guardian.service` with the correct install path
3. Symlinks both units into `/etc/systemd/system/`
4. Enables and starts the `guardian.timer` (runs every minute)

### 3. Verify the installation

```bash
# Check the timer is active
systemctl status guardian.timer

# Send a test message to your Telegram chat
sudo /opt/server-guardian/guardian.sh --test
```

---

## Uninstall

```bash
sudo make uninstall
```

Stops and disables the timer, removes the symlinks from `/etc/systemd/system/`, and reloads systemd. The repository directory is left untouched.

---

## Version and updates

```bash
make version
```

Prints the currently installed version, read from the `VERSION` file shipped in the release archive.

```bash
sudo make update
```

Run this on a production server to update an existing install to the latest GitHub release. It:

1. Compares the local `VERSION` against the latest release tag on GitHub
2. Asks for confirmation if a newer version is available
3. Downloads and extracts the release tarball
4. Overwrites `guardian.sh`, `install.sh`, `update.sh`, `Makefile`, `README.md`, `LICENSE`, `.env.demo`, `VERSION` and `systemd/guardian.timer`
5. Reloads systemd if the timer is installed

`.env`, `systemd/guardian.service` and the runtime state files (`send-alert.txt`, `top-report.txt`) are never part of the release archive, so your configuration and alert history are left untouched.

---

## Configuration

Options can be set in `.env` (written interactively by `sudo make install`) or overridden at runtime via CLI flags. CLI flags always take precedence.

### .env variables

| Variable | Description | Default |
|---|---|---|
| `telegram_bot_token` | Telegram bot token | _(required)_ |
| `telegram_user_chat_id` | Telegram chat ID | _(required)_ |
| `send_alert_every_minutes` | Minimum minutes between repeated alerts | 60 |
| `watch_cpu` | `1` to monitor CPU, `0` to skip | — |
| `cpu_warning_level` | `high` (1 min avg), `medium` (5 min avg), `low` (15 min avg) | `medium` |
| `watch_ram` | `1` to monitor RAM, `0` to skip | — |
| `memory_perc_limit` | RAM usage percentage threshold | — |
| `watch_services` | `1` to monitor failed systemd services, `0` to skip | — |
| `watch_hard_disk` | `1` to monitor disk space, `0` to skip | — |
| `disk_space_perc_limit` | Disk usage percentage threshold | — |
| `watch_supervisor` | `1` to monitor failed supervisor (supervisorctl) processes, `0` to skip | `0` |

### CLI flags

| Flag | Description |
|---|---|
| `--warn-every N` | Minutes between repeated alerts |
| `--watch-cpu 0\|1` | Enable/disable CPU monitoring |
| `--watch-ram 0\|1` | Enable/disable RAM monitoring |
| `--watch-services 0\|1` | Enable/disable failed service monitoring |
| `--watch-hard-disk 0\|1` | Enable/disable disk monitoring |
| `--watch-supervisor 0\|1` | Enable/disable supervisor (supervisorctl) failed process monitoring |
| `--cpu-warning-level high\|medium\|low` | CPU alert sensitivity |
| `--memory-limit N` | RAM percentage threshold |
| `--disk-space-limit N` | Disk percentage threshold |
| `--config /path` | Path to a custom config file |
| `--config-telegram-variable-token NAME` | Variable name for the bot token in a custom config |
| `--config-telegram-variable-chatid NAME` | Variable name for the chat ID in a custom config |
| `--test` | Send a test message to verify the bot is working |
| `-h, --help` | Show help |

### Advanced example: custom config with CLI overrides

```bash
sudo /opt/server-guardian/guardian.sh \
  --warn-every 30 \
  --watch-cpu 1 --cpu-warning-level high \
  --watch-ram 1 --memory-limit 60 \
  --watch-services 0 \
  --watch-hard-disk 0 \
  --watch-supervisor 1 \
  --config /home/myuser/.guardian.conf \
  --config-telegram-variable-token MY_TELEGRAM_TOKEN \
  --config-telegram-variable-chatid MY_CHAT_ID
```

---

## Systemd units

The timer fires every minute (`OnCalendar=minutely`), matching the original crontab schedule.

**`systemd/guardian.timer`** — committed to the repository:

```ini
[Unit]
Description=Run server-guardian every minute

[Timer]
OnBootSec=1min
OnCalendar=minutely
AccuracySec=1s

[Install]
WantedBy=timers.target
```

**`systemd/guardian.service`** — generated by `install.sh` (not committed, contains the absolute install path):

```ini
[Unit]
Description=Server Guardian - monitor CPU, RAM, services and disk
After=network.target

[Service]
Type=oneshot
User=root
WorkingDirectory=/opt/server-guardian
ExecStart=/opt/server-guardian/guardian.sh
StandardOutput=null
StandardError=null
```

Both files are symlinked into `/etc/systemd/system/` by the installer so updates to the repository are picked up automatically without re-running `install.sh`.

---

## Test

### Test the Telegram bot connection

```bash
sudo /opt/server-guardian/guardian.sh --test
```

Sends a test message and exits 0 on success, exits 1 with a diagnostic if the Telegram API returns an error.

### Run the automated test suite

```bash
make test
```

16 tests covering all monitoring paths and edge cases. Each test runs in an isolated temporary directory using stubbed system commands (`curl`, `lscpu`, `uptime`, `free`, `df`, `systemctl`) — no real Telegram credentials or server resources required.
