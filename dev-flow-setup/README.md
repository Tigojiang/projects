# Dev flow setup: tmux, panes and Claude Code

Everything runs on a remote Linux dev server. I connect from a Mac terminal over ssh. One tmux session holds about ten Claude Code sessions side by side. Each pane tells my Mac when Claude finishes. The whole layout comes back by itself after a reboot.

## 1. Layout

```text
Mac terminal
     |
     |  ssh dev
     v
dev server: the login shell attaches tmux session "work"

window 1: jobs
+----------+----------+----------+----------+----------+
| ● 0:     |   1:     |   2:     | ● 3:     |   4:     |
| topic A  | topic B  | topic C  | topic D  | topic E  |
|          |          |          |          |          |
| Claude   | Claude   | Claude   | Claude   | Claude   |
+----------+----------+----------+----------+----------+

window 2: general    same shape, 5 Claude columns
window 3: board      one full width pane, live job dashboard
```

- Windows group sessions by kind of work: jobs, general study and Q&A, and a dashboard.
- Every Claude pane is a full height column. All columns have equal width.
- A new Claude pane goes in the window that matches its topic.
- No stacked panes and no main-vertical layout.
- A ● on a border means that Claude finished and waits for me.

## 2. tmux

### Auto-attach on login

In `~/.bashrc`:

```bash
# Attach to tmux session "work" on ssh login, or create it.
# Not exec'd on purpose: a failed attach stays visible and leaves a usable shell.
if [[ -z "$TMUX" ]] && [[ -n "$SSH_CONNECTION" ]]; then
  tmux new -A -s work
fi

# Claude Code in bypass mode. Use it only on a machine you trust.
alias cl="claude --dangerously-skip-permissions"
```

### `~/.tmux.conf`

```tmux
set -g default-command "${SHELL}"   # panes start a plain shell, not a login shell
set -g history-limit 500000         # deep scrollback
set -s default-terminal "tmux-256color"
set -s escape-time 0                # Esc reaches Claude Code with no delay
set -g mouse on

# Disable alternate screen so VS Code terminal handles scrollback
set -ga terminal-overrides ',xterm*:smcup@:rmcup@'
set -ga terminal-overrides ',tmux*:smcup@:rmcup@'

set -g allow-passthrough on         # escape sequences such as notifications pass through tmux
set -s extended-keys on             # modified keys such as Shift+Enter reach Claude Code
set -as terminal-features 'xterm*:extkeys'

# Pane titles on top. Active pane in reverse video. A dot when Claude is done.
set -g pane-border-status top
set -g pane-border-format "#{?pane_active,#[reverse],}#{?@claude_done, ●,} #{pane_index}: #{pane_title} #[default]"

set -g status-right "#(~/bin/tmux-stats.sh) • #{host_short} • %Y-%m-%d %H:%M"
set -g status-right-length 80

set -g remain-on-exit on            # keep pane open when its command exits
```

### `~/bin/tmux-stats.sh`

```bash
#!/bin/bash
# For the tmux status bar: RAM in use, excluding reclaimable cache, and root disk use.
free -g | awk '/^Mem:/ {printf "RAM %d/%dG", $2-$7, $2}'
df -h / | awk 'NR==2 {printf "  Disk %s", $5}'
```

## 3. Panes

### Everyday commands

```bash
tmux split-window -h -t work:2 -c ~            # new column, then type: cl
tmux select-layout -t work:2 even-horizontal   # equal columns again
tmux respawn-pane -t work:2.3 -c ~             # restart a dead pane in its slot
```

- `remain-on-exit` keeps a dead pane in place. So `respawn-pane` restarts it without breaking the layout.
- Claude Code sets each pane title to the conversation topic.
- A Stop hook puts ● on the border when a reply ends. The next prompt clears it.

### Reading and driving other panes

```bash
tmux capture-pane -p -J -S -50 -t work:1.2      # screen plus 50 lines of history
tmux display -p -t work:1.2 '#{pane_in_mode}'   # must print 0 before sending keys
tmux send-keys -t work:1.2 "some command" Enter
```

A pane in copy mode eats keys sent with `send-keys`. Check `pane_in_mode` first.

Long text into a Claude prompt goes through a paste buffer. Then send Enter by itself. A long `send-keys -l` can hang.

```bash
printf '%s' "$MSG" | tmux load-buffer -b msg -
tmux paste-buffer -p -d -b msg -t work:1.2
tmux send-keys -t work:1.2 Enter
```

