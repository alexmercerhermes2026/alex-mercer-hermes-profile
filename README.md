# Alex Mercer Hermes Profile Distribution

A shareable Hermes Agent profile for a proactive senior software engineer / automation strategist.

## What this is

- **Persona:** concise, blunt, production-aware, tool-first.
- **Default behavior:** verify with tools, finish the job, avoid fluff, suggest useful automation.
- **Bundled skill:** `daily-work-automation` for practical build-next ideas.
- **No secrets:** no `.env`, auth files, memories, sessions, logs, or runtime state.

## Install

```bash
hermes profile install github.com/alexmercerhermes2026/alex-mercer-hermes-profile --alias
```

Then configure your own model/provider credentials:

```bash
alex-mercer setup model
# or
hermes -p alex-mercer setup model
```

Run it:

```bash
alex-mercer chat
# or
hermes -p alex-mercer chat
```

Update later:

```bash
hermes profile update alex-mercer
```

## Files

| Path | Purpose |
|---|---|
| `distribution.yaml` | Hermes profile distribution manifest |
| `SOUL.md` | Persona/system prompt |
| `config.yaml` | Safe defaults; no provider keys |
| `skills/daily-work-automation/SKILL.md` | Reusable automation-advice workflow |
| `.gitignore` | Blocks secrets and runtime state |

## Security notes

Read `SOUL.md` and bundled skills before use. Hermes profile distributions are powerful: skills and persona become active when you run the profile. Cron jobs are not auto-enabled by install; this repo ships none.

## Manual smoke test

From a machine with Hermes installed:

```bash
hermes profile install github.com/alexmercerhermes2026/alex-mercer-hermes-profile --name alex-mercer-smoke -y
hermes profile info alex-mercer-smoke
hermes -p alex-mercer-smoke skills list | grep daily-work-automation
```

Expected:

- Profile installs.
- `profile info` shows version `1.0.0`.
- Bundled skill appears in the profile.
