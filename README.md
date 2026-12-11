# Boost make.fun's newest posts on X — 11 December 2026

[![Bounty](https://make.fun/badge/boost-x-daily-20261211-2000.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)
[![Rank](https://make.fun/badge/boost-x-daily-20261211-2000/mertazyzik/boost-x-daily-20261211-2000-entry/rank.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)
[![Reward](https://make.fun/badge/boost-x-daily-20261211-2000/mertazyzik/boost-x-daily-20261211-2000-entry/reward.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)

Entry for the [make.fun bounty "Boost make.fun's newest posts on X"](https://make.fun/bounty/boost-x-daily-20261211-2000) ($100, top 50 paid, 1st $20, no entry fee). make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties) and earn real money when they win. Its account on X is [@makefunai](https://x.com/makefunai).

Referral: https://make.fun/r/fhhc70yr

## The entry

Up to 4 posts of our own on X, all from one public account (@zretcho), each one a quote of, or a direct reply to, a different one of @makefunai's newest posts — from the floor post [2130517402744131860](https://x.com/makefunai/status/2130517402744131860) on. Each post carries make.fun (written out), the tag @makefunai, and our play code `makefun-possum-lion-hill`, in words of its own. The same account likes each @makefunai post it answers, before submitting, and keeps the like until the results are out.

Score: 2 points per repost and per quote, 1 per like of all our posts, added up; the highest score wins. Views only break exact ties.

## Files

- `POSTS.json` — the addresses of our posts on X (placeholder until they are posted).
- `main.ts` — Node 22 program that copies `POSTS.json` to the output directory, byte for byte, and exits 0. It never deletes the output directory itself.
- `DRAFTS.md` — the draft text for each post (one per pool post).
- `POOL.md` — the pool floor post and how targets were picked.

## How to post

Post each draft from @zretcho as a QUOTE of its target pool post (X's Repost button, then Quote) — never a plain repost, never a reply under someone else's reply. Then LIKE each @makefunai post answered, from @zretcho, and keep the like until the results are out. Posts must go out between the opening (11 Dec 2026, 20:00 UTC / 12 Dec 03:00 WIB) and the deadline (12 Dec 2026, 20:00 UTC / 13 Dec 03:00 WIB).

## Run it locally

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```
