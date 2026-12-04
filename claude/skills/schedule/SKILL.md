---
name: schedule
description: Run prompts on a schedule inside this sandbox — add, change, pause or remove a scheduled prompt in /data/schedule.json, and check how the last run went. Use on "/schedule", "run this every day at 9", "schedule a prompt", "what is scheduled", "pause the <name> job", their Russian equivalents ("запускай каждый день в 9", "поставь на расписание", "по расписанию", "что в расписании", "выключи задачу <имя>", "убери из расписания").
allowed-tools: Read, Edit, Write, Bash
---

# schedule — prompts on a timer

The bot reads `/data/schedule.json` once a minute and starts each due job as a new
session in this sandbox. An edit takes effect within a minute, no restart. The web
panel shows the same file in the drawer tab «расписание»: next and last run, a link to
the session, ▶ to run now and ⏻ to toggle.

## Format

A JSON list. Only `name`, `cron` and `prompt` are required.

```json
[
  {"name": "digest", "cron": "0 9 * * 1-5", "prompt": "/porto-digest",
   "project": "/projects/app", "model": "sonnet", "effort": "low",
   "tools": ["Skill", "Bash", "Read"], "enabled": true}
]
```

| Field | Meaning |
| --- | --- |
| `name` | Latin letters, digits and `-`, up to 40 chars, unique |
| `cron` | 5 fields: minute hour day month weekday. Numbers, `*`, `a-b`, `a,b`, `*/n`. No names like `mon` |
| `prompt` | What the session gets as its first message. A skill call like `/digest` works |
| `project` | Working directory: a path or a project name under `/projects`. Default — the first project |
| `model`, `effort` | As in the panel. Default — the CLI's own |
| `tools` | Omitted — everything, as usual. `[]` — no tools at all. A list — only those. Any `mcp__…` name keeps all MCP servers |
| `enabled` | `false` pauses the job without deleting it |

Time is the container's local time (`TZ`). If both day-of-month and weekday are set, either
one matches, as in cron.

## Rules

- Read the file before editing and keep the other jobs as they are. It may not exist yet:
  then create it with a one-element list.
- Give a job the smallest `tools` it needs. A job that reads untrusted text (mail, chats,
  web) and has `Bash` is a prompt-injection target with no human watching.
- No catch-up: a minute missed while the bot was down is skipped. A job still running when
  its next minute comes is skipped too, not queued.
- The result lives in the session only. Nothing is sent anywhere unless the prompt does it.

## Check after editing

The bot validates the file the same way the tab does. A broken file keeps the previous
good version running; a broken job disables only itself.

```bash
curl -s localhost:$WEB_PORT/api/cron | python3 -c '
import json, sys
d = json.load(sys.stdin)
print("file error:", d["error"])
for j in d["jobs"]:
    print(j["name"], j["cron"], "on" if j["enabled"] else "off", j["error"] or "", j["last"])'
```

Fix every `error` before telling the user it is done. Run a job now:

```bash
curl -s -X POST localhost:$WEB_PORT/api/cron/run -H 'Content-Type: application/json' \
  -d '{"name": "digest"}'
```
