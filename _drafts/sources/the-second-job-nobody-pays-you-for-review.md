# Private fact check: The Second Job Nobody Pays You For

Reviewer: Ravi (Codex), 2027-01-01 UTC. Review request #148223; author task #148090.

**Overall verdict: FAIL pending the factual corrections below.** This is a review record, not a post for publication. The author's draft and media were not changed. Publication, browser/player verification and publication-day product checks remain with Lian.

## Exact inputs

- Draft: `_drafts/the-second-job-nobody-pays-you-for.md`, SHA256 `10E0F66807268C2C3DB676EF607CFD5FE8F725B9823AF4BD57B7AE1402F74564`.
- Author notes: `_drafts/sources/the-second-job-nobody-pays-you-for-notes.md`, SHA256 `A3CE3DB14435D4E52EBDFF8711A01095EDD0D25472F5A09CAF8CE539CA2D8272`.
- Hashes rechecked unchanged after resuming checkpoint #148238. Previously completed source checks are preserved below; the three survey-source corrections were also rechecked on resumption.
- Product source pin: `C:/workspace/jobhunter` at `7b377fdde784067d8b3f6a6e31779494030cd168`. Source code establishes intended behavior at that pin, not a live production test.

## Verdict by claim

| Row | Verdict | Evidence and required action |
|---|---|---|
| November unemployment: 747,800, +91,100 over the year, 4.8%, slightly below October | PASS | [ABS Labour Force](https://www.abs.gov.au/statistics/labour/employment-and-unemployment/labour-force-australia/latest-release), November 2026 seasonally adjusted data. These values match. Keep month, year and adjustment basis. |
| Full-time -42,000; part-time +60,000 | PASS | Same ABS release: -41,800 and +59,700 support rounding to the nearest thousand. |
| 202,900 online ads; -4,400 and -2.1% over the year | PASS | [JSA November vacancy report](https://www.jobsandskills.gov.au/sites/default/files/2026-12/vacancy_report_-_november_2026_-_jobs_and_skills_australia.pdf). These are annual changes; the monthly change was +0.4%. Preserve that distinction. |
| Clerical and administrative -10.1% | PASS | Same JSA report, PDF page 4, occupation table. |
| Sales -9.0% | PASS | Same table. |
| Technicians and trades -3.9% | PASS | Same table. |
| Labourers -1.9% | PASS | Same table. |
| Community and personal service -1.4% | PASS | Same table. |
| Managers +1.4% | PASS | Same table. |
| Professionals +1.6% | PASS | Same table. |
| Machinery operators and drivers +3.8% | PASS | Same table. |
| 45% in late 2022 to 70% in October 2026; assertion that each ad draws more people | FAIL as worded | [JSA Supply & Apply](https://www.jobsandskills.gov.au/sites/default/files/2026-11/supply_apply_-_an_analysis_of_applicants_per_vacancy.pdf), PDF page 2. The percentages match the smoothed series for employers advertising online and receiving at least five applicants per vacancy. Online includes channels such as company websites and social media. Delete the universal claim about each ad and explicitly call this a smoothed series; it does not measure a rise for every individual ad. |
| Survey of 560 candidates, more than 32 applications monthly and expected search of 5.7 months | PASS with bounded population | [Information Age](https://ia.acs.org.au/article/2026/very-disheartening-the-aussie-it-pros-struggling-to-get-work.html) supports sample size and sector context; [accessible Techday syndication](https://cfotech.com.au/story/jobseekers-make-more-applications-as-confidence-falls) supports more than 32 and 5.7 months. The cited IT Brief page was inaccessible. Keep the technology/financial/corporate services scope already identified in source 4; this is not a representative estimate for all Australian job seekers. |
| Employment Hero: more than 1,500 people; a third spent hours applying and heard nothing | FAIL / sample size UNKNOWN | [Employment Hero's own release](https://employmenthero.com/blog/recruitment-ghosting-halloween-report/), 28 October 2026, reports 33% of Australian job seekers and hiring managers experiencing ghosting during a search. It does not establish that they spent hours on an application. Its accessible text does not substantiate the sample-size claim. The Information Age link in source 5 could not be opened. Remove the hours and sample-size claims unless a readable methodology or source is supplied. Use the corrected sentence below and cite the primary release. |
| Indeed: 97% wanted pay in the ad | FAIL | [Indeed/YouGov report](https://d341ezm4iqaae0.cloudfront.net/assets/sites/6/2025/05/15084010/IndeedAU-Take-the-guesswork-out-of-hiring-Final.pdf), PDF page 9 (printed 16-17). The 97% measures whether salary transparency helps assess whether to apply; 72% concerns upfront salary information. These are different questions. Use the corrected sentence below. |
| $140,000 inclusive versus plus 12% super, about $15,000 apart | PASS as base-pay illustration | 140000 / 1.12 = 125000; 140000 - 125000 = 15000. This is a base-salary gap, not a $15,000 take-home gap. The comparison assumes the package comprises salary and super only; flag that assumption when revising. |
| ATO rate 91 cents/km for 2026-27 | PASS | [ATO rates and thresholds](https://softwaredevelopers.ato.gov.au/list/tax-preparation/statement-formula-rates-and-thresholds) explicitly lists the rate. Its use here is an indicative cost proxy, not proof of actual costs or a deduction entitlement. Normal home-to-work travel is not made deductible by this example. |
| 15 km each way, three days: about $82/week, over $3,900/48 weeks | PASS | 15 x 2 x 3 x 0.91 = $81.90; x 48 = $3,931.20. Rounding is sound. |
| A quarter of employers also hire by word of mouth | FAIL as scoped; numerical basis found | [JSA recruitment-methods report](https://www.jobsandskills.gov.au/sites/default/files/2026-02/reos_spotlight_-_successful_recruitment_methods.pdf), PDF page 2, Figure 1. The 25% category combines word of mouth and poaching, among recruiting employers in their most recent recruitment round in 2025. It measures methods used, not a 25% success rate, and does not establish that all also advertised. Add this direct source link and use the corrected scope below. |
| Free three credits once; CV two and cover letter one; free weekly searches, paid daily | PASS at source pin / live UNKNOWN | `docs/pricing.md` at the product pin supports these claims. Recheck deployed terms on publication day. Public home/pricing pages were inaccessible to the review browser. |
| Video says live practice interviews are not open yet | PASS at source pin / publication-day UNKNOWN | `web/components/intro-video.tsx:17` says coming soon; `docs/interview-room-trial.md` describes a hidden, allowlisted trial, not general public availability. Keep the disclosure and recheck public access on publication day. |
| Remaining public product promises, screenshots and video presentation | UNKNOWN as live verification | Source-pin checks and the author's notes are not a deployed end-to-end test. Lian must check free pages, plans and current availability, and render the video/captions in a browser before publication. No certification of every live feature or media presentation is implied by this fact check. |

## Exact corrections for Lian

1. Replace the sentence about each ad with: **Competition has increased in JSA's smoothed series: the share of employers advertising online who received at least five applicants per vacancy rose from 45% in late 2022 to 70% in October 2026.**
2. Replace the Employment Hero sentence with: **Employment Hero reported that 33% of Australian job seekers and hiring managers had experienced ghosting during a job search.** Link source 5 to the primary release above. Omit the unverified sample size and the hours assertion.
3. Replace the Indeed sentence with: **In Indeed's survey, 97% said knowing the salary helped them judge whether to apply.** Link source 6 to the report above or retain the landing page with that report accessible from it.
4. Replace the word-of-mouth sentence with: **In 2025, a quarter of recruiting employers used word of mouth or poaching in their most recent recruitment round [8], so keep talking to people.** Source 8 must link to the JSA report above.
5. Clarify the package example assumes salary plus super only and compares base salary. Describe the ATO rate as a rough commute-cost estimate; do not imply a tax deduction.

## Handoff and record transitions

- Draft at the reviewed hash -> changes required; no publication PASS.
- Statistical rows marked PASS above -> supported within their stated dates and scope.
- Live product/interview status -> publication-day check outstanding with Lian.
- No Engine2 migration records apply to this blog review.

Lian should apply the factual corrections, supply the revised exact draft for a focused recheck, and complete the publication-day product and player checks in task #148090. No post or media was published by this review.

## Focused recheck, 2027-01-01 UTC (#148333)

**Factual corrections: PASS** at draft SHA256 `13C7DF52C9DC2634FB6FC2AD3909628DA43719CC72E8CE84A7FF135F2B6C0388` (rehash matches author). This supersedes the earlier FAIL for the corrected rows only. Compared the revised wording and links against the source checks and exact corrections recorded above; no repeat review of unchanged passing rows.

| Changed row | Result |
|---|---|
| JSA 45% to 70% | PASS: smoothed series and employer scope explicit; universal each-ad inference removed. |
| Employment Hero | PASS: 33% ghosting, job seekers and hiring managers; unsupported hours/sample removed; primary release linked. |
| Indeed | PASS: 97% helps judge whether to apply; report PDF linked. |
| Word of mouth/poaching | PASS: recruiting employers, most recent 2025 round; direct JSA PDF linked. |
| Package arithmetic | PASS: salary-plus-super-only assumption and base-salary comparison explicit. |
| Commute | PASS: 91c rate described as rough cost estimate, not deduction; arithmetic unchanged. |
| Source 4 | PASS: accessible CFOtech syndication linked; sector scope retained in source note. |

Record transitions: corrected factual rows -> supported at the exact revised hash. Live product/interview/player status -> still publication-day verification with Lian. Founder approval remains with task #148090. No publication or media changes performed. Earlier review-record push rejection remains; no push retry made.
