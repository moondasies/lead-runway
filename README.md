# Lead Runway

A small prototype of a "path to first lead" view for small and mid-sized businesses whose SEO program is live but hasn't produced leads yet.

## The problem

When a B2B business starts an SEO program, the first qualified leads usually take months to arrive. In public customer reviews of AI-led SEO services I read, owners mentioned waiting roughly 2.5 to 6 months before leads started, and some saw only 1-2 leads a week at first. During that gap the owner sees a lot of activity but no outcome, and it's hard to tell "this is working, just slowly" from "this is stuck".

My assumption (not measured): this waiting period is where trust is most fragile, and a clearer view of leading indicators would reduce "is this working?" calls and early cancellations.

## What it does

- Shows where an account is on a five-step runway: pages live -> indexed -> ranking -> page one -> first lead.
- Tracks the leading indicators week over week: pages indexed, keywords in the top 50, keywords on page one, mentions in AI answers, and search visits.
- Gives a simple forecast window for the first lead, based on how fast page-one keywords are growing.
- Flags accounts where rankings haven't moved for two weeks, so a strategist checks in instead of showing a forecast.
- Writes the weekly digest an owner would receive, in plain language.

All data is sample data I wrote for three made-up businesses.

## How to run it

Download `index.html` and open it in any browser. No install, no build, no API keys.

## How it works

- `CLIENTS` holds weekly snapshots for each sample business.
- `STAGES` defines the runway steps as simple rules (for example, "Indexed" means at least 60% of live pages are indexed).
- `forecast()` uses the last two weeks of change in top-50 and top-10 keywords to estimate a first-lead window. It's a rule of thumb, not a trained model.
- `digest()` turns the week's changes into a short message.

## What I'd build next

1. Calibrate the forecast on real account history (time from first page-one keyword to first lead, by industry).
2. Add the owner's own input, like "what a good lead looks like", so the digest can talk about lead quality, not just volume.
3. Send the digest by email or WhatsApp and measure whether it reduces "is this working?" tickets.
4. Show a short "what we need from you" list (brand language, photos, approvals) when an account is waiting on the owner.
