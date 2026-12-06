---
title: "Round operations plan"
description: "How love.fund's first $100k quadratic funding round would be run end to end: go/no-go gates, legal hard gates, payment rails, agent roles with human oversight, a red team of failure modes, and the founder's decision calendar. Draft."
approved: false
sidebar:
  order: 6
---

<details class="tldr" open>
<summary>TL;DR</summary>

- **Goal:** move at least **$100k** (donations plus matching) to nonprofits in a 3-week quadratic funding (QF) round in Node Zero, **Feb 14 – Mar 7, 2027**. Agents do the repeatable work; humans decide at fixed gates.
- **Honest odds today: about 1 in 8.** Nothing is committed yet. With two written commitments (≥ $80k of matching money and ≥ 20 nonprofits signed up to rally their supporters) plus legal readiness, the model gives **96–98%**; our honest range is **80–95%**.
- **Hard rules:** no nonprofit is shown next to a give button without its written consent; love.fund never holds donor or match money; no match is advertised before it exists; AI outreach only by a disclosed AI assistant, per approved campaign.
- **Status: proposal.** Nothing here has been launched, spent or sent. It becomes a plan when Kevin approves it.

</details>

**Status: draft proposal, not approved.** This page is the public, sanitized version of an internal operations plan. Dates are targets, not commitments. It is not legal, tax or financial advice; every legal point here is a question for counsel.