## 4. Done notifications on the Mac

```text
Claude finishes a reply in a pane
     |
     |  Stop hook runs pane_done.sh done
     v
dev server: ● on the pane border
            sends "title TAB body TAB pane id" to 127.0.0.1:8765
     |
     |  ssh RemoteForward 8765
     v
Mac: listener on 127.0.0.1:8765 shows a native notification
     |
     |  click sends the pane id to 127.0.0.1:8766
     |  ssh LocalForward 8766
     v
dev server: pane_jump_server.py selects that tmux window and pane
```

The title is the window, pane and topic, like "2.3 refactor parser". The body is the first line of the reply.

### Dev server: `~/.claude/hooks/pane_done.sh`

```bash
#!/bin/bash
# Claude Code hook. "done" (Stop): mark this tmux pane with ● and notify the Mac:
#   title "<window.pane> <topic>", body = first line of the reply, plus the tmux pane id (click jumps to it).
#   Sent to the Mac listener through the ssh RemoteForward on 127.0.0.1:8765; falls back to an iTerm alert (OSC 9).
# "clear" (UserPromptSubmit): remove the mark.
[ -n "$TMUX_PANE" ] || exit 0
case "$1" in
  done)
    tmux set -p -t "$TMUX_PANE" @claude_done 1
    ss -ltn | grep -q "127.0.0.1:8766 " || setsid nohup python3 ~/.claude/hooks/pane_jump_server.py >/dev/null 2>&1 < /dev/null &
    out=$(python3 -c '
import json, sys
try:
    path = json.load(sys.stdin).get("transcript_path")
    reply = topic = ai_title = ""
    for line in open(path):
        e = json.loads(line)
        m = e.get("message") or {}
        if e.get("type") == "assistant":
            t = " ".join(c.get("text", "") for c in m.get("content", []) if isinstance(c, dict) and c.get("type") == "text").strip()
            if t: reply = t
        elif e.get("type") == "ai-title":
            ai_title = e.get("aiTitle") or ai_title
        elif e.get("type") == "user" and isinstance(m.get("content"), str):
            u = m["content"].strip()
            # Fallback when Claude Code has not stored a title yet: latest request of 20+ chars (skips "yes"/"done").
            if len(u) >= 20 and not u.startswith("<"): topic = u
    first = lambda x: next((l.strip("#*- ").strip() for l in x.splitlines() if l.strip()), "")
    r, t = first(reply), ai_title or first(topic)
    print((t[:40] + ("…" if len(t) > 40 else "")).replace("\t", " "))
    print(r[:150] + ("…" if len(r) > 150 else ""))
except Exception:
    print(); print()
' 2>/dev/null)
    topic=$(sed -n 1p <<< "$out"); body=$(sed -n 2p <<< "$out")
    # Resumed sessions keep Claude Code's default title until it detects a new topic; name the pane from
    # the session's stored ai-title (or the latest request if there is none).
    if [[ "$(tmux display -p -t "$TMUX_PANE" '#{pane_title}')" =~ ^(✳\ )?Claude\ Code$ ]] && [ -n "$topic" ]; then
      tmux select-pane -t "$TMUX_PANE" -T "$topic"
    fi
    title=$(tmux display -p -t "$TMUX_PANE" '#{window_index}.#{pane_index} #{pane_title}' | sed 's/^\([0-9.]*\) [✳ ]*/\1 /')
    title=${title//$'\t'/ }; body=${body//$'\t'/ }
    if ! timeout 2 bash -c 'printf "%s\t%s\t%s\n" "$1" "$2" "$3" > /dev/tcp/127.0.0.1/8765' _ "$title" "${body:-done}" "$TMUX_PANE" 2>/dev/null; then
      for tty in $(tmux list-clients -t "$(tmux display -p -t "$TMUX_PANE" '#{session_name}')" -F '#{client_tty}'); do
        printf '\033]9;%s\007' "$title${body:+ — $body}" > "$tty"
      done
    fi ;;
  clear)
    tmux set -p -t "$TMUX_PANE" -u @claude_done ;;
  reset)
    # SessionStart after /clear: drop the old topic title so the done branch renames the pane.
    tmux select-pane -t "$TMUX_PANE" -T "Claude Code" ;;
esac
exit 0
```

### Dev server: `~/.claude/hooks/pane_jump_server.py`

