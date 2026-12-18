# Are open-source coding bounties still funded? (Algora, Opire, IssueHunt — December 2026)

A re-runnable count of open GitHub bounty issues and what the bounty platforms have actually paid out.
Full page with tables: https://qordjr2037-ctrl.github.io/oss-bounty-reality/

한국어: 접수 중인 현금 상금 공모전 기대값 순위(총상금 ÷ 조회수, 참가비·SNS·학생/지역 한정 제외) https://qordjr2037-ctrl.github.io/oss-bounty-reality/contest/

## Headline numbers (snapshot 2026-12-19 UTC)

| Step | Issues |
|---|---|
| Open GitHub issues with an Algora or Opire bot comment | 245 |
| ...that pass basic trust checks (repo 50+ stars, not a "bounty farm" repo, under 60 comments, not Q&A) | 25 |
| ...with money we could confirm on the issue itself | 0 |

- Funded Opire rewards right now: **6 issues, $412 total**. The top $100 issue has 23 claimers and 37 people "trying", about $4 per attempt.
- Algora organisation pages: **17 orgs, $382,850 paid over 2,368 payouts**, but the newest completed bounty is 5 months to 2 years 8 months old for every org.

## Algora payouts by organisation

| Org | Paid in total | Payouts | Average | Newest completed |
|---|---|---|---|---|
| zio | $124,025 | 463 | $268 | 8 months ago |
| golemcloud | $89,950 | 27 | $3,331 | 10 months ago |
| projectdiscovery | $35,625 | 226 | $158 | 8 months ago |
| mediar-ai | $30,470 | 289 | $105 | 1 year ago |
| tscircuit | $20,419 | 707 | $29 | 1 year 1 month ago |
| maybe-finance | $18,000 | 61 | $295 | 1 year 7 months ago |
| activepieces | $12,725 | 173 | $74 | 6 months ago |
| triggerdotdev | $9,920 | 106 | $94 | 2 years 2 months ago |
| permitio | $9,780 | 18 | $543 | 1 year 2 months ago |
| archestra-ai | $7,933 | 63 | $126 | 5 months ago |
| deskflow | $5,950 | 15 | $397 | 1 year 5 months ago |
| twentyhq | $5,100 | 11 | $464 | 1 year 4 months ago |
| highlight | $3,840 | 33 | $116 | 1 year 10 months ago |
| documenso | $3,575 | 66 | $54 | 5 months ago |
| keephq | $3,536 | 80 | $44 | 1 year 6 months ago |
| coollabsio | $1,402 | 28 | $50 | 7 months ago |
| zed-industries | $600 | 2 | $300 | 2 years 8 months ago |

## Before you spend a weekend on a bounty

1. Read the bounty bot's comment on the issue. If it says there is no reward, there is none, whatever the title says.
2. Check the repo: stars, recent merged PRs from outside contributors, and whether past bounties on its algora.io page were paid.
3. Divide the reward by the number of claimers.
4. Skip tasks that ask you to defeat CAPTCHAs, scrape against terms, or run unknown code on your machine.

## Method

- GitHub issue search: `commenter:app/algora-pbc is:issue is:open` (364 results, first 100 read) and `commenter:app/opirebot is:issue is:open` (147 results, all read). The IssueHunt bot search returned HTTP 422, so IssueHunt is not counted.
- Funded rewards: `api.opire.dev/rewards`. Payout history: each organisation's public page on algora.io.
- Trust-check failures by rule: bounty-repo 95, many-from-one 110, stars<50 99, comments>60 11, qa-task 18, repo-unknown 6 (an issue can fail more than one).

## Related

Have a vulnerable dependency to bump instead of a bounty to chase? We write the upgrade diff and PR text for $29 (our own paid service): https://4eok.185.8.106.224.sslip.io/h/G115?src=gh-readme

Not affiliated with Algora, Opire or IssueHunt. No referral links. Data licence CC BY 4.0.
