# Claude Code status line

Custom status line for Claude Code, shown under the prompt:

```text
Opus 5.5 [high] | 412k/1M 41% ctx | 3% 5h usage, resets in 4h24min
```

- **Model and effort**: `display_name` from the session, plus the effort level when one is set.
- **Context**: tokens used / window size and percent. Hidden until the session reports it (for example, right after start).
- **5-hour usage**: percent of the 5-hour rate-limit window used and time until it resets. Shown on Claude.ai subscription plans only.
- **Refresh**: `refreshInterval: 60` re-runs the script every 60 seconds, so the reset countdown keeps ticking while the session is idle.
- **Shared cache**: `~/.claude/statusline-5h.cache` stores `<resets_at epoch> <percent>`. Every session reads and writes it, so an idle session shows the latest usage seen by any session. A later window replaces an earlier one; within the same window the higher percent wins. Once the reset time passes, usage shows 0% until fresh data arrives.

No `jq` needed: the script parses the JSON with plain `awk`.

## Requirements

- Claude Code.
- `bash`, `awk` and `date` on the PATH. On Windows, install Git for Windows (Git Bash provides all three); check with `bash --version` in PowerShell.

## Setup

### 1. Save the script

Save the script below as `~/.claude/statusline-command.sh` (Windows: `C:\Users\<you>\.claude\statusline-command.sh`). Use LF line endings: CRLF breaks bash. In Git Bash, `sed -i 's/\r$//' ~/.claude/statusline-command.sh` fixes it.

```bash
#!/usr/bin/env bash
# Claude Code status line
# Format: <Model> [<effort>] | <used>/<window> <pct>% ctx | <5h%> 5h usage, reset in <Xh Ymin>
# Pure awk JSON parsing -- no jq dependency.

CACHE="$HOME/.claude/statusline-5h.cache"
[ -f "$CACHE" ] && read -r c_reset c_pct < "$CACHE"
TMP="$CACHE.$$"

awk -v now="$(date +%s)" -v c_reset="$c_reset" -v c_pct="$c_pct" -v tmp="$TMP" '
# Return the brace-balanced object literal for "key": { ... }, or "" if absent.
function jobj(s, key,   pat, start, i, depth, instr, c) {
  pat = "\"" key "\"[ \t\r\n]*:[ \t\r\n]*\\{"
  if (match(s, pat) == 0) return ""
  start = RSTART + RLENGTH - 1
  depth = 0; instr = 0
  for (i = start; i <= length(s); i++) {
    c = substr(s, i, 1)
    if (instr) {
      if (c == "\\") { i++; continue }
      if (c == "\"") instr = 0
      continue
    }
    if (c == "\"") { instr = 1; continue }
    else if (c == "{") depth++
    else if (c == "}") { if (--depth == 0) return substr(s, start, i - start + 1) }
  }
  return ""
}

# Return the scalar value for "key": <scalar>, or "" if absent/null/non-scalar.
function jval(s, key,   pat, rest, i, ch, out) {
  pat = "\"" key "\"[ \t\r\n]*:[ \t\r\n]*"
  if (match(s, pat) == 0) return ""
  rest = substr(s, RSTART + RLENGTH)
  if (substr(rest, 1, 1) == "\"") {
    out = ""
    for (i = 2; i <= length(rest); i++) {
      ch = substr(rest, i, 1)
      if (ch == "\\") { i++; out = out substr(rest, i, 1); continue }
      if (ch == "\"") break
      out = out ch
    }
    return out
  }
  if (match(rest, /^-?[0-9]+(\.[0-9]+)?([eE][-+]?[0-9]+)?/)) return substr(rest, 1, RLENGTH)
  if (match(rest, /^(true|false)/)) return substr(rest, 1, RLENGTH)
  return ""
}

function fmttok(n) {
  if (n == "") return ""
  n = n + 0
  if (n >= 1000000) return sprintf("%.0fM", n / 1000000)
  if (n >= 1000)    return sprintf("%.0fk", n / 1000)
  return sprintf("%d", n)
}

{ s = s $0 "\n" }

END {
  name = jval(jobj(s, "model"), "display_name")
  if (name == "") name = "Claude"
  line = name

  level = jval(jobj(s, "effort"), "level")
  if (level != "") line = line " [" level "]"

  cw  = jobj(s, "context_window")
  pct = jval(cw, "used_percentage")
  if (pct != "") {
    used = fmttok(jval(cw, "total_input_tokens"))
    size = fmttok(jval(cw, "context_window_size"))
    if (used != "" && size != "")
      line = line sprintf(" | %s/%s %.0f%% ctx", used, size, pct + 0)
    else
      line = line sprintf(" | %.0f%% ctx", pct + 0)
  }

  fh    = jobj(jobj(s, "rate_limits"), "five_hour")
  fpct  = jval(fh, "used_percentage")
  reset = jval(fh, "resets_at")

  # Merge with the cache shared by all sessions: a later window wins; within the
  # same window usage only grows, so the higher percentage is the fresher one.
  if (c_reset != "" && c_pct != "") {
    if (fpct == "" || reset == "" || c_reset + 0 > reset + 120) { fpct = c_pct; reset = c_reset }
    else if (reset + 0 <= c_reset + 120 && c_pct + 0 > fpct + 0) fpct = c_pct
  }
  if (fpct != "" && reset != "") print int(reset + 0), fpct > tmp

  if (fpct != "") {
    if (reset != "" && int(reset + 0) <= int(now)) fpct = 0
    seg = sprintf("%.0f%% 5h usage", fpct + 0)
    if (reset != "") {
      d = int(reset + 0) - int(now)
      if (d < 0) d = 0
      h = int(d / 3600); m = int((d % 3600) / 60)
      if (h > 0) seg = seg sprintf(", resets in %dh%dmin", h, m)
      else       seg = seg sprintf(", resets in %dmin", m)
    }
    line = line " | " seg
  }

  printf "%s", line
}
'
[ -s "$TMP" ] && mv -f "$TMP" "$CACHE" 2>/dev/null; rm -f "$TMP"
```

