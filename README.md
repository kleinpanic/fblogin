/¯¯¯¯/\¯¯¯¯\·. ''/¯¯¯¯/\¯¯¯¯\·. |¯¯¯¯|`·.'          '/¯¯¯¯/\¯¯¯¯\`·.''/¯¯¯¯/\¯¯¯¯\·.  |¯¯¯¯|`·.'/¯¯¯¯/`·.         
|`·.·´`·|::'¯¯¯¯`·.\|·´`·.·´|:/____/`·.|`·.·´`·|:::'          |·´`·.·´|::|`·.·´`·|:::|`·.·´`·|:::¯¯¯¯`·.\|.·´`·.·|:::|.·´`·.·|\¯¯¯¯\`·. 
|`·.·´`·|\¯¯¯¯\·.¨ '|·´`·.·´|:\¯¯¯¯\·./|`·.·´`·|::|¯¯¯¯|`·.|·´`·.·´|::|`·.·´`·|:::|`·.·´`·|:\¯¯¯¯\·. ¨|.·´`·.·|:::|.·´`·.·|:|`·.·´`·|:::'
|____|::¯¯¯¯`·.\''\____\/____/`·.'\____\/____/`·.''\____\/____/`·.''\____\/____/`·. |____|:::|____|:|____|:::'
'`·.:::::`·.¨ ¨ ¨ ¨ ¨ '  `·.::::::::::::'`·./  `·.::::::::::::'`·./' '`·.:::::::::::::`·./'  `·.::::::::::::'`·./ '`·.:::::`·.'`·.:::::`·`·.::::`·. 

# fblogin — framebuffer login for tty1

[![CI](https://github.com/kleinpanic/fblogin/actions/workflows/ci.yml/badge.svg)](https://github.com/kleinpanic/fblogin/actions/workflows/ci.yml)

Framebuffer greeter in C that:
- draws directly to **fbdev** (`/dev/fb0`, 16/32 bpp; no X/Wayland),
- authenticates via **PAM** (service `fblogin`; fingerprints through `pam_fprintd` if your stack has it),
- holds a **logind greeter session** while it waits, then opens the user's session on **tty1**,
- execs the user's **login shell** on the same VT.

---

## Quick start

```bash
# Debian/Ubuntu build deps (libsystemd-dev is optional: enables sd-login checks)
sudo apt-get install -y build-essential pkg-config libpam0g-dev libsystemd-dev
# runtime, for fingerprints only
sudo apt-get install -y fprintd libpam-fprintd

# build + install (setuid binary, unit, pam file, banner, manpage)
make
sudo make install-all

# log file (used when debug logging is on)
sudo install -d -m 0755 /var/log/fblogin
sudo install -m 0640 /dev/null /var/log/fblogin/fblogin.log
sudo chown root:adm /var/log/fblogin/fblogin.log

