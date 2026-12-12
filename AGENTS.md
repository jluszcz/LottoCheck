# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## Project Overview

LottoCheck is a Cloudflare Worker that checks the Mega Millions and Powerball jackpots daily and sends an ntfy push
notification when one crosses from below the threshold to above it. Its `fetch` handler exists only for manual
checks; scheduled triggers don't run under `npm run dev`.

## Validation

Run these before committing; CI and the pre-commit hooks run the same set:

```bash
npm run format:check   # covers .github/workflows/ YAML too
npm run lint
npm test
npm run build          # No-op, but CI invokes it, so keep it passing
```

**Coverage does not work here.** workerd has no `node:inspector`, so `--coverage` fails with
`ERR_METHOD_NOT_IMPLEMENTED`. Don't reach for it.

## State and duplicate alerts

Every rule here exists to keep one crossing from alerting twice, or never:

- **A KV read failure skips the lottery for the run**, so an unknown previous amount isn't treated as a fresh
  crossing. A _corrupt_ stored value is instead treated as `0`: unlike a transient failure it would never self-heal
  if skipped, so the next run overwrites it at the cost of at most one duplicate alert.
- **State is not written when the fetch errored, the KV read failed, or the notification failed** — a transient
  failure must not overwrite good state with 0, and a failed notification should retry next run.
- **Every parsed amount goes through `validateJackpotAmount()`.** Otherwise a 200 response with a missing jackpot
  produces `NaN`, which stores as `null`, reads back as `0`, and re-alerts on the next real reading. Any new parsing
  path must validate the same way.
- **Powerball's scraper has no bare "$X Million" fallback**: the page also shows cash values and prize tiers, so
  every pattern is anchored to a jackpot label.
- **An unset `NTFY_TOPIC` still stores state**, so the crossing missed while unconfigured won't re-fire. To get that
  first alert after setting the secret, clear the lottery's KV entry.

`processLottery()` logs every decision point, so a missing notification is always explainable from the Workers
logs.

## Test Conventions

The scrapers are deliberately **not** exported, so they can only be exercised through `worker.fetch` /
`worker.scheduled`. Outbound calls go through a per-origin `globalThis.fetch` router in `src/index.test.js`; an
unregistered origin throws, so every test declares exactly what it expects to call.

**Always pass `createMockEnv()`, never the `env` imported from `cloudflare:test`** — that one resolves the real KV
namespace binding from `wrangler.toml` and loads the developer's `.dev.vars`.

## Testing the Deployed Scheduled Handler

```bash
scripts/clear-state-and-test.sh        # use the configured threshold
scripts/clear-state-and-test.sh 100    # override threshold to $100M for this run
```

Cloudflare can't fire a cron on demand, and Access blocks `wrangler dev --remote --test-scheduled` in
non-interactive shells, so the script **clears production KV state and deploys a temporary config** whose cron
fires a few minutes out, then redeploys the real one. Any jackpot above the threshold sends a **real
notification**. Both deploys ship the current working tree; if the script is killed between them, run
`npm run deploy` to restore the real cron and threshold.

## Secrets Hygiene

**Never check the real ntfy topic (or any real email address) into source control.** The topic name is the
credential — anyone who knows it can read and publish notifications. Real values live only in Cloudflare secrets
and the gitignored `.dev.vars`; every tracked file uses placeholders (`lottocheck-alerts-CHANGE-ME`,
`test-topic`). Before committing, verify the diff contains no real topic names or addresses.
