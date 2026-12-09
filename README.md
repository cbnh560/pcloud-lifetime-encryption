# Is pCloud Legit? A $499 Lifetime Bet, the 2026 ETH Zurich Study pCloud Calls Theoretical, and the Fine Print Most Reviews Skip

pCloud is a real company with a working product: pCloud AG, registered in Baar, Switzerland, in business since 2013, and by its own count more than 22 million users. Money paid to it buys storage that uploads at close to your line speed and comes back when you ask for it. Whether it is private enough for your files is a separate question with a less comfortable answer. Outside a paid add-on, pCloud holds the encryption keys and can technically open anything you upload.

The lifetime pricing is the other half of the pitch. 2 TB costs $499 once, the same as five years at $99.99 a year, with a 14-day refund window and a definition of "lifetime" that runs 99 years or your own life, whichever ends first.

What follows: every plan pCloud sells, the two different security stories it tells, the clauses that decide whether a lifetime license is a good bet, and the cases where you should pay someone else.

> **Quick pick**
> - Most people: 2 TB on yearly billing at $99.99, run it for a year, keep the 14-day refund in reserve.
> - Sure you'll still be using it in five years: 2 TB lifetime at $499.
> - Photos and video archives under 500 GB: 500 GB at $49.99 a year, or $219 once.
> - A team of three or more: Business at $7.99 per user per month billed yearly, with the Crypto folder included.
>
> 👉 [See pCloud's current plans and prices](https://partner.pcloud.com/r/159847)

## Every pCloud plan, and what the price actually buys

pCloud sells three storage sizes on monthly, yearly or one-time terms, a family plan that only comes as a lifetime purchase, and two per-seat business tiers. Billing choice is the only thing that changes between the three personal tiers; the storage is the whole difference.

| Plan | What you get | Price (USD, before tax) | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | 2 GB on signup, up to 10 GB through setup tasks and invites; same transfer speed as paid | $0 | — | [Start free](https://partner.pcloud.com/r/159847) |
| Premium 500 GB | 500 GB, no per-file size limit, 1 TB of shared-link traffic a month | $4.99/mo · $49.99/yr · $219 once (list $279) | Monthly, yearly, lifetime | [See the 500 GB price](https://partner.pcloud.com/r/159847) |
| Premium Plus 2 TB | 2 TB, 4 TB of shared-link traffic a month | $9.99/mo · $99.99/yr · $499 once (list $709) | Monthly, yearly, lifetime | [See the 2 TB price](https://partner.pcloud.com/r/159847) |
| Ultra 10 TB | 10 TB, 20 TB of shared-link traffic a month | $29.99/mo · $299.99/yr · $1,499 once (list $2,799) | Monthly, yearly, lifetime | [See the 10 TB price](https://partner.pcloud.com/r/159847) |
| Family | 2 TB for $749 or 10 TB for $1,849, split across up to five people | $749 / $1,849 once | Lifetime only | [Check the family plan](https://partner.pcloud.com/r/159847) |
| Business | 1 TB per user, minimum three users, Crypto folder and access controls included | $7.99/user/mo yearly · $9.99 monthly | Monthly or yearly | [Check business pricing](https://partner.pcloud.com/r/159847) |
| Business Pro | 2 TB per user, priority support, same extras | $15.98/user/mo yearly · $19.98 monthly | Monthly or yearly | [Check Business Pro](https://partner.pcloud.com/r/159847) |

Two notes on the numbers. pCloud shows local currency and any active discount at checkout, and the lifetime cards display a struck-through list price next to a lower one. The Business Pro annual rate has also appeared as $14.98 with a 25% discount label on pCloud's own plan card, so treat $15.98 as the list annual rate and read the card before paying.

## How legit is pCloud, in the ways that can be checked?

The corporate side holds up. pCloud AG has run since 2013 from Baar, keeps a free tier that costs nothing to test, and has attracted no regulatory fines or orders that safetyscorer could find in its October 2026 review, where it scored 68/100 overall and 86/100 on regulatory record. 01net gave it 9.5/10 in November 2026 and Gizmodo 4.8 out of 5 in October 2026. Neither is a security audit; both describe a service that works and a company that answers for it.

You pick a data region at signup, US (Dallas) or EU (Luxembourg), and moving an existing account to the other one later costs $19.99. The privacy policy, revised 20 October 2026, says pCloud has never sold personal data, and the iOS app declares no data used to track you. Email address, user and device IDs and purchase history are listed as used for pCloud's own marketing, which is a narrower claim than "no data collection" and worth knowing if that distinction matters to you.

The one incident on record is worth stating precisely because most reviews either skip it or overstate it. In early February 2026, users on the unofficial r/pcloud forum reported seeing file and folder names that were not theirs inside their own accounts. Clubic reported on 6 February that pCloud had opened an investigation, said it had no evidence of unauthorised access to file contents, and was assessing the case under GDPR articles 33 and 34. In a reply to a customer, posted by that customer on 23 February, pCloud's privacy team wrote that the directory structures of a very limited number of customers, meaning file names, folder names and modification dates, had been visible to other customers; that no file content, credentials or other personal data were accessible; that the cause was an edge case in the application's authorization logic and multi-tenant query handling; that it had notified the Swiss Federal Data Protection and Information Commissioner on 16 February; and that the incident was resolved. Neither account is a public notice published by pCloud, and there is no published post-mortem to check the fix against.

## What pCloud's encryption actually protects

Default storage is encrypted in transit with TLS and at rest with AES-256, with pCloud managing the keys. That is the same baseline as Google Drive or Dropbox, and it means a warrant or a compromised server can reach your files in a way that a zero-knowledge design would prevent.

Real client-side encryption exists, in one folder, for an extra fee. The Crypto folder encrypts files on your device with a per-file AES-256 key wrapped by an RSA-4096 private key before anything is uploaded, and unlocking it needs a separate Crypto Pass. pCloud cannot reset that passphrase. Forget it and the files inside are gone, permanently, with no support ticket that fixes it.

The add-on costs $4.99 a month or $49.99 a year, and pCloud's own page showed a one-time option at $150 against a $229 list price when it was read in early November 2026. Other reviews quote $150 lifetime, €150, or $229 as the one-time figure. Use the annual price as the number you can rely on and check the lifetime figure at checkout. Personal plans pay for Crypto separately; Business and Business Pro include it.

👉 [Check what the Crypto add-on costs on the plan you're considering](https://partner.pcloud.com/r/159847)

Now the part that should shape your decision. In a paper presented at ACM CCS 2024, Jonas Hofmann and Kien Tuong Truong of ETH Zurich's applied cryptography group examined five encrypted storage services and found serious flaws in four, pCloud among them. Their attacker controls pCloud's servers. pCloud, they found, did not authenticate the keys it sends to the client, so a compromised server could swap in a folder key of its choosing and read the names of files uploaded afterwards. The same position allowed renaming files, moving them between folders, dropping parts of a file, and planting files that look like your own uploads. The researchers contacted pCloud on 23 April 2024; by 10 October 2024 they had received no reply to repeated attempts. pCloud told BleepingComputer on 20 October 2024 that the paper described "theoretical attack scenarios" under "highly unrealistic conditions", that parts of it were inaccurate, and that it would improve security if it saw actionable insights. It did not say what it had changed. Reviews published in October 2026 still find no fix announcement.

Two more things a careful buyer should know. No audit of the Crypto folder or the clients has been published, the desktop and mobile apps and the servers are closed source, and there is no public bug bounty. A two-round hacking contest in 2016, the second with a $100,000 prize, ended with nobody breaking a test Crypto folder, which says something about outsiders attacking a test account and nothing about a hostile server. The ISO 27001 claim on pCloud's security page names no certification body, and the SOC 2 Type II certification belongs to the EU data centre, not to pCloud's software. The sync and file system library, pclsync, is published on GitHub under a BSD-style licence with the Crypto code included, so that piece can be inspected.

## The lifetime math, and the three clauses that come with it

$499 once against $99.99 a year is five years of yearly billing ($499.95), and every month after that is free. The 500 GB license at $219 breaks even in about four and a half years against $49.99. The 10 TB license at $1,499 matches five years at $299.99. If you are confident about staying, the arithmetic is not subtle, and future price increases don't touch a license you already own.

The clauses are where the confidence has to come from:

1. **"Lifetime" means 99 years or the account holder's life, whichever is shorter.** It is not transferable and it is not perpetual in the way a bought hard drive is.
2. **If pCloud stops operating, the account is terminated without a refund.** The license lasts exactly as long as the company does.
3. **The refund window is 14 days,** and the terms allow pCloud to refuse a refund on anything bought at a promotional price. Fourteen days is a short window for a one-off payment you may be making on a five-year horizon. Use the free tier or a one-month plan first if you are unsure.

On Black Friday 2026, pCloud's page showed 500 GB at €159, 2 TB at €379 and 10 TB at €1,099 as one-time payments when it was read on 17 November 2026. pCloud published no end date, and the order page shows the price and currency for your country. That reading is three weeks old and the sale may or may not still be running, so treat those figures as a sign of how low the lifetime prices go, not as a price you will see.

👉 [Compare the 2 TB yearly and lifetime prices side by side](https://partner.pcloud.com/r/159847)

## Limits that only show up in the help pages

None of these appear in the marketing copy, and each one has caught somebody:

- **A free account is deleted, files included, after 12 months without a login.** New users also have to verify their email within 30 days. Paid and lifetime accounts are unaffected.
- **Shared links have a monthly traffic cap:** 50 GB on the free plan, then 1 TB, 4 TB and 20 TB on the 500 GB, 2 TB and 10 TB plans. Extra traffic can be bought. A link that goes into a public forum can hit the ceiling.
- **pCloud Transfer, the no-account sending tool, caps a transfer at 5 GB and keeps the link alive for 7 days.** Adding a password drops each individual file to 200 MB, which rules out password-protected video.
- **The pCloud Save browser extension does not work on accounts with two-factor authentication enabled.**
- **File version history is 15 days on free accounts and 30 days on paid ones** according to pCloud's own plan page, extendable to a year with an add-on. One 2026 review reports 60 days for paid accounts, so confirm the figure for your plan if you rely on versioning.
- **Crypto folder sharing is documented for Business accounts only,** and Crypto files can't be pinned for offline use in the mobile apps.

## Who should not buy pCloud

If the files you care about are tax records, signed contracts, medical documents or ID scans, and you don't want to pay for the Crypto add-on on top of storage, pCloud is the wrong default. The Crypto folder is the only place your files are unreadable to pCloud, and it costs roughly $50 a year extra on personal plans.

Services that encrypt by default are the alternative. Proton Drive scores 88/100 on safetyscorer against pCloud's 68, and its Plus plan at 200 GB carries the same monthly price as pCloud's 500 GB plan. Icedrive sells a 2 TB lifetime license at the same price as pCloud's with encryption included, according to a November 2026 comparison. Neither has pCloud's transfer speed record or its 10 TB tier, and neither is the point of this article; the point is that paying for encryption separately is a real cost, and you should count it before comparing headline prices.

Heavy sharers should also look at the link-traffic caps above. If you send clients large files every week, 1 TB a month on the 500 GB plan runs out faster than the storage does.

## What to do before you pay

The decision comes down to how long you'll stay and how sensitive the files are.

- **Under 500 GB of photos, video and archives, unsure about the company:** 500 GB yearly at $49.99. Nothing is locked in, and the free tier at 2 GB to 10 GB will tell you whether the apps behave on your machines.
- **Same, but you've already decided to stay:** 500 GB lifetime at $219 pays for itself in about four and a half years.
- **Large libraries, one person:** 2 TB at $99.99 a year, or $499 once if five years is a safe assumption. 10 TB only if you're already close to filling 2 TB, since $299.99 a year for headroom you don't use is the most common wasted purchase here.
- **Several people, one bill:** the family lifetime license at $749 for 2 TB across five people beats five separate plans, and it is lifetime-only, so the same company-longevity clause applies.
- **Three or more people who need encryption:** Business at $7.99 per user per month billed yearly includes the Crypto folder, which makes it cheaper than Business-style storage plus five separate add-ons.

Two things to confirm on the checkout page before your card comes out. First, that you're inside the 14-day refund window and know the terms exclude promotional purchases. Second, whether Crypto is included in the tier you picked, because on personal plans it is not, and the one-time add-on price varies by what's displayed that day.

👉 [Pick your pCloud plan and check today's price](https://partner.pcloud.com/r/159847)