sudo systemctl daemon-reload
sudo systemctl enable --now fblogin@tty1.service
```

Or let `./setup.sh` do all of it (see [setup.sh](#setupsh)).

Switch to tty1 and log in. You land in a login shell on tty1; start your session from there (e.g., `startx`).

---

## Contents

- [Scope](#scope)
- [Features](#features)
- [Repository layout](#repository-layout)
- [Build/install targets](#buildinstall-targets)
- [Systemd integration](#systemd-integration)
- [PAM stack](#pam-stack)
- [Authentication flow](#authentication-flow)
- [Session model](#session-model)
- [TTY/signals](#ttysignals)
- [Logging modes](#logging-modes)
- [Xauthority/startx notes](#xauthoritystartx-notes)
- [setup.sh](#setupsh)
- [Man page](#man-page)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Contributing / License / Docs](#contributing--license--docs)

---

## Scope

**Is**
- Greeter for **tty1** using fbdev.
- PAM client that opens a proper **logind** session.
- Hands control to a login shell; session startup remains user-controlled.

**Is not**
- Full display manager (no seat juggling, no VT switching).
- Compositor or X/Wayland launcher.
- Aggressive manager of `.Xauthority` (guidance only).

---

## Features

- **Env-aware logging**
  - `FBLOGIN_DEBUG=1` toggles debug.
  - `FBLOGIN_LOG_FILE=…` pins a global log file (no per-user switch).
  - `SIGUSR1` reopens the forced log (for logrotate).
- **CLI**
  - `-h/--help`, `-V/--version` (from `include/version.h`)
  - `-d/--debug`
  - `--log-file=/path` (implies debug; pins logging)
  - `--no-fp` (skip the fingerprint attempt)
  - `--fp-max=N` (1–9; only written to the debug log, PAM decides real retries)
  - `--dev` (relax the in-session guard; ignored under systemd)
- **Other env**: `FBLOGIN_FINGERPRINT=0`, `FBLOGIN_DEV=1`, `FBLOGIN_CMATRIX=1` (matrix background)
- **Greeter keeper**
  - Greeter PAM session (`XDG_SESSION_CLASS=greeter`) in a child, held open until login, then closed.
- **sd-login diagnostics** + in-session guard (if built with libsystemd)
- **Self-pipe signal wakeups** (no SA_RESTART surprises)

Build-time switches live in `include/config.h` (`FBLOGIN_WITH_FPRINTD`, `FBLOGIN_STRICT_SESSION`, `FBLOGIN_DEFAULT_FBDEV`, …); override with `-D` in `CFLAGS`.

---

## Repository layout

```
include/
  config.h  fb.h  font8x8_basic.h  input.h  pam_auth.h  ui.h  version.h
man/
  fblogin.1
src/
  fb.c  input.c  pam_auth.c  ui.c  main.c
system/
  systemd/fblogin@.service
  pamd/fblogin
  issue/issue.fblogin
docs/
  ARCHITECTURE.md  CHANGELOG.md  Contributing.md  TODO.md
.github/
  workflows/ci.yml  dependabot.yml
Makefile
setup.sh
README.md
```

---

## Build/install targets

Variables:
- `PREFIX=/usr/local` (default)
- `BINDIR=$(PREFIX)/bin`
- `MANPREFIX=$(PREFIX)/share/man`, `MAN1DIR=$(MANPREFIX)/man1`
- `ISSUE_FILE=system/issue/issue.fblogin`, `ISSUE_DEST=/etc/issue.fblogin`
- `DESTDIR` (staging root)

libsystemd is picked up automatically through `pkg-config`; build without it with `make SYSTEMD_CFLAGS= SYSTEMD_LIBS=`.

Targets:
```make
make                 # build
make debug|release|asan

sudo make install            # binary, setuid root (4755)
sudo make install-systemd    # /etc/systemd/system/fblogin@.service
sudo make install-pam        # /etc/pam.d/fblogin
sudo make install-issue      # /etc/issue.fblogin (optional)
sudo make install-man        # manpage (gzipped)
sudo make install-all        # all above

sudo make uninstall
sudo make uninstall-systemd
sudo make uninstall-pam
sudo make uninstall-issue
sudo make uninstall-man
sudo make uninstall-all
```

Uninstall is symmetric with defaults. If you changed `PREFIX`/`MAN*`, pass the same values to uninstall.

The unit's `ExecStart` is `/usr/local/bin/fblogin`, so change it too if you install elsewhere.

---

## Systemd integration

Installed unit (`system/systemd/fblogin@.service`):

```ini
[Unit]
Description=Framebuffer Login on %I
Documentation=man:systemd-logind.service(8) man:logind.conf(5)
After=systemd-user-sessions.service systemd-logind.service plymouth-quit-wait.service
Wants=systemd-logind.service
Conflicts=getty@%i.service
ConditionPathExists=/dev/%I

[Service]
TTYPath=/dev/%I
TTYReset=yes
TTYVHangup=yes
StandardInput=tty
StandardOutput=tty
StandardError=tty

# fblogin does PAM itself; no PAMName here.
Environment=FBLOGIN_DEBUG=0
Environment=FBLOGIN_LOG_FILE=/var/log/fblogin/fblogin.log
# Environment=FBLOGIN_CMATRIX=1

