# gemini-rotation

An agent skill + tiny CLI (`agyr`) that runs **agy (Antigravity CLI)** and automatically **rotates across several Google accounts** when one hits its Gemini quota.

Your agent asks Gemini for a review, account 1 says *"Individual quota reached… Resets in 41m"*, and `agyr` silently retries the **same request** with account 2. No babysitting, no failed audits.

Works with Claude Code, Codex and any agent that reads `SKILL.md` skills.

## What it does

- **Drop-in for `agy`**: same arguments, same output.
- **Per-model quota tracking**: remembers when each account resets, for each model, and skips it until then.
- **Safe Keychain swap**: each account's session lives in its own macOS Keychain item; a file lock makes sure parallel calls never clobber each other, and your main account is always put back.
- **Honest failure**: exit code `75` when every account is exhausted, with the time the first one comes back.
- **Zero dependencies**: one Python 3 file.

## Requirements

- macOS (uses the Keychain via `security`)
- Python 3
- [agy](https://antigravity.google) installed and signed in (that is account 1)

## Install

**Claude Code (plugin):**

```bash
/plugin marketplace add miguelangelxramirez/gemini-rotation
/plugin install gemini-rotation@gemini-rotation
```

**Any agent (skills CLI):**

```bash
npx skills add miguelangelxramirez/gemini-rotation
```

**Manual:**

```bash
git clone https://github.com/miguelangelxramirez/gemini-rotation
cp -r gemini-rotation/skills/gemini-rotation ~/.claude/skills/
```

Then put `agyr` on your PATH:

```bash
ln -sf ~/.claude/skills/gemini-rotation/scripts/agyr ~/.local/bin/agyr
```

## Add more accounts

```bash
agyr login 2
```

agy opens and asks you to sign in in the browser. Pick a different Google account (choose "Use another account" if the browser signs you in automatically), then type `/exit`. Repeat with `agyr login 3`, etc.

## Usage

```bash
agyr -p "Review this diff for bugs" --model <gemini-model> --sandbox < /dev/null
agyr accounts      # quota status per account
agyr reset         # clear recorded quota blocks
agyr remove 3      # forget account 3
```

## How it works

agy keeps its session in **one** Keychain item (`gemini` / `antigravity`), so you can't run two accounts side by side. `agyr` stores every extra account in its own item (`agyr` / `accountN`), swaps the right one into agy's slot under a lock, runs agy, saves the refreshed session and restores account 1. Quota blocks are stored in `~/.agyr/state.json`.

Credentials never leave your Keychain and are never printed.

Environment overrides: `AGYR_AGY` (agy path), `AGYR_HOME` (state dir), `AGYR_SLOT`, `AGYR_STORE`.

## Disclaimer

Not affiliated with Google. Use accounts you own and respect Google's terms of service.

## License

MIT
