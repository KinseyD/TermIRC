# Configuration

## File locations

- Config: `~/.config/termirc/config.toml` (Windows:
  `C:\Users\<you>\.config\termirc\config.toml`). Override per run with
  `termirc -c <PATH>` / `--config <PATH>` — works before any subcommand.
- Logs: `~/.config/termirc/logs/`, daily rotation, 7 days kept. Logs
  contain no chat content and no passwords.
- The config is read once at startup. There is no reload; edit the file
  and start a new process.

## Minimal server entry

```toml
[servers.libera]
username = "YourName"
nickname = "YourName"
server = "irc.libera.chat"
use_tls = true
port = 6669
channels = ["#termirc"]      # joined on every startup, in every mode
queries = ["alice", "bob"]   # query buffers opened at startup
```

- `password` is optional (server password or NickServ-style token
  depending on the network).
- `<name>` in `[servers.<name>]` is the identity used by
  `termirc send` and stdio lines (`libera/...`), matched
  case-insensitively.

## All supported keys

`config.example.toml` in the repository root documents every key. The
optional ones:

### SASL authentication

```toml
[servers.libera]
# ... as above ...
sasl_username = "YourName"   # all-or-nothing pair:
sasl_password = "secret"     # both keys or neither
```

SASL PLAIN is negotiated automatically via IRCv3 CAP when both keys
are present. A SASL failure is permanent for that connection attempt.

### SOCKS5 proxy (Tor-ready)

```toml
[servers.libera.proxy]
host = "127.0.0.1"
port = 9050
# username = "..."   # optional
# password = "..."   # optional
```

DNS also resolves through the proxy, so a Tor control port needs no
extra setup.

### History persistence (TUI mode only)

```toml
[history]
persist = true
retention_days = 30
exclude = ["libera/#noise"]   # buffers never persisted
```

SQLite archive next to the logs. Headless modes (`--listen`, `send`,
`--stdio`) never touch the history database.

### UI

```toml
[ui]
language = "en"   # built-in: "en", "zh-CN"
[theme]           # optional per-role color overrides, see config.example.toml
```

## First run without a config file

The interactive TUI opens a setup wizard that writes the config for
you. Headless modes have no wizard: `--listen` and `--stdio` with no
servers configured is an error, and `send` fails with an unknown-server
error (exit code 2). When automating, always write the config file (or
a dedicated one passed with `-c`) before starting a process.

## Validation checklist for generated configs

1. `nickname` present and unique per concurrently running instance —
   two processes with the same nickname collide (433).
2. `use_tls`/`port` consistent with the network (6667 plain, 6697 TLS
   typical).
3. SASL keys are a pair — one alone is a config error.
4. Channels start with `#` (or a valid channel prefix); they are
   joined automatically, so stdio/send never need to join them first.
