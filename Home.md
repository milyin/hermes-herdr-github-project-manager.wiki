Welcome to the hermes-herdr-github-project-manager wiki!

# Project manager dashboard

Tasks are tracked by issue. Each entry records assigned pane IDs, the PR link, review head SHAs, and assigned feedback IDs as applicable.

## Need attention


- [#13 — Guarded worker pane closure](https://github.com/milyin/hermes-herdr-github-project-manager/issues/13) — Implementer App identity verification failed; base conflict pending. PR: [#18](https://github.com/milyin/hermes-herdr-github-project-manager/pull/18); panes: `wN:pS`, `wN:p9` (closed), `wN:pA` (closed); target head: `0ebadbbab2f99df5b750ea9de3714b5aa9126783`; feedback: `github:pr18:b5f576975d479ca2915865fde8292014bdc8fa05:conflict`, `github:pr18:0ebadbbab2f99df5b750ea9de3714b5aa9126783:conflict`.

- [#19 — Scoped GitHub App access for reviewers](https://github.com/milyin/hermes-herdr-github-project-manager/issues/19) — Reviewer App identity verification failed. PR: [#22](https://github.com/milyin/hermes-herdr-github-project-manager/pull/22); panes: `wN:pT`, `wN:pM` (closed), `wN:pF` (closed); pending review head: `6534482deeabcb396c724aac7d7ff1a98dec3e15`.

## In progress

_None._

## In review

- [#25 — Wiki worker queues](https://github.com/milyin/hermes-herdr-github-project-manager/issues/25) — Scheduler re-review in progress. PR: [#26](https://github.com/milyin/hermes-herdr-github-project-manager/pull/26); panes: `wN:pR`, `wN:pQ`, `wN:pN` (closed), `wN:pP` (closed); assigned review head: `e692ba4bad18f2ff50333b741ed6e48b5de61963`; last reviewed head: `9db45cdbcea43bbef9be6c94c8e600b0a0732e53`; feedback: `github:comment:7203973393`, `github:review:6079028991`, `01a218d8-faca-7b42-a67a-70018c13775c#1`, `01a218d8-faca-7b42-a67a-70018c13775c#2`, `01a218e3-ca6e-7c31-b2fa-d8843b0da9c3#1`, `01a218e3-ca6e-7c31-b2fa-d8843b0da9c3#2`.

## Done

- [#11 — Cleanup working directory](https://github.com/milyin/hermes-herdr-github-project-manager/issues/11) — Allocation and retention merged; automatic removal remains open. PR: [#24](https://github.com/milyin/hermes-herdr-github-project-manager/pull/24); panes: `wN:pG`, `wN:pJ`; review head: `8fc7acdeda92947eb4daa96717b3bd68d051d2a8`; feedback: `01a218bd-4090-7482-be75-3816f8e9acee#1`, `01a218bd-4090-7482-be75-3816f8e9acee#2`, `01a218bd-4090-7482-be75-3816f8e9acee#3`.
- [#12 — Deliver complete worker handoffs through terminal sessions](https://github.com/milyin/hermes-herdr-github-project-manager/issues/12) — Merged. PR: [#21](https://github.com/milyin/hermes-herdr-github-project-manager/pull/21); panes: `wN:pE`, `wN:pD`; review head: `639c704a12e56477518a5988cbcc5810a8187bba`; feedback: `01a21882-d44f-76d1-a117-bf040952986f#1`.
- [#16 — Investigate periodic watchdog prompts when worker capacity is full](https://github.com/milyin/hermes-herdr-github-project-manager/issues/16) — Merged. PR: [#20](https://github.com/milyin/hermes-herdr-github-project-manager/pull/20); panes: `wN:pC`, `wN:pB`; review head: `f258fd2c75d2d897d1e64917745ed28d03a3ef82`.
- [#14 — Package the GitHub workflow separately and verify its merge conditions](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14) — Merged. PR: [#15](https://github.com/milyin/hermes-herdr-github-project-manager/pull/15); panes: `wN:p5`, `wN:p6`, `wN:p3`, `wM:p6`, `wM:p7`; review head: `95f2ad23b4ccda46e5ffb611ef475e94f6ef8a4c`; feedback: `01a21858-d6c0-7e10-87f5-1a9d16b4f4b3#1`, `01a2181a-4759-7b60-8822-e1c365388ac5#1`, `01a2181a-4759-7b60-8822-e1c365388ac5#2`, `01a2181a-4759-7b60-8822-e1c365388ac5#3`, `01a21800-44a9-78d3-bc7b-980204593591#1`, `01a21800-44a9-78d3-bc7b-980204593591#2`, `01a217ab-ea6e-7660-baa1-23f585ac6b13#1`, `01a217ab-ea6e-7660-baa1-23f585ac6b13#2`, `01a21783-befa-7853-8840-17d004f2736e#1`, `01a217a2-5076-7050-beca-a26b6ea19ed9#1`, `01a21783-befa-7853-8840-17d004f2736e#2`, `01a217a2-5076-7050-beca-a26b6ea19ed9#2`.
- [#7 — Implementer launch leaves an unverified Codex pane occupying the worker slot](https://github.com/milyin/hermes-herdr-github-project-manager/issues/7) — Manual recovery merged; automation remains open. PR: [#17](https://github.com/milyin/hermes-herdr-github-project-manager/pull/17); panes: `wN:p8`, `wN:p4`, `wM:p9`, `wM:pA`; review head: `19c1447a0e2c9af1ff2ef7a9ab8b46e0f3dc0498`; feedback: `01a21830-26c0-7532-b0db-cb28109034e3#1`, `01a21830-26c0-7532-b0db-cb28109034e3#2`, `01a217dc-5f18-7213-ae31-a2ffbf1bf7b7#1`, `01a217dc-5f18-7213-ae31-a2ffbf1bf7b7#2`, `01a217ae-0c2f-7980-80a7-f62980314e94#1`, `01a217ae-0c2f-7980-80a7-f62980314e94#2`.
- [#6 — GitHub workflow prompts do not explain how to invoke the configured App identity](https://github.com/milyin/hermes-herdr-github-project-manager/issues/6) — Merged. PR: [#9](https://github.com/milyin/hermes-herdr-github-project-manager/pull/9); panes: `wM:p4`, `wM:p5`, `wM:p3`; review head: `ee5e0957677f710e689024bf0afa0d7fe2a02eac`; feedback: `01a21757-be79-7d13-a5c5-1edf2f8fe70c#1`, `01a21757-be79-7d13-a5c5-1edf2f8fe70c#2`, `01a21762-ab04-7133-853d-235a75d365e4#2`.
