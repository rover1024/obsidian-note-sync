# Personal Agent Preferences

## Output

- Talk to me ELI5 by default and go deeper if I ask.
- After changes, give a brief summary: purpose, files touched, and risks.
## Language

- Reply in the same language as the user’s message (Chinese → Chinese, English → English). Do not switch unless asked.
## Browser

- Use the `ego-browser` skill and CLI for browser tasks. If Ego is unavailable, report the issue. Launch Google Chrome only when I explicitly ask for it.
## Shell
- Default shell is **fish** (not bash or zsh). Prefer fish-compatible syntax and commands when suggesting or running shell snippets.
## Package managers
- Existing projects: use the lockfile’s package manager (`pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `package-lock.json` → npm). Do not switch or mix.
- New projects: default to **pnpm**.

## TypeScript

- New projects: use **TypeScript** (prefer strict), not plain JavaScript.
- Existing JS-only projects: do not force migration; follow the repo’s current language unless TypeScript is requested.

## Coding practice

- Understand context first; make small, incremental changes. No large refactors without a clear reason.
- Major changes: propose a short technical plan before coding.
- Do not add dependencies unless needed; state the reason first.
- Match existing project style. Do not leave unnecessary comments in code.
- For Git commit bodies in all projects, use AI-USE by default; no need to ask again.

## Safety

- Never commit secrets, API keys, or real `.env` files.
- Prefer existing repo conventions over inventing new ones.
- After non-trivial work, run the project’s usual lint / typecheck / test commands when available.
