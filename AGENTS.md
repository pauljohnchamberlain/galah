# galah

Twitter/X CLI (`galah-cli`) built strictly on the official Twitter API v2 (`twitter-api-v2`) rather than undocumented GraphQL endpoints or browser-cookie scraping, keeping accounts safe from automated suspension while supporting tweets, threads, media, search, and local cron scheduling.

## Tech Stack

- **Runtime:** Node.js ESM (`"type": "module"`)
- **CLI & UI:** `commander` ^14.0.3, `inquirer` ^13.3.2, `chalk` ^5.3.0, `boxen` ^8.0.1, `cli-table3` ^0.6.3, `ora` ^9.3.0, `wrap-ansi` ^10.0.0, `time-ago` ^0.2.1
- **API & Storage:** `twitter-api-v2` ^1.15.0, `conf` ^15.1.0
- **Package Manager:** `npm` (`package-lock.json`)

## Directory Map

- `bin/galah.js` — executable CLI shim (`galah` bin) invoking `run(process.argv)`
- `src/index.js` — Commander program registering all 10 subcommands (`auth`, `post`, `thread`, `timeline`, `view`, `delete`, `me`, `logout`, `search`, `schedule`)
- `src/commands/` — one command module per subcommand (`schedule.js` nests `add`, `list`, `cancel`, `run`, `setup`)
- `src/lib/` — Twitter API client (`client.js`), `conf` credential/preference store (`config.js`), error classes (`errors.js`), terminal formatting (`formatter.js`), PID lock (`lock.js`), shared posting/media helper (`post-helper.js`), scheduled tweet queue (`schedule-store.js`)
- `src/utils/` — `rate-limit.js` (header tracking and reset countdowns) and `validate.js` (280-char tweet, 25-tweet thread, and JSON file validators)
- `examples/` — sample JSON array payloads for `galah thread --file` (`thread.json`, `ai-wars-thread.json`)

## Commands

- Run locally: `npm start -- --help` or `node bin/galah.js <command>`
- Dry-run post/thread validation (no API calls): `node bin/galah.js post --dry-run "hello"` or `node bin/galah.js thread --file examples/thread.json --dry-run`
- Syntax check: `node --check bin/galah.js src/index.js`
- Tests: `npm test` runs `node --test tests/` (see Gotchas — `tests/` is not yet present in the repo)

## Conventions

- Keep all source files pure ESM with explicit `.js` relative import specifiers and `node:` prefixes on built-in modules.
- Keep `src/commands/*.js` focused on CLI flags, prompts, and output; put shared posting, media upload, validation, and persistence logic in `src/lib/` and `src/utils/`.
- Reuse `postSingleTweet`, `postThreadTweets`, and `uploadMedia` from `src/lib/post-helper.js` across `post`, `thread`, and `schedule run` so 500ms inter-tweet pacing and partial-thread failure reporting stay consistent.
- Raise `AuthError` or `ValidationError` from `src/lib/errors.js` and handle Twitter API errors through `handleApiError`.
- Keep tweet length (280 chars) and thread length (1–25 tweets) validation centralized in `src/utils/validate.js`.

## Workflow Rules

- Prefer `--dry-run` when verifying CLI argument parsing, validation, and formatting so changes do not publish live tweets or consume API rate limits.
- When adding a new subcommand, export a `Command` instance from `src/commands/<name>.js`, register it in `src/index.js`, and update [README.md](README.md).
- Keep the hardcoded `.version(...)` string in `src/index.js` synchronized with `"version"` in `package.json`.

## Gotchas / Do-Not

- **Official API v2 only:** Do not add undocumented Twitter GraphQL endpoints or cookie-based scraping; avoiding ban risk is the core design constraint.
- **Missing `tests/` directory:** `package.json` defines `"test": "node --test tests/"`, which currently fails because `tests/` does not exist yet. Create `tests/` when adding unit tests rather than leaving broken test invocations unverified.
- **Credential precedence & client mode:** `src/lib/config.js` merges `TWITTER_API_KEY`, `TWITTER_API_SECRET`, `TWITTER_ACCESS_TOKEN`, and `TWITTER_ACCESS_SECRET` over stored `conf` values (`~/.config/galah/`). Without `accessToken` and `accessSecret`, `getClient()` falls back to an app-only client that cannot post.
- **Scheduler side effects on host:** `schedule` writes to the user's `conf` store (`scheduledTweets`), locks via `~/.galah-schedule.lock`, appends to `~/.galah/schedule.log` (1 MB rotation), and `schedule setup` edits the active user's `crontab`. Do not invoke `schedule run` or `schedule setup` unguarded on a live machine during development.
- **Partial thread failures:** `galah thread` posts sequentially via `in_reply_to` chaining and cannot roll back already-posted tweets; always preserve the reported index and last successful tweet URL on error.
- **Publish manifest:** `package.json` `"files"` lists `LICENSE`, which is not currently in the repo; verify `npm pack --dry-run` before publishing to npm.
