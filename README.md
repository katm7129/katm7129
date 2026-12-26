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

## Weekly code work

Averages per week over the last 12 full weeks. Lines exclude lockfiles and generated snapshot files.

| | PRs merged / week | Net lines / week |
|---|---:|---:|
| KJR System | 24.7 | 9,136 |
| The Modern PMO | 2.3 | 1,279 |
| Both | 27.0 | 10,415 |

![Weekly merged PRs](./profile-chart.svg)

**Category mix (share of merged PRs):** Fix 32%, Feature 29%, Docs 20%, Tests 14%, Chore/Refactor 2%, Dependencies 1%, CI/Build 1%, Security 0%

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

_Last updated: December 26, 2026_
