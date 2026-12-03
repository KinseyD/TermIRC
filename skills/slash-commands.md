# Slash commands and raw IRC

Two command vocabularies exist. Pick the right one per mode:

| Context | Vocabulary | Slash prefix |
| --- | --- | --- |
| Interactive TUI composer | Slash commands (below) | Yes |
| `--stdio` input / `send` raw-line form | Raw IRC lines | **No** — send `JOIN #chan`, not `/join` |
| `send` message form (`send srv/#chan "text"`) | Plain text only, sent verbatim | None |

## Slash commands (TUI composer)

| Command | Behavior |
| --- | --- |
| `/join #channel` | Join or focus a channel on the current server. |
| `/part [#channel] [reason]` | Leave a channel; its buffer and history are kept. |
| `/query <nickname>` | Open a private conversation. |
| `/close` | Hide the current private conversation. |
| `/msg <target> <text>` | Send without switching conversation. |
| `/me <action>` | Send a CTCP ACTION (shows as `* nick action`). |
| `/nick <nickname>` | Request a nickname change. |
| `/topic [text]` | View or set the channel topic. |
| `/names [#channel]` | List channel members. |
| `/mode <target> <modes>` | Query/change channel or user modes. |
| `/whois <nick>` | WHOIS a user; replies land in the issuing buffer. |
| `/away [reason]` / `/back` | Set/clear away status. |
| `/connect [server]` / `/reconnect [server]` | Connect or restart a connection. |
| `/disconnect [server] [reason]` | Disconnect one server. |
| `/quit [reason]` | Exit TermIRC (Esc / Ctrl+C also exit). |
| `/config` | Reopen the setup wizard. |

Invalid or unavailable commands keep the original input for editing —
nothing is sent to the network on a parse failure.

These slash commands exist only in the TUI. In headless modes, express
the same intent as raw IRC lines via `--stdio` or `send`:

| TUI intent | Headless equivalent |
| --- | --- |
| `/join #chan` | stdio line `SERVER JOIN #chan`, or include `#chan` in `channels` before startup |
| `/msg target text` | stdio line `SERVER/target text`, or `termirc send SERVER/target "text"` |
| `/me text` | stdio line `SERVER/target PRIVMSG target :ACTION text` |
| `/whois nick` | stdio line `SERVER WHOIS nick` (reply arrives on stdout as `[time][server] 311 ...`) |
| `/part #chan` | stdio line `SERVER PART #chan :reason` |
| `/nick newnick` | stdio line `SERVER NICK newnick` |

## Raw IRC lines in headless modes

The text is transmitted byte-for-byte after the conversation prefix;
you are responsible for IRC line syntax (`COMMAND params`, trailing
parameter after ` :`). The 512-byte outbound wire limit applies to the
whole line.

## Error taxonomy

- Slash-command parse failure: input restored, nothing sent (TUI only).
- `send`: exit 2 = locally rejected before connecting (unknown server,
  empty/oversized/control-character text); exit 3 = connect/JOIN/send
  failure or timeout.
- stdio refused line: message on stderr, exit code 3 if stdin already
  closed.
