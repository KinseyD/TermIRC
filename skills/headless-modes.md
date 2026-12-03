# Headless modes

All three modes print traffic as one line per event with UTC
`HH:MM:SS` timestamps:

```
[14:32:05][libera/#termirc][alice] hello
[14:32:41][libera/#termirc][bob] * waves      <- CTCP ACTION
[14:33:02][libera][connected]
```

Nothing is written to the history database in any headless mode, even
with `[history] persist = true`. MOTD and console chatter are never
printed. Errors go to stderr; stdout carries traffic only.

## Send mode

One-shot delivery: connect to one server, send one PRIVMSG, exit.

```bash
termirc send libera/#termirc "deploy done"     # channel message
termirc send libera/alice "hi"                 # private message
echo "build 42 passed" | termirc send libera/#ci -
termirc send libera "WHOIS alice"              # raw IRC line to the server
termirc -c other.toml send libera/#ci "done"   # alternate config
```

- `SERVER` is the `[servers.<name>]` config key, case-insensitive.
  `TARGET` is a `#channel` or a nickname; omit `SERVER/TARGET` and the
  message is sent as one raw IRC command line (spell `JOIN`, not
  `/join` — no slash).
- Message `-` reads the text from stdin (one trailing newline stripped).
- Only the named server connects; only the target channel is joined.
  A channel join shows on the network as JOIN + QUIT around the message.
- Text goes out verbatim: no slash-command parsing, no line splitting.
- Exit codes: `0` sent; `2` locally rejected (bad arguments, unknown
  server, invalid text — your bug); `3` not delivered (connect/JOIN
  failure or timeout, message dropped — retry or investigate the log).
- "Sent" means handed to the connection, not acknowledged by the server.
- Replies are not printed. If you need the WHOIS output or similar,
  use stdio mode.
- Cannot be combined with `--listen` or `--stdio`.

## Listen mode

Read-only monitoring: connect to every configured server, join the
configured channels, print incoming chat to stdout, never send anything.

```bash
termirc --listen          # add -c <PATH> for another config file
```

- Nothing is ever sent — no messages, no replies, no pings back. The
  configured JOINs still happen; that is what makes channel traffic
  visible.
- Printed: channel chat, actions (`* text`), query messages,
  `[time][server] connected`/`disconnected` status lines.
- No terminal setup, no stdin; `--listen` with no configured servers
  is an error (no setup wizard exists headlessly).
- Ctrl+C terminates.

Use listen mode when the agent only consumes traffic (alerts, logs,
summarization). Anything that writes back belongs in stdio mode.

## Stdio mode

Fully bidirectional: connects like listen mode, then reads one command
per line from stdin and prints traffic to stdout until stdin closes.

```bash
termirc --stdio
```

Input grammar — the text before the first space is the conversation,
everything after is sent verbatim; blank lines are ignored:

```
libera/#termirc deploy done      <- PRIVMSG to a channel
libera/alice hi                  <- PRIVMSG to a nickname
libera WHOIS alice               <- raw IRC command to the server
libera JOIN #newchan             <- join; #newchan traffic is printed from then on
```

- Raw commands carry no leading slash. Any raw IRC line is allowed
  (WHOIS, MODE, TOPIC, PART, ...).
- A line waits until its server is connected and, for a channel
  target, the channel is joined — input piped in immediately still
  goes out once the connection is ready.
- A line is refused (message on stderr) when the server stopped trying
  or the channel is not joined. Refused lines make the exit code 3 if
  stdin has already closed, 0 otherwise.
- Closing stdin ends the session (QUIT sent; exit 0, or 3 with an
  undelivered refused line). Ctrl+C also works.
- Cannot be combined with `--listen` or `send`.

### Driving from a program

Keep the process alive with a coprocess and speak line protocol:

```python
import subprocess, threading, queue

p = subprocess.Popen(["termirc", "--stdio"],
                     stdin=subprocess.PIPE, stdout=subprocess.PIPE,
                     text=True, bufsize=1)

def reader(sink):
    for line in p.stdout:
        sink.put(line.rstrip("\n"))

traffic = queue.Queue()
threading.Thread(target=reader, args=(traffic,), daemon=True).start()

p.stdin.write("libera/#termirc checking in\n"); p.stdin.flush()
# drain traffic from `traffic` as needed; close stdin to end the session
p.stdin.close()
```

Keep the reader on its own thread: the server replies asynchronously,
and the process never interleaves a reply with your command's ack
(there is no ack — delivery is visible only as traffic).

## Which mode for which job

| Job | Mode |
| --- | --- |
| Ping a channel once from CI | `send` |
| Archive/monitor a channel, never write | `--listen` |
| Chatbot, reactive responder, need WHOIS/NAMES | `--stdio` |
| Raw line, no replies needed (e.g. `MODE +o`) | `send SERVER "LINE"` |
| Need replies to a raw line | `--stdio` with `SERVER LINE` |