ExecStart=/usr/local/bin/fblogin
Type=simple
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target
```

Turn debug logging on with a drop-in (`sudo systemctl edit fblogin@tty1.service`):

```ini
[Service]
Environment=FBLOGIN_DEBUG=1
Environment=FBLOGIN_LOG_FILE=/var/log/fblogin/fblogin.log
```

Logrotate (`/etc/logrotate.d/fblogin`, written by `setup.sh`):

```conf
/var/log/fblogin/fblogin.log {
  rotate 7
  daily
  missingok
  notifempty
  compress
  create 0640 root adm
  postrotate
    systemctl kill -s SIGUSR1 fblogin@tty1.service 2>/dev/null || true
  endscript
}
```

---

## PAM stack

Shipped `/etc/pam.d/fblogin` (`system/pamd/fblogin`), used for both the greeter and user sessions:

```
auth    optional                   pam_issue.so issue=/etc/issue.fblogin
auth    [success=1 default=ignore] pam_fprintd.so max_tries=3
auth    requisite                  pam_nologin.so
auth    required                   pam_unix.so nullok

account required                   pam_unix.so

password required                  pam_unix.so nullok sha512 shadow

session required                   pam_limits.so
session required                   pam_env.so readenv=1
session optional                   pam_loginuid.so
session optional                   pam_lastlog2.so
session optional                   pam_systemd.so
session required                   pam_unix.so
```

- `pam_loginuid.so` sets `/proc/self/loginuid`.
- `pam_systemd.so` registers the session with logind (class `greeter` for the keeper, `user` for logins).
- Known issue: `success=1` on the fprintd line only jumps over `pam_nologin`, so `pam_unix` still runs after a fingerprint match and an empty password fails it for accounts that have a password. Adjust the stack for your distro if fingerprint-only login is what you want.

---

## Authentication flow

- Username field first; `Tab` toggles focus.
- Enter on the username with an empty password (and fingerprints enabled): run the PAM stack with an empty password so `pam_fprintd` can match.
- On success: welcome screen → stop greeter keeper → exec user's login shell.
- On failure: "fingerprint failed; enter password", focus moves to the password field, and Enter there authenticates via PAM with the typed password.
- The password buffer is wiped right after each PAM call.

Disable fingerprints:
- `--no-fp` or `FBLOGIN_FINGERPRINT=0` (or build with `-DFBLOGIN_WITH_FPRINTD=0`).

---

## Session model

- Runs on **tty1** (`TTYPath=/dev/tty1` via the `fblogin@tty1` instance).
- Opens the user **PAM** session (`pam_authenticate` → `pam_acct_mgmt` → `pam_setcred` → `pam_open_session`); logind sees a `tty` session.
- In a child: exports the PAM env, `setsid` + controlling TTY, `initgroups`/`setgid`/`setuid`, `chdir` to `$HOME`, sets `HOME/SHELL/USER/LOGNAME` (+ fallback `PATH`), execs the shell as a login shell (`-zsh -l` style).
- When the shell exits, the PAM session is closed and the greeter comes back.
- Start the graphical session from that shell (e.g., `startx`).

---

## TTY/signals

- `SIGTERM`: graceful shutdown via self-pipe to break `poll(2)`.
- `SIGUSR1`: reopen the forced log file (done in the main loop, not in the handler).
- `SIGINT`, `SIGQUIT`, `SIGTSTP`: ignored by the greeter; reset to defaults for your shell.

Keys:
- `Tab` toggle focus, `Backspace` delete, `Ctrl-U` clear focused field, `Ctrl-R` / `Ctrl-D` clear both fields (Ctrl-D does not reboot).
- Printable ASCII only; username up to 63 chars, password up to 127.

---

## Logging modes

Logging only happens with `FBLOGIN_DEBUG=1`, `--debug` or `--log-file`.

- **Forced global**: `FBLOGIN_LOG_FILE=/var/log/fblogin/fblogin.log` or `--log-file=/path`. Stays on that file and never switches. `SIGUSR1` triggers reopen.
- **Default**: pre-user logs to `/tmp/fblogin-$pid.log`; once a username is entered, switches to `$HOME/.fblogin.log` (or `/tmp/fblogin-$user.log`), 0600 and chowned to the user. These are opened with `O_NOFOLLOW` and refused if they're hard links or owned by someone else.
- Logs contain usernames and PAM messages, never the password or its length.

---

## Xauthority/startx notes

Do not export `XAUTHORITY` globally in `~/.zshenv`.

If keeping Xauthority under `XDG_RUNTIME_DIR` **only on tty1**, add to `~/.config/zsh/.zlogin`:

```zsh
if [[ -z "$DISPLAY" && -z "$SSH_TTY" && "$(tty)" == "/dev/tty1" ]]; then
  if [[ -n "$XDG_RUNTIME_DIR" && -O "$XDG_RUNTIME_DIR" ]]; then
    AUTH="${XDG_RUNTIME_DIR}/x11/Xauthority"
    install -d -m 700 -- "${AUTH:h}"
    if [[ ! -L "$HOME/.Xauthority" || "$(readlink -f "$HOME/.Xauthority" 2>/dev/null)" != "$AUTH" ]]; then
      rm -f -- "$HOME/.Xauthority"
      ln -s -- "$AUTH" "$HOME/.Xauthority"
    fi
    # exec startx    # optional
  fi