`pane_done.sh` starts it when nothing listens on port 8766.

```python
# Listens on 127.0.0.1:8766 for a tmux pane id (e.g. "%53", sent when you click a Mac notification
# through the ssh LocalForward) and switches tmux to that pane. Started by pane_done.sh if not running.
import re, socket, subprocess, time
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("127.0.0.1", 8766))
s.listen()
while True:
    c, _ = s.accept()
    pane = c.recv(64).decode(errors="ignore").strip()
    c.close()
    with open("/tmp/pane_jump.log", "a") as f:
        print(time.strftime("%H:%M:%S"), repr(pane), file=f)
    if re.fullmatch(r"%\d+", pane):
        subprocess.run(["/usr/bin/tmux", "select-window", "-t", pane, ";", "select-pane", "-t", pane])
```

### Mac: listener

Run `brew install terminal-notifier` first. Then save `~/bin/claude-notify-listener.sh`:

```bash
#!/bin/bash
# Shows "title<TAB>body<TAB>pane" lines arriving on 127.0.0.1:8765 as macOS notifications.
# terminal-notifier: click sends the pane id to 127.0.0.1:8766 (ssh LocalForward to the dev server, which switches tmux)
# and brings iTerm forward; one notification per pane. Fallback: osascript (click opens Script Editor).
tn=$(ls /opt/homebrew/bin/terminal-notifier /usr/local/bin/terminal-notifier 2>/dev/null | head -1)
while true; do
  nc -l 127.0.0.1 8765 | while IFS=$'\t' read -r title body pane; do
    if [ -n "$tn" ]; then
      args=(-title "$title" -message "$body" -group "${title%% *}" -activate com.googlecode.iterm2)
      if [[ "$pane" =~ ^%[0-9]+$ ]]; then
        args+=(-execute "printf '%s' '$pane' | nc -w 2 127.0.0.1 8766")
      fi
      "$tn" "${args[@]}"
    else
      osascript -e 'on run argv' -e 'display notification (item 2 of argv) with title (item 1 of argv)' -e 'end run' "$title" "$body"
    fi
  done
done
```

Keep it running with a LaunchAgent at `~/Library/LaunchAgents/com.claude-notify.plist`. Replace `/Users/you` with your home folder.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.claude-notify</string>
  <key>ProgramArguments</key><array><string>/bin/bash</string><string>/Users/you/bin/claude-notify-listener.sh</string></array>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
</dict></plist>
```

```bash
chmod +x ~/bin/claude-notify-listener.sh
launchctl load ~/Library/LaunchAgents/com.claude-notify.plist
```

### Mac: `~/.ssh/config`

Put this block at the top of the file. Replace the host name with your server.

```sshconfig
Host dev
  HostName your-devserver.example.com
  ControlPath none
  RemoteForward 8765 127.0.0.1:8765
  LocalForward 8766 127.0.0.1:8766
```

Connect with `ssh dev`. Only connections opened after this change carry the forwards.

### Test both directions

```bash
# On the Mac
printf 'test\thello from the Mac\n' | nc 127.0.0.1 8765

# On the dev server, inside a fresh ssh dev connection
printf 'test\thello from the server\n' > /dev/tcp/127.0.0.1/8765
```

## 5. Survive a reboot

- A cron job snapshots the `work` session every 5 minutes. It saves windows, pane order, the layout and the Claude conversation in each pane.
- Snapshots are JSON files in `~/.claude/tmux-layout/`. It writes only on a change and keeps the last 50.
- It skips while the tmux server is under 30 minutes old. So a fresh empty session never overwrites a good snapshot.
- Each running Claude Code writes `~/.claude/sessions/<pid>.json`. That file holds its `sessionId` and its tmux pane id. That is how a pane maps to a conversation.
- At boot, `work-restore` waits 3 minutes. Then it rebuilds missing windows in order and runs `claude --resume <id>` in each pane. Last, it reapplies the saved layout.
- It never resumes a conversation that is already open in another pane.
- `work-restore --dry-run` previews the plan. `TMUX_LAYOUT_TEST=1 work-restore` builds a throwaway session with labeled shells instead of Claude.

```cron
*/5 * * * * python3 $HOME/.claude/skills/personal-claude-playbook/scripts/tmux_layout.py save
@reboot sleep 180; bash -lc 'work-restore >> ~/.claude/tmux-layout/restore.log 2>&1'
```

`work-restore` is a two line wrapper in `~/bin` that runs `tmux_layout.py restore`. The script is about 130 lines of Python and is not included here.

The dashboard window has its own watchdog cron, also every 5 minutes. Simplified:

```bash
pgrep -f "board.py$" >/dev/null && exit 0
tmux new-window -d -t work:3 -n board \
  "while :; do python3 board.py; echo 'board exited, restarting in 5s'; sleep 5; done"