On macOS or Linux, optionally `chmod +x ~/.claude/statusline-command.sh` (not needed, since the command runs it through `bash`).

### 2. Add it to settings

Merge this into `~/.claude/settings.json` (Windows: `C:\Users\<you>\.claude\settings.json`), keeping the other keys:

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline-command.sh",
    "refreshInterval": 60
  }
}
```

### 3. Check it

Restart Claude Code; the line appears under the prompt. To test the script without Claude Code, from Git Bash:

```bash
echo '{"model":{"display_name":"Opus 5.5"},"effort":{"level":"high"},"context_window":{"used_percentage":12,"total_input_tokens":120000,"context_window_size":1000000},"rate_limits":{"five_hour":{"used_percentage":3,"resets_at":'$(( $(date +%s) + 15840 ))'}}}' | bash ~/.claude/statusline-command.sh
```

Expected: `Opus 5.5 [high] | 120k/1M 12% ctx | 3% 5h usage, resets in 4h24min`. This also writes the test values to the cache; delete `~/.claude/statusline-5h.cache` afterwards so the fake reset time does not linger.

## Troubleshooting

- **Nothing shows**: run `bash --version` in the same shell Claude Code starts from. If bash is missing from the PATH, use its full path in `command`, for example `"C:/Program Files/Git/bin/bash.exe" ~/.claude/statusline-command.sh`.
- **`$'\r': command not found`**: the script has CRLF line endings; convert as in step 1.
- **No 5h segment**: the session reports no `rate_limits` (API-key billing, or before the first response). It appears once Claude Code has usage data, or from the cache if another session wrote it.
- **The yellow `auto mode on` line** under the status line is Claude Code's own permission-mode indicator, not part of this script.
