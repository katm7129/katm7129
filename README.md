# About me

I'm a Global Director with Fortune 50 and real-estate PMO experience. I build two products, KJR System ([kjrsystem.com](https://kjrsystem.com)), a household organizer, and The Modern PMO ([themodernpmo.com](https://themodernpmo.com)), with a team of AI agents. My goal is about 80% agent work and 20% human work, with direction, plans and production decisions staying with me.

Each business has a CEO agent, supported by Product, Architect, Design, Security, Legal, Docs and Tester specialists. Cloud coding agents write the code on feature branches and open pull requests.

Work moves through a set flow: a brief, then a plan and architecture review, then the build on a branch. Automated CI checks run first: types, lint, tests, secrets, required pages, and an automatic label that says whether the change needs the Tester. Security, Docs and Tester then review only the diff, and the Architect grades it A to D on correctness, design, tests and security, with a plain-English note on what changed and what could go wrong. I approve only A and B grades for production; anything lower goes back for a fix, and the team dashboards are updated on every push, merge and deploy.

```mermaid
flowchart LR
  A[Brief] --> B[Plan and architecture review]
  B --> C[Build on a feature branch]
  C --> D[CI checks first]
  D --> E[Security, Docs and Tester review the diff]
  E --> E2[Architect grade card A–D]
  E2 --> F[I approve the production merge]
  F --> G[Dashboards updated]
```

The system is built to stay focused. Pull requests are small and scoped. A fix loop stops after two passes and comes back to me. Every grade and approval names the exact commit it covers, and each grade card stays in the PR as the review record. PRs are kept to about 400 changed lines so they can be graded well. When the same problem shows up twice, it becomes an automated check. Security comes first: both products are being prepared for OWASP ASVS Level 2, the basis of a CASA Tier 2 assessment. Agents default to cheaper models, and the process is designed to keep usage low.

I grade my own work as a developer every week, by the same standard I use for the agents. My role is the engineering lead: I set the direction and the quality bar, and I make the production call. The agents write the code. So the grade measures the engineering process, not how many lines I typed. Each week is graded on four things the repos show. First, did changes go through pull requests instead of straight to main? Second, did PRs stay at 400 changed lines or fewer? Third, did PRs include tests? Fourth, was output steady, with no reverts? More code never raises the grade. Large PRs lower it. Since October most weeks have earned an A or A−. Test coverage in December reached 94–100% of PRs, with no reverts. The weak spot has been PR size, which grew as the products got bigger. The Architect grade card and the 400-line cap are my fix for that.

## Weekly code work

Averages per week over the last 12 full weeks. Lines exclude lockfiles and generated snapshot files.

| | PRs merged / week | Net lines / week |
|---|---:|---:|
| KJR System | 31.6 | 12,428 |
| The Modern PMO | 2.5 | 1,340 |
| Both | 34.1 | 13,768 |

![Weekly merged PRs](./profile-chart.svg)

**Category mix (share of merged PRs):** Feature 30%, Fix 27%, Tests 21%, Docs 16%, Dependencies 2%, Chore/Refactor 2%, Security 2%, CI/Build 1%

## Week by week

Weeks start Monday (ET). Net lines include merged PRs and direct pushes, and exclude lockfiles, generated files and develop-to-main promotion PRs.

| Week of | PRs merged | Net lines | KJR System PRs | KJR System net lines | The Modern PMO PRs | The Modern PMO net lines |
|---|---:|---:|---:|---:|---:|---:|
| Sep 28 | 2 | +54,988 | 2 | +54,988 | 0 | 0 |
| Oct 5 | 12 | +6,888 | 12 | +6,888 | 0 | 0 |
| Oct 12 | 51 | +6,192 | 51 | +6,192 | 0 | 0 |
| Oct 19 | 26 | +3,591 | 26 | +3,591 | 0 | 0 |
| Oct 26 | 40 | +13,159 | 40 | +13,159 | 0 | 0 |
| Nov 2 | 40 | +7,047 | 40 | +7,047 | 0 | 0 |
| Nov 9 | 27 | +9,056 | 27 | +9,056 | 0 | 0 |
| Nov 16 | 20 | +5,603 | 20 | +5,603 | 0 | 0 |
| Nov 23 | 0 | 0 | 0 | 0 | 0 | 0 |
| Nov 30 | 0 | +29,530 | 0 | +24,974 | 0 | +4,556 |
| Dec 7 | 33 | +37,596 | 12 | +22,314 | 21 | +15,282 |
| Dec 14 | 73 | +43,374 | 66 | +40,543 | 7 | +2,831 |
| Dec 21 | 87 | +52,281 | 85 | +51,544 | 2 | +737 |
| Dec 28 (so far) | 0 | 0 | 0 | 0 | 0 | 0 |
| **Monthly average** | **137.0** | **+89,768** | **127.0** | **+81,966** | **10.0** | **+7,802** |

<sub>Monthly average = average per full week over the 13 full weeks × 52/12. The current partial week is not included.</sub>

## Scores against suggested targets

| Measure | KJR System | The Modern PMO |
|---|---|---|
| PR size | ![PR size](https://img.shields.io/badge/PR%20size-close-d4a72c) | ![PR size](https://img.shields.io/badge/PR%20size-off%20target-cf222e) |
| Lead time | ![Lead time](https://img.shields.io/badge/Lead%20time-on%20target-2ea44f) | ![Lead time](https://img.shields.io/badge/Lead%20time-on%20target-2ea44f) |
| Merge frequency | ![Merge frequency](https://img.shields.io/badge/Merge%20frequency-close-d4a72c) | ![Merge frequency](https://img.shields.io/badge/Merge%20frequency-off%20target-cf222e) |
| Change failure | ![Change failure](https://img.shields.io/badge/Change%20failure-close-d4a72c) | ![Change failure](https://img.shields.io/badge/Change%20failure-on%20target-2ea44f) |
| Work mix | ![Work mix](https://img.shields.io/badge/Work%20mix-on%20target-2ea44f) | ![Work mix](https://img.shields.io/badge/Work%20mix-on%20target-2ea44f) |
| First-try CI | ![First-try CI](https://img.shields.io/badge/First--try%20CI-on%20target-2ea44f) | ![First-try CI](https://img.shields.io/badge/First--try%20CI-on%20target-2ea44f) |
| Test share | ![Test share](https://img.shields.io/badge/Test%20share-on%20target-2ea44f) | ![Test share](https://img.shields.io/badge/Test%20share-on%20target-2ea44f) |
| Rework | ![Rework](https://img.shields.io/badge/Rework-on%20target-2ea44f) | ![Rework](https://img.shields.io/badge/Rework-on%20target-2ea44f) |

_Last updated: December 30, 2026_