```

## 6. Claude Code settings

### `~/.claude/settings.json`, the parts that matter

```json
{
  "model": "opus",
  "modelSettings": {
    "claude-opus-5-5": { "effortLevel": "xhigh" }
  },
  "teammateMode": "in-process",
  "preferredNotifChannel": "notifications_disabled",
  "skipDangerousModePermissionPrompt": true,
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1",
    "DISABLE_AUTOUPDATER": "1"
  },
  "hooks": {
    "Stop": [
      { "hooks": [{ "type": "command", "command": "~/.claude/hooks/pane_done.sh done" }] }
    ],
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "~/.claude/hooks/pane_done.sh clear" }] }
    ],
    "SessionStart": [
      {
        "matcher": "clear",
        "hooks": [{ "type": "command", "command": "~/.claude/hooks/pane_done.sh reset" }]
      }
    ]
  }
}
```

- **teammateMode in-process:** in `tmux` mode every teammate agent opens a new pane in my window. That breaks the layout. `auto` does the same inside tmux.
- **preferredNotifChannel off:** the terminal bell gave duplicate iTerm alerts. The Stop hook replaces it.
- **skipDangerousModePermissionPrompt:** no warning screen when I start with `cl`.

| Hook event | Command | Effect |
|---|---|---|
| Stop | `pane_done.sh done` | ● on the pane, Mac notification, names untitled panes |
| UserPromptSubmit | `pane_done.sh clear` | removes the ● |
| SessionStart, matcher `clear` | `pane_done.sh reset` | resets the title after `/clear`, so the next reply renames the pane |

### `~/.claude/CLAUDE.md`

```markdown
## Source Control

- For git repos, never push directly to main. Always push to a feature branch and create a PR.

## Safety

- Ask before running destructive commands (rm -rf, git reset --hard, etc.)
- Don't modify .env or credential files without asking first
```

### Memory

- Auto memory is on. Claude keeps one fact per file, plus a `MEMORY.md` index loaded into every session.
- Feedback memories carry my working rules across sessions. These shape the pane setup:
  - Never spawn agents that open tmux panes unless I ask.
  - Replies must fit a narrow pane of about 45 columns. No wide tables in chat.
  - New Claude panes go in the window that matches their topic.

### Personal skill

`~/.claude/skills/personal-claude-playbook/` holds pane recipes. It covers log tail and status panes, send keys, capture a pane, layout commands and the reboot restore.

### Not covered

Plugins, MCP servers, the status line and permission allow lists. Those are specific to my workplace.

## 7. Gotchas

- iTerm alerts from OSC 9 are always titled "Alert". That is why the Mac runs its own listener.
- macOS hides terminal-notifier until you open it once: `open "$(brew --prefix terminal-notifier)/terminal-notifier.app"`. Then allow its notifications in System Settings.
- ssh matches the name you type. The `Host` line must list the alias you use.
- Some servers allow only one session per connection. Then ssh connection sharing fails. Keep `ControlPath none` in the first `Host dev` block. Otherwise a background connection can own port 8766, and clicks vanish.
- To debug clicks, run `lsof -nP -iTCP:8766 -sTCP:LISTEN` on the Mac. It shows which ssh owns the port. On the server, `/tmp/pane_jump.log` logs every click received.
- Resumed sessions keep the default "Claude Code" title until a new topic shows up. The Stop hook renames such panes from the stored conversation title.

## 8. Rebuild on a new machine

1. Dev server: copy `~/.tmux.conf`, `~/bin/tmux-stats.sh` and the `.bashrc` block.
2. Dev server: copy both hook scripts to `~/.claude/hooks/`. Make `pane_done.sh` executable.
3. Dev server: merge the settings excerpt into `~/.claude/settings.json`.
4. Mac: install terminal-notifier, the listener and the LaunchAgent.
5. Mac: add the ssh block, then reconnect with `ssh dev`.
6. Run both tests from section 4.
7. Add the crontab lines and the restore script.
