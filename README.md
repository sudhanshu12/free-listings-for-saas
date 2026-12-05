# Free Listing Submitter

Submit your website to **237 free listing sites** — directories, launch sites, communities, marketplaces and citations — with an AI agent doing the form-filling, one site at a time.

Source list: [alvinunreal/awesome-submitlist](https://github.com/alvinunreal/awesome-submitlist) (synced 2026-11-30, 3,519 destinations total). This repo keeps **only the 237 entries marked `pricing: free`** in its data file. 47 were paid, 3,235 had unknown pricing — those are not in this repo.

## What's in here

| File | What it is |
| --- | --- |
| `PROMPT.md` | **The prompt to paste to your agent.** Start here. |
| `listing-kit.md` | The details the agent must ask you for before it submits anything. Fill nothing in advance — the agent asks, you answer. |
| `data/free-listings-237.csv` | All 237 free sites: name, category, submission URL, DR, monthly traffic, dofollow/nofollow. |
| `submissions-tracker.csv` | Progress tracker. The agent updates one row per site: `submitted`, `skipped` or `blocked`, with the listing URL / confirmation and the reason. |

Breakdown: 88 directories, 10 launch sites, 23 communities, 51 marketplaces, 65 citations.

## Quick start — 2 steps

### 1. Get the repo

```bash
git clone https://github.com/sudhanshu12/free-listings-for-saas.git
cd free-listings-for-saas
```

### 2. Paste the prompt to your agent

Open this folder in your agent (Muse, Claude Code, Codex, or any agent with a browser), then paste this:

```text
Read PROMPT.md in this repo and follow it exactly.
Ask me for my listing details first, then start submitting my website to the free sites in data/free-listings-237.csv, one site at a time.
```

That's it. The agent asks for your details, you send them, and it starts submitting. You don't need to paste the 237 sites — they're already in the repo.

Or just paste the whole of `PROMPT.md` — it is self-contained and says the same thing.

## How it works

1. **Agent asks first.** It asks for the fields in `listing-kit.md` — product name, website URL, tagline, short/long description, founder, year started, support email, logo, screenshots, social links, pricing. It asks once, in one message.
2. **You answer.** Send the details. The agent saves them as the listing kit and uses *only* those facts. It never invents a tagline, founder name, start year or price.
3. **Agent submits, one site at a time.** In DR order, starting with directories and launch sites. After each site it reports back — submitted (with listing link / confirmation), skipped (with why it doesn't fit), or blocked (with what stopped it) — updates `submissions-tracker.csv`, then moves to the next site.
4. **It stops and asks you** when a site needs an email code, captcha, phone number, ID check or payment. It never pays for anything and always declines paid fast-track / featured / skip-the-line upsells.

## Rules the agent must follow (also in PROMPT.md)

- Use only the facts in your listing kit. Keep the name and description the same everywhere.
- Skip a site that does not take your kind of product, and say why. Marketplaces are mostly for apps / plugins / extensions; citations are mostly editorial pitch routes, not self-serve listings — the agent fit-checks every site.
- Never pay. Decline every paid upsell.
- Stop and ask on email code, captcha, phone, ID check or payment.
- Do not add a badge or link-back to your website unless you explicitly approve it.
- One site at a time — never submit to several sites in parallel, so a login code on one site can't get mixed up with another.

## Notes

- "Free" means the listing itself is free in the source data (2026-11-30). Some sites still sell a faster review or featured slot on top — the agent declines those.
- Some sites take weeks/months to review a free submission (e.g. Uneed's free queue). That is normal; the tracker records the confirmation, not a live listing.
- If a site has changed its form, price or rules since the sync date, the agent reports what it actually found on the live site instead of guessing.