fi
```

`~/.xinitrc` should not hard-set `XAUTHORITY`; let `xinit/xauth` manage cookies. It can export env to user services if needed.

---

## setup.sh

`./setup.sh` (re-runs itself with `sudo`) does, in order:
- installs build deps with apt, dnf or pacman,
- builds as the invoking user (`make`),
- `make install-all` + `systemctl daemon-reload`,
- creates `/var/log/fblogin/fblogin.log` (root:adm, 0640) and `/etc/logrotate.d/fblogin`,
- adds a drop-in turning on `FBLOGIN_DEBUG=1` with the global log file,
- disables `getty@tty1` (tty2 keeps its getty as a recovery console),
- enables `fblogin@tty1` and prints status.

---

## Man page

Install via `make install-man`, then `man fblogin`. Preview without installing: `man -l man/fblogin.1`.

---

## Security

- Binary is **setuid root** (4755) and refuses to run unless euid is 0 and stdin is a TTY.
- PAM handles credentials; the password lives only in a fixed buffer that is wiped (`explicit_bzero`) after each attempt, and conversation responses are wiped on error paths.
- Greeter session isolated in its own child; user session opened/closed explicitly; PAM env exported only in the session child.
- Framebuffer, log and pipe fds are close-on-exec, so your shell doesn't inherit them.
- Minimal signal surface; blocking calls interrupted safely.

---

## Troubleshooting

- **stdin is not a TTY**: start via `fblogin@tty1.service` on a VT.
- **fblogin must be setuid root**: install with `sudo make install`.
- **PAM session failed (TTY busy / inside a session)**: use a free VT; don't launch inside an existing session unless `--dev`.
- **polkit prompts missing**: ensure DE/WM started from the tty-backed session (`loginctl` should show `TYPE=tty`).
- **fingerprint never matches**: enroll with `fprintd-enroll`, confirm sensor support, check the [PAM stack](#pam-stack) note; disable with `--no-fp` if needed.
- **logs break after rotation**: use the provided logrotate and `SIGUSR1` reopen; ensure forced global logging is configured.
- **no /dev/fb0**: fbdev not exposed; current code targets fbdev, not DRM/KMS.

---

## Contributing / License / Docs

- Contribution guide: `docs/Contributing.md`
- Architecture notes: `docs/ARCHITECTURE.md`
- Changelog: `docs/CHANGELOG.md`
- CI: GitHub Actions builds with gcc and clang (`-Werror`, with and without libsystemd) and runs shellcheck on `setup.sh`.
- License: MIT (see `LICENSE`).
