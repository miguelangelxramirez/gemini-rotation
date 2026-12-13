---
name: gemini-rotation
description: Call Gemini through agy (Antigravity CLI) rotating across several Google accounts when one hits its quota. Use it whenever you are about to run agy non-interactively (reviews, audits, second opinions), or when the user asks for the status of their Gemini accounts.
---

# Gemini with account rotation (`agyr`)

`agyr` takes exactly the same arguments as `agy`. It runs with account 1 (the normal agy session) and,
if agy answers "Individual quota reached … Resets in …", records that account's reset time for that model
and retries the SAME request with account 2, then 3, and so on.

## Typical call
```bash
agyr -p "<prompt>" --model <gemini-model> --sandbox --print-timeout 1700s < /dev/null
```
- Always use `agyr` instead of `agy` for non-interactive calls.
- Always redirect stdin from `/dev/null`, or agy may hang waiting for input.
- Exit code 75 = every account is out of quota; the message says when the first one comes back.
  Do not retry in a loop: wait until then, or continue without Gemini and say so.
- If the prompt arrives through stdin (stream-json) it cannot be replayed on another account: pass it as an argument.

## Management
- `agyr accounts`: which accounts exist, which are out of quota and until when.
- `agyr login 2` / `agyr login 3`: opens agy with that slot so the **user** signs in with Google in the browser.
  Never do the sign-in yourself or touch credentials. Exit with `/exit`.
- `agyr reset [n]`: clears recorded quota blocks (when you know they already reset).
- `agyr remove <n>`: forgets an account.

## How it works
agy stores its session in a single macOS Keychain item (service `gemini`, account `antigravity`), so it cannot be split by folder.
agyr stores each account's session in its own item (service `agyr`, accounts `account1..N`) and, under a lock
(`~/.agyr/keychain.lock`), puts the chosen account in place before the call, saves the refreshed session afterwards and restores account 1.
Because of the lock, calls with accounts 2+ run one at a time. Quota blocks live in `~/.agyr/state.json` (per account and model).
Never read or print Keychain values.
