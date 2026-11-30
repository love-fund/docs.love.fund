---
title: "Does QF bring its own distribution? What Gitcoin's data says"
description: "Measured from public Gitcoin Grants data (GG20–GG24): how many donors quadratic-funding recipients bring on their own, and what that means for love.fund's first rounds."
sidebar:
  order: 6
---

**Status:** research note, proposed. Numbers computed on 2026-11-30 from public data; method and sources below.

**Question.** Quadratic funding (QF) pays recipients by how many people support them, so every recipient has a reason to rally their own community. Can love.fund rely on that to get its first donors?

**Short answer.** Only partly. In Gitcoin's rounds, a few recipients with large owned audiences brought most of the "own" donors. The typical recipient brought very few. Most donors came from Gitcoin's existing crowd of repeat givers, which a new platform doesn't have yet.

## What the data shows

Method: per-donor analysis of the public Grants Data Portal donations dump (`data.grantsdataportal.xyz/donations.parquet`, 497,347 donations, March 2024 to May 2025), cross-checked against Gitcoin's published donor totals (they match exactly for GG20 OSS, GG22 and GG23 OSS, and within 0.4% for all of GG20). A donor who gave to exactly one project in a round is used as a proxy for "brought by that recipient".

- **Single-project donors are common, but concentrated.** 45–61% of donors gave to just one project (GG20–GG23). 85–94% of those went to the top 10% of projects. The median project had 0–3.5 such donors. Only 3–14 projects per round (out of 450–640) had 100 or more.
- **The projects with real pull had their own channel to users**: consumer apps and identity tools that could message an existing user base, with thousands of single-project donors each.
- **Most donors came from the shared crowd.** The average donor backed 3–5 projects, and 17–36% backed five or more.
- **Community-style rounds were small.** Regen, local, social-cause and science rounds had a median of 12–53 donors per project. GG24's dev-tooling round, run on a new platform, had 1,028 unique donors across 55 projects ([results](https://gov.gitcoin.co/t/gg24-oss-quadratic-funding-results/24782)), against 9,991 donors in the GG23 OSS program ([results](https://gov.gitcoin.co/t/gg23-oss-program-quadratic-funding-results/20334)).
- **Bigger matches go with more donors** (Spearman ρ = 0.90 between pool size and donors across 44 rounds), but this is a correlation, not a measured causal effect.
- **The matching formula matters.** Since GG20, Gitcoin's cluster matching (COCM) deliberately discounts donors who back only one project, and lists "donors only donated to their project" as a reason for a zero match ([GG22 results](https://gov.gitcoin.co/t/gg22-oss-program-matching-results/19645)). That works against the rallying behaviour this note is about.

## Mainstream comparison points

- An active peer-to-peer fundraiser on a mainstream platform averaged about 7 donors, 4 of them new to the organization ([GoFundMe Pro / Classy, 2016](https://proinfo.gofundme.com/rs/673-DCU-558/images/2016-12_p2p-phases.pdf)).
- Post-donation sharing adds little on its own: about 20% of donors share, and each share brought about $13 ([2018 data](https://nonprofithub.org/crowdrise-data-report/)). At today's typical gift size that is roughly 0.03 extra donors per donor (inference).

- Card giving is not the bottleneck for mainstream audiences. Across 45 sampled [Open Collective](https://opencollective.com) collectives (public API, 55,752 transactions in the last 12 months), the median share of individual backers paying by card was 77%, and 95% for community and cause collectives. Large card crowds are rare there too: of about 2,770 collectives active in 2026, the median has 11 contributors all-time and only 10 had 400 or more card backers in the past year (computed 2026-11-30).
- Audiences do follow a recipient to a new checkout when the recipient asks. One project that moved from another tipping platform to Open Collective in April 2026 rebuilt about 1,770 contributors in eight months, and a museum-rescue campaign started in September 2026 reached about 1,140 contributors in ten weeks, 98% by card (computed 2026-11-30).

## What this means for love.fund (proposed)

1. **Pick recipients by measured audience, not by category.** Plan for 1–3 anchor recipients or co-promoting partners with an owned list, app or newsletter, and treat the rest as long tail.
2. **Build tools for recipients to ask, not only for donors to share.** Per-recipient links and "your supporters unlocked $X" updates matter more than share cards.
3. **Say plainly how a recipient's own donors count.** If love.fund wants recipients to rally, its matching rule shouldn't silently discount single-project donors. The anti-fraud trade-off needs to be stated.
4. **Measure before scaling.** A first round should track donors per recipient, the share of donors new to love.fund, and donors brought per referral link. The data above gives the comparison points.

## Caveats

- Every Gitcoin number comes from crypto-wallet donors. Whether mainstream card donors behave the same way is unknown until love.fund measures it.
- "Gave to one project" is a proxy for "brought by the recipient", not proof of it.
- Per-project data before GG20 isn't in the dump. No new-donor share has been published since GG20.
