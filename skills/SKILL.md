---
name: termirc
description: Drive TermIRC, a terminal IRC client, from an AI agent — send messages, monitor channels, and run scripted sessions headlessly without a terminal UI.
---

# TermIRC for AI agents

TermIRC (`termirc`) is a terminal IRC client, but every automation entry
point is headless: no terminal setup, no TUI, no interaction required.
Use these entry points instead of trying to drive the TUI.

## Entry points

| Mode | Command | Use when |
| --- | --- | --- |
| One-shot send | `termirc send SERVER/TARGET "text"` | A single message from a script or CI step. |
| Listen | `termirc --listen` | Read-only monitoring of configured channels on stdout. |
| Stdio | `termirc --stdio` | A long-lived bidirectional session you drive line by line. |
| Interactive TUI | `termirc` | Only when a human is at the keyboard. Never automate the TUI. |

Read the mode you need before acting:

- One-shot delivery and its exit codes → [headless-modes.md](headless-modes.md#send-mode)
- Monitoring traffic → [headless-modes.md](headless-modes.md#listen-mode)
- Bidirectional scripting (send + read replies) → [headless-modes.md](headless-modes.md#stdio-mode)
- Config file format and paths → [configuration.md](configuration.md)
- Slash commands available inside the TUI / raw IRC lines in stdio → [slash-commands.md](slash-commands.md)

## Rules of engagement

1. **Config is read once at startup.** Edit `~/.config/termirc/config.toml`
   (or pass `-c <PATH>`), then start a new process; there is no reload.
2. **Nickname collisions fail.** A running TermIRC occupies the configured
   nickname; the server rejects a second one with 433. Give scripts their
   own `[servers.<name>]` entry with a distinct nickname.
3. **512-byte wire limit.** Text over 512 bytes or containing control
   characters is rejected locally (exit code 2 for `send`); split long
   payloads yourself.
4. **Never send credentials anywhere except the config file.** Passwords
   stay in TOML; logs never contain chat content or passwords.
5. **Prefer `--stdio` over repeated `send`** when you need replies or
   more than one message: one connection, one process, line protocol.

## Quick recipe: announce a build result

```bash
termirc send libera/#ci "build 42 passed"
```

Exit 0 = sent (handed to the connection, not server-confirmed);
exit 2 = bad arguments/target/text; exit 3 = could not connect, join,
or deliver. Treat 2 as your bug, 3 as transient network/server state.

## Quick recipe: watch a channel and react

```bash
termirc --stdio <<'EOF'
libera/#termirc hello from the bot
EOF
```

Keep the process alive with a coprocess to receive traffic on stdout
while writing commands to stdin; each stdout line is
`[HH:MM:SS][server[/#channel]][nick] text`. See
[headless-modes.md](headless-modes.md#stdio-mode) for the exact grammar.