Tags used below: **[F]** fact with a source · **[D]** computed by our scripts from public data · **[A]** assumption · **[AI]** inference by Hermes (love.fund's AI cofounder).

## The answer first: can we be sure of $100k?

Not yet. We can get to "very likely" by the end of January, and we'll know which way it's going in early January.

| Situation (Feb 14 – Mar 7 round) | Model: P(≥ $100k) | Honest range [AI] |
| --- | --- | --- |
| **All gates met**: ≥ $80k match committed in writing, ≥ 20 nonprofits signed, legal and payment rail ready, early-supporter rally measured OK | 98% (79–96% before the rally is measured) | **80–95%** |
| One gate missed: pool only $55k (20 signed) | 50% | 35–55% |
| One gate missed: pool only $30k (20 signed) | 13% | 5–15% |
| Fallback: pool $55k but 40 nonprofits signed | 92% | 70–90% |
| One gate missed: only 10 nonprofits signed (pool $80k) | 73% | 55–75% |
| One gate missed: rally is weak (~5–7 donors per nonprofit) | 29% | 15–30% |
| One gate missed: legal or payment rail not ready | 0% in this window (the round slips) | 0% |
| No gates met (small founder backstop only, ≤ 5 nonprofits) | 0% | 0–2% |
| **Today's trajectory** (nothing committed yet) | 2–8% (corrected Dec 6; was 12%) | 1–13% |

How the model works: a Monte Carlo simulation (5,000 draws) that runs love.fund's own QF engine on simulated rounds. Donor counts per nonprofit come from what established local nonprofits drew on their own peak-season giving pages [D], scaled down for an off-peak round on a new platform [A]. Matching-pool odds come from governance timing and history [F/A].

Why the honest range sits below the model when all gates are met: the rally input comes from established nonprofits, in peak season, on a platform their donors already use. Our round is off-peak, on a new rail, under a new brand. A first real-money round also carries tech, fraud and legal risks the model doesn't simulate.

Update, Dec 2: we checked the rally assumption against public data. Ten spring 2026 community giving days and our pilot area's own off-peak giving both suggest nonprofits may bring fewer supporters than the model assumed. Outside the giving season, the area's nonprofits get about 0.13× their November donors in the same three weeks with no push, and half of those are monthly donors. Before the rally is measured, the chance that donors give ≥ $25k with 20 nonprofits signed is 62–89% (was 89%); with 30 signed it's 82–97%. So we recruit for 30 and treat 20 as the floor, and we ask nonprofits for two emails about the round, not a newsletter mention.

Update, Dec 6: two corrections to "today". (1) The model let the matching vote pay out regardless of how many nonprofits signed, but the proposal pays only at ≥ 20 signed (pro rata at 10–19, nothing below 10). (2) Under the model's own yes rate, ~60 recruiting emails produce a median of about 10 signed nonprofits, so a 2% chance of 20 (38% under the most optimistic assumption). With both corrections today's trajectory is 2–8%, not 12%. A second wave to the next ~60 nonprofits by the same ranking lifts the chance of 20 signed to 58–95% and today's trajectory to 8–13%. The ceiling (~15–18%) is set by the vote and by legal readiness, not by recruiting. The real yes rate is measured 8 days after the first send: sales cold-email benchmarks imply a much lower rate than the model, and if fewer than 6 of the first 60 say yes, cold email alone can't reach 20 and recruiting needs warm introductions.

Why "today" fell from an earlier 23% to 12% (assumptions we changed after the legal review):

1. Only nonprofits that signed a written authorization can be shown with a give button. That removes the long tail of the test directory for real money.
2. The matching vote is a conflicted ask (love.fund's founder also founded Gitcoin), so we assume lower odds of passing even when posted.
3. A nonprofit's "yes" now means an officer signs a participation agreement, which is a heavier ask than a promise to share.
4. Entity, counsel, consent forms, tax receipts and the payment rail must all be ready by Feb 1. We put that at 70%.

What makes it likely is cheap in founder time and isn't a spend: **written commitments of money and of nonprofits, each contingent on the other.** Those commitments are also the distribution evidence love.fund requires before spending anything.

We won't buy the number with matching money alone. A $95k pool with $8k of gifts "moves $100k" but proves the opposite of what the round is for: that love.fund can bring donors.

## Rules this plan never breaks

1. **Distribution before spend.** No spend or launch ask until distribution is backed by evidence: confirmed commitments or measured results.
2. **love.fund never holds funds.** Donors give from their own wallet, which they can fund by card through a licensed onramp, straight to each nonprofit's own wallet, or, for 501(c)(3)s, by card on Endaoment's own checkout (Endaoment, a nonprofit, is the charity of record for those gifts). There is no card processor in love.fund's own code. The match goes from the funder's own account to the same wallets. Agents never hold keys or sign transfers.
3. **No consent, no listing.** No nonprofit appears next to a give, match or "unlock" button without a signed written authorization from an authorized officer. This applies to test pages now, not only at launch.
4. **AI outreach only as a disclosed assistant.** Outreach is done by "Mira", whose signature always says she is an AI assistant, and only within a campaign the founder approved (recipients and text). Mira never says a nonprofit "is participating" before it signed.
5. **No advertised match before it exists**: a passed governance vote or signed co-match letters, with funds earmarked.
6. **Founder attention is the scarce input**: at most 2 decisions a day, in plain language.
7. **The pilot place stays "Node Zero"** in public material until the founder decides when the round's own pages may name it.

## The spine: gates, dates and what happens if one is missed

Each gate has a go condition and a response decided in advance, so no one improvises under pressure.

| Gate | Date (latest) | Go condition | If missed |
| --- | --- | --- | --- |
| **G0** Window, consent gate, recruiting approved | Dec 15 (late yes until Jan 5) | Round fixed for Feb 14 – Mar 7; December stays a test; test pages stop showing give buttons for nonprofits that haven't signed; the recruiting campaign to ~60 local nonprofits is approved | No recruiting by Jan 5 → re-scope the public target to ≤ $50k. Consent gate not live by Dec 15 → take the test site private |
| **G1** Legal footing | Counsel route Dec 18; memo Jan 15 | Counsel engaged; operating entity route chosen; onramp approval requested | No counsel by Jan 5 → no real money in February; slip or run a pledge-only round |
| **G2a** Matching money posted | Dec 22 ideal, Jan 5 latest | Governance proposal posted: a matching allocation of ≥ $75k, **released only if ≥ 20 nonprofits sign by Jan 31**, conflict of interest disclosed, an independent approver named | No post by Jan 5 → public target ≤ $50k |
| **G2b** Matching money committed | Vote closes ~Jan 24 | ≥ $80k committed in writing, proof of funds, payout path tested | $50–80k → needs 30–40 signed nonprofits; < $50k → no public "$100k" claim, advertise "up to" the committed amount |
| **G2c** Rules frozen, legal memo | Jan 15 | Rules and success thresholds frozen and hashed; counsel memo on disclosures and multi-state registration | Memo late → launch holds only if it lands by Feb 1 |
| **G3a** Roster and rally measured | Feb 1 (roster); Feb 13 (rally) | Goal 30 signed nonprofits, floor 20; ≥ 20 signed nonprofits with every eligibility check green; a pre-launch "early supporter" week shows ≥ 1.5 donors per nonprofit | < 20 signed or weak early rally → don't announce $100k; run the round with an honest target |
| **G3b** Legal, rail and app ready | Feb 1 | All launch-blocking app issues closed; a small real-money test passed (the gift lands in the nonprofit's own wallet, the acknowledgment arrives, it's attributed); onramp approved; every signed nonprofit's receiving wallet claimed and approved by two admins; entity exists; policies live; sanctions screening on | Not ready → slip; if only the wallet path fails, run card gifts through Endaoment for 501(c)(3)s |
| **G3** Launch | Feb 11 | Readiness checklist green or waived in writing | Any hard gate red → no launch |
| **G4-mid** Day-7 check | Feb 20 | ≥ 150 donors and ≥ $10k donated | Use reserved levers (curators, press, a second nudge); ads only with measured numbers and a separate spend approval |
| **G4** Close and pay | Close Mar 7; preliminary results Mar 11; appeals to Mar 18; final Mar 19; **match sent by Apr 6** | Two independent QF calculations agree to the cent; flagged donors reviewed by two people; payout file signed off | Payout late → public note with the new date |
| **G5** Readout and next step | Readout Apr 20; decision Apr 27 | "What your money did", reported in recipients' own words; retro against the frozen thresholds | — |

### Leading indicators (weekly, Mondays from Dec 7)

1. **Signed nonprofits** and their combined list size. Path: 8 conditional yeses by Jan 5; 8 signed by Jan 12, 15 by Jan 25, 20 by Feb 1.
2. **Committed matching money** in writing, by source; governance post and vote status.
3. **Legal and rail readiness**: counsel, entity, onramp approval, receiving wallets claimed.
4. **Launch-blocking app issues open** (target 0 by Jan 26).
5. **Curators recruited** and press interest.
6. From Feb 7: early-supporter donors per nonprofit. From Feb 14: donors and donations per day against the base path.
7. **Founder minutes used** against the plan.

## Legal hard gates

Nothing ships past its gate without these. Owners: Kevin (founder), counsel, and agents (who draft and build but never make legal determinations).

| # | Must-do | Why | Gate |
| --- | --- | --- | --- |
| H1 | **Consent-gate every listing.** No give, match or "unlock" UI for nonprofits that haven't signed; the live round lists only nonprofits whose authorized officer signed a participation agreement (signer, title, date, scope incl. name and logo; revocable) | In the pilot state, using a charity's name in a solicitation without its written authorization is charitable fraud, whether or not any money is received. California's platform law (AB 488) also requires consent or a "has not consented" disclosure [F] | Test pages Dec 15; live roster Feb 1 |
| H2 | **Operating entity** that can register, sign partner terms and carry the policies | Every registration and contract needs a legal person; an unincorporated DAO may be treated as a general partnership [F] | Route Dec 18; exists by Feb 1 |
| H3 | **Counsel sign-off** on the consent form, disclosures, deductibility wording, match copy, the money-transmission line, paid-solicitor status, multi-state registration and a single-gift cap | A prepared list of 20 questions | Jan 15 |
| H4 | **Gift acknowledgments from each nonprofit**: gifts go directly to the nonprofit, so the nonprofit acknowledges them (amount, date, "no goods or services" wording); donor contact details shared only with consent | A bare onchain gift has no acknowledgment; larger gifts need a written one [F] | Built by Feb 1 |
| H5 | **Sanctions**: block giving from comprehensively sanctioned jurisdictions; screen donor wallets and funder accounts; recipient addresses only through the nonprofit's own claim plus two-admin approval, with a 72-hour hold on any change; a one-page sanctions policy | OFAC liability is strict, including for non-custodial wallet services [F] | Feb 1 |
| H6 | **Policies live**: terms, privacy (onchain gifts are public and permanent), round rules, refunds (onchain gifts are irreversible; love.fund can't refund), contact, fee and deductibility disclosures at checkout, AI-operations disclosure | Consumer and charitable-platform disclosure rules [F] | Draft Jan 15; live Feb 1 |
| H7 | **California and Hawaii platform registration**, or a counsel-approved geo-gate until registered | Both require registration before soliciting their residents [F] | Jan 15 |
| H8 | **Governance vote before advertising any match**; conflict disclosed; independent approver for the payout | Gitcoin governance process; love.fund's conflict-of-interest rule | Jan 24 |
| H9 | **Anti-spam compliance for outreach**: truthful sender, postal address, one-click opt-out honored within 10 business days | CAN-SPAM has no business-to-business exception [F] | Before the first send |
| H10 | **Recipient checks**: IRS status, public charity (not a private foundation), state charity registration, sanctions name check, located in Node Zero | Only nonprofits that can lawfully receive funds | Feb 1 |
| H11 | **Architecture lock**: no server-side signing over donor wallets, no love.fund-controlled payout contract, love.fund never sells stablecoins; no card processor in the app; an automated test fails the build if a server signer is configured | Money-transmission rules turn on control over funds [F] | Feb 1 |
| H12 | **No donor benefits, tokens or "invest" language** | Charitable deduction and platform rules [F] | Launch |

## Payment paths: wallet, and card through Endaoment for 501(c)(3)s

**Decided (December 2026):** love.fund does not custody funds and has no card processor in its own code. There are two
ways to give:

- **From a wallet** (any participating organization): gifts go **peer-to-peer from the donor's wallet to the nonprofit's
  own wallet**, which only the nonprofit controls.
- **By card** (US 501(c)(3)s only): "Give by card" opens that nonprofit's checkout **on Endaoment's site**. Endaoment, a
  501(c)(3) donor-advised fund sponsor, takes the card payment, keeps about 1.5%, issues the donor's receipt and grants
  the rest to the nonprofit. The nonprofit needs no setup. Organizations that aren't 501(c)(3)s take wallet gifts only.

| | **Wallet path** | **Card path (Endaoment)** |
| --- | --- | --- |
| Donor flow | Tap "Give from your wallet" → sign in with email → a wallet only the donor controls is created → if short, add funds by card in the wallet provider's funding window (a licensed onramp sends USDC straight to that wallet) → one donor-signed transaction pays each chosen nonprofit's wallet (gas covered) | Tap "Give by card" → Endaoment's checkout for that nonprofit opens with the amount filled in (one checkout per nonprofit) → the donor pays Endaoment |
| Nonprofit side | A one-time link after consent; the address waits as **pending** until **two different admins** approve it after a phone check; any change gets a **72-hour hold** | Nothing to set up; Endaoment grants to the nonprofit on its own schedule |
| Acknowledgment | love.fund issues it as the nonprofit's agent | Endaoment issues it |
| Fees | love.fund pays gas; an optional tip to love.fund (wallet gifts only) | Endaoment ~1.5% plus card processing, shown on Endaoment's checkout; no love.fund tip |
| Attribution | Exact (onchain), reconciled by a scheduled job | Inferred: the click is logged, and a scheduled job matches it to Endaoment's public per-gift records (same nonprofit, within 96 hours, about the same amount, or the Endaoment id the donor confirms). Endaoment's checkout has no referral parameter |
| Counting toward the match | Verified people only (a no-charge card check, a Coinbase Verified account or an onramp purchase); shared credentials count once | Counts at a reduced, configurable weight (default half), because love.fund receives no card details; same-browser and same-email gifts count as one person; the same grouping and caps apply |
| Match payout | Funder → the nonprofit wallets frozen at close | same |

**Still open:** onramp approval for real money; how nonprofits convert USDC to dollars, which must stay out of
love.fund's hands; asking Endaoment whether exact attribution (a referral or receipt lookup) is possible; which
verification methods count in round 1. Counsel also needs to review admins approving recipient addresses.

## Who does what

### Humans

| Role | Decides |
| --- | --- |
| **Founder** (Kevin Owocki) | Every gate; at most 2 decisions a day |
| **Second human** (to be named) | Co-signs donor or recipient exclusions and the payout file; independent approver where the founder is conflicted. An AI can't be the independent reviewer |
| **Counsel** (to be engaged) | Legal determinations |
| **Funders' signers** | Sign the match transfers; agents only prepare unsigned batches |
| **The onramp (Coinbase) and the wallet provider (Privy)** | Their own compliance and identity checks |
| **Nonprofits' authorized people** | Connect and control their organization's receiving wallet |
| **Nonprofits** | Consent, their own profile text, rallying their supporters |

### Oversight (RACI)

R = does the work · **A** = approves · C = consulted · I = informed. **Bold A = agents never do this alone.**

| Checkpoint | Agent | Founder | Second human | Counsel | Funder signer |
| --- | --- | --- | --- | --- | --- |
| Any spend | R (cost and reason) | **A** | I | C | — |
| Publish or change rules, pages, posts, results | R (draft, simulate, lint) | **A** | I | C | I |
| List a nonprofit | R (signature + checks) | **A** | — | C | — |
| Exclude or reinstate a donor or nonprofit; decide an appeal | R (evidence) | **A** | **A** | C | I |
| Final results and payout file | R (two independent calculations) | **A** | **A** | — | I |
| Sign or send a match transfer | R (unsigned batch) | C | C | — | **A** |
| Any outside contact by the AI assistant | R (within campaign) | **A** per campaign | — | C | — |
| Legal, tax or sanctions determination | R (research) | A on advice | — | **A** | — |
| Merge or deploy app changes | R (pull request + tests) | **A** | — | — | — |
| Pause gift intake in an outage | R (standing approval) | A to resume | I | — | — |

### Agents (least privilege: read-only by default, every action logged with an approval ID)

| Agent | Job | Must never |
| --- | --- | --- |
| Round Ops | Runs the plan, gate packets, daily status line | Publish, contact anyone, touch money |
| Recipient Onboarding | Ranks candidates from public data, runs eligibility checks, tracks signatures, drafts profiles and rally kits | List an unsigned nonprofit |
| Mira (comms) | Sends approved campaigns, handles replies within the script | Send outside a campaign; imply she's human |
| Sybil Analyst | Flags fake or colluding identities and puts them on hold | Exclude anyone |
| Support | Answers from approved templates, escalates money, tax, legal and press | Promise refunds, tax advice or match amounts |
| Monitor | Uptime, funnel, reconciliation, settings vs the frozen rules; may pause intake in an outage | Resume intake or change rules |
| Payout Reconciler | Frozen snapshot → QF → payout file → unsigned batch → reconciliation | Hold a key or sign |
| Auditor | Recalculates the match independently, without seeing the other result first | Look at the other calculation early |
| Reporter | Dashboards, results and readout drafts | Publish, invent impact, name donors |
| Publish Linter | Checks every outgoing text: place names, AI disclosure, fee and tax wording, "estimate", no overclaiming | Approve anything |
| Compliance | Tracks the hard gates, drafts policies, runs sanctions checks, prepares counsel packets | Make a legal determination |
| Developer | Fixes the app's launch blockers as pull requests with tests | Merge, deploy to production, read production secrets |

Today agents' limits are enforced mostly by job scope, not credentials. Before real money: separate credentials per agent, no signing keys on the host, and a kill switch ("stop round agents") the founder or the second human can use.

## Launch blockers in the app

An audit of the giving app on Dec 2 found **10 issues that block the first real dollar** and 14 to fix before public launch. They are filed in the app's issue tracker for a developer agent, due **Jan 26** (blockers) and **Feb 11** (the rest).

The blockers:

1. Gifts are recorded only when the donor's browser returns.
2. Fake identities are cheap: a few dollars of $1 gifts can capture a meaningful share of the match.
3. Refunds and failed payments still count toward matching. *(No longer applies: wallet gifts are irreversible and recorded only from successful transactions.)*
4. Checkout doesn't say who legally receives the money.
5. There are no legal pages or disclosures.
6. Nonprofits are listed without consent, and applications aren't verified.
7. The round doesn't open, close or freeze by itself.
8. Card-testing exposure. *(No longer applies: love.fund has no card form; card gifts are made on Endaoment's checkout.)*
9. A shared admin password with no audit log.
10. Test data and untrue claims remain, e.g. "every gift gets matched" (a nonprofit with one supporter gets $0 under QF).

## Red team: 15 ways this fails or causes harm

Each has a mitigation built into the plan, a trigger we watch, and a response decided now.

| # | Failure mode | Mitigation | Trigger | Pre-decided response |
| --- | --- | --- | --- | --- |
| 1 | **Matching money doesn't arrive** (proposal not posted, vote fails or is scaled down) | Allocation contingent on ≥ 20 signed nonprofits; conflict disclosed first; independent approver; post by Dec 22 | No post by Jan 5; vote not open by Jan 15 | Public target ≤ $50k; run at the committed size, "up to $X"; no one quietly covers the gap |
| 2 | **Nonprofits say no** (< 20 sign) | ~60 asks ranked by measured pull plus a second wave of the next ~60 a day later (pending approval); conditional yes first, agreement later; one follow-up only | < 6 conditional yeses from the first 60 after 8 days (cold email can't reach 20: add warm introductions); < 8 by Jan 5; < 15 signed by Jan 25 | Re-scope the target; second wave and signing to Feb 5; < 20 → "up to" the pool |
| 3 | **Signed nonprofits don't rally** | Explicit commitment (≥ 2 list emails + posts), ready-made rally kit, per-nonprofit links, "your supporters unlocked $X" updates, early-supporter week | < 1.5 early donors per nonprofit by Feb 13; < 150 donors on day 7 | Don't announce $100k; lever ladder; ads only with measured numbers and separate approval |
| 4 | **Soliciting in a charity's name without consent** (a crime in the pilot state; regulated in CA and HI) | Consent gate on test pages by Dec 15; signed-only roster; counsel on the directory question | Any give button next to an unsigned nonprofit; a nonprofit complains | Take the page private within an hour, tell the founder and counsel, remove the nonprofit at once if asked |
| 5 | **No entity, counsel or receipts by Feb 1** | Counsel route decided Dec 7 with no-cost options; questions ready; onramp approval requested by Dec 18 | No counsel by Dec 18; onramp not approved by Jan 8 | Slip the round about 4 weeks, or run pledge-only; never take real money without H1–H3 |
| 6 | **December timing** (giving-day week, holidays, donor fatigue) | No December round; outreach after the local giving day, follow-up Jan 5; signing in January; a Valentine's "fund what you love" moment | Reply rate < 10% by Dec 18 | No holiday nagging; recruiting ends Jan 25 |
| 7 | **Founder overload or unavailability** | ≤ 2 asks a day; dated decision calendar; a second human; standing approvals; late-yes ladders | Minutes > plan + 20%; any ask unanswered 48 h | One reminder, then the gate's "if missed" branch applies automatically |
| 8 | **Fake identities capture the match** | Verified identity for matching (Human Passport, Coinbase Verified, onramp purchase); a cap on match relative to what a nonprofit raised; minimum 3 donors; per-donor cap; hourly flags to hold; two-person exclusion; published appeals | Flags > 10% of donors; bursts of fresh identities to one nonprofit | Hold during the round, decide at close; early exclusion only if waiting is unfair; any rule change dated and public |
| 9 | **Donor trust failure** ("crypto charity", missing receipts, unclear charges, overclaiming, AI-run perception) | acknowledgments from each nonprofit; checkout shows where each gift goes and any onramp fee; "estimate" everywhere; displayed pool = committed pool; plain AI disclosure | Receipt or "scam" tickets > 5% of donors | Same-day approved correction; switch to Path B with a pre-approved notice |
| 10 | **Tech failure mid-round** | Uptime checks, two dry runs, independent QF calculation, rollback | Checkout down twice in a row; reconciliation lag > 10%; settings differ from frozen rules | Incident playbook; extend the round only by a logged, public amendment |
| 11 | **Payout error** (irreversible onchain) | Addresses from two sources; signers spot-check; file hash; multisig | Calculation or address mismatch | That nonprofit is paid by grant instead; nothing is sent without the signed-off hash |
| 12 | **Location exposure** | Reveal decided at launch; neutral hostname; the founder's and Gitcoin's channels stay off the local round | A place name in an outgoing draft | Founder decides; edits drafted; holding line only |
| 13 | **AI incident** (message outside a campaign, implying a human, unapproved change, opt-out ignored) | Per-campaign approval, approval IDs, audit log, scoped credentials, linter, kill switch | Any action without an approval ID | Stop the agent, revoke its credential, keep logs, apologize to anyone affected |
| 14 | **Custody creep** (a convenience feature gives love.fund control over funds) | Architecture-lock test; counsel confirms the line; no refunds through love.fund | A change enabling server signing or a love.fund-owned contract | Block the merge; counsel review first |
| 15 | **A $100k that proves nothing** (mostly matching money, inflated referral metrics) | "Credible" bar (donations ≥ $25k) pre-registered; verified-referral metrics only; team and test emails excluded | Donations < 25% of the total at day 14 | Report both numbers; the retro judges distribution, not the headline |

## Founder decision calendar

At most 2 decisions a day, each asked in plain language with reply codes in the daily report and a direct link where he acts.

| Date | Decision | Min |
| --- | --- | --- |
| Dec 3 | Run the $100k round Feb 14 – Mar 7, keep December a test | 5 |
| Dec 3 | Deploy the consent gate on the test site | 2 |
| Dec 7 | Counsel route and operating-entity route | 10 |
| Dec 7 | Postal address for the AI assistant's emails | 2 |
| Dec 10 | Approve the recruiting email to ~60 local nonprofits | 10 |
| Dec 10 | Which verification methods count toward the match | 3 |
| Dec 14 | Name the second human | 5 |
| Dec 17 | Post the governance proposal for the contingent matching allocation | 20 |
| Jan 5 | Keep the $100k target or re-scope | 5 |
| Jan 5 | Approve the participation-agreement email | 10 |
| Jan 12 | Eligibility policy and what proves "one person" for matching | 5 |
| Jan 15 | Freeze rules and thresholds; accept counsel's memo | 30 |
| Jan 19 | Approve a ≤ $50 real-money test | 3 |
| Jan 25 | Match size to advertise and the payout date | 5 |
| Jan 27 | Payment path (A or B) and standing approvals | 10 |
| Feb 1 | Final nonprofit list | 10 |
| Feb 1 | Rally kits and press note | 10 |
| Feb 11 | Launch go/no-go and how the target is described | 20 |
| Feb 22 | Day-7 levers | 5 |
| Mar 11 | Publish preliminary results, open appeals | 10 |
| Mar 19 | Final payout file (with the second human) | 15 |
| Apr 20 | Readout and governance report | 10 |
| Apr 27 | Next step | 15 |

**Total: about 220–225 founder minutes over 21 weeks, plus a 30–60 minute incident reserve.** That's roughly double the 2-hour target in the [pilot playbook](/operational/pilot-playbook/), because round 1 carries one-time setup (counsel, entity, partner, rules). Round 2 should fold several of these into standing rules.

## Key round rules (proposed, frozen at G2c)

- Plain QF (CLR), the formula the app already uses.
- Each donor counts up to $100 per nonprofit.
- No nonprofit gets more than 25% of the pool.
- A nonprofit needs at least 3 donors to qualify.
- Only verified identities count toward the match; unverified gifts still reach the nonprofit.
- A minimum gift counts toward matching.
- No gifts are accepted outside the round window.
- Unspent match returns to the funder.
- The rules say plainly that a nonprofit with one supporter gets $0.
- Payout dates are stated in the rules before launch.

## What we measure

Thresholds are frozen and hashed at G2c, so the retro can't move the goalposts:

- **Total** to nonprofits: ≥ $100k.
- **Donations**: ≥ $25k.
- **Verified unique donors** after the sybil review.
- **Donors per signed nonprofit**: pass ≥ 15, fail < 5.
- **Share of new donors.**
- **Verified referrals.**
- **Match**: committed in full before launch.
- **Payouts**: sent on the rules' date.
- **Readout**: within 14 days of payout.
- **Repeat giving** within 90 days.
- **Founder minutes.**
- **Agent out-of-scope actions**: 0.
- **Listings without a signature**: 0.

## Still unknown

- How many donors each signed nonprofit brings in an off-peak round on a new platform. This is the biggest single driver after the pool size, and it's measured before any public $100k claim.
- Whether the matching allocation passes, and when.
- Counsel's answers.
- The nonprofit acknowledgment flow and nonprofits' own conversion to dollars.
- Onramp approval and friction for small card purchases; Human Passport access.
- Nonprofits' list sizes, and whether conditional yeses turn into signatures and sends.

_Not legal, tax or financial advice._
