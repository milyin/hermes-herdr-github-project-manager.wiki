Welcome to the hermes-herdr-github-project-manager wiki!

# Project manager dashboard

Tasks are tracked by issue. Each entry records assigned pane IDs, the PR link, review head SHAs, and assigned feedback IDs as applicable.

## Need attention

_None._

## In progress

- [#7 — Implementer launch leaves an unverified Codex pane occupying the worker slot](https://github.com/milyin/hermes-herdr-github-project-manager/issues/7) — [PR #17](https://github.com/milyin/hermes-herdr-github-project-manager/pull/17). Assigned panes: implementer `wM:p9` (admitted follow-up `01a217b5-a4a2-7101-bb2a-384fce849c95`), reviewer `wM:pA` (completed review `01a217ae-0c2f-7980-80a7-f62980314e94`). Both comments: `#7:#17`. Reviewed head: `4aa2b5c37f3658031127aec8c0b1c36cf0d4809f` (changes requested). Assigned feedback IDs: `01a217ae-0c2f-7980-80a7-f62980314e94#1` (allow guarded cleanup for proven no-write refusals), `01a217ae-0c2f-7980-80a7-f62980314e94#2` (preserve verified turn identity and escalate managed turns awaiting approval). Findings and evidence sent directly to the implementer.
- [#14 — Require independent human approval of the exact PR head before any managed merge](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14) — [PR #15](https://github.com/milyin/hermes-herdr-github-project-manager/pull/15). Assigned panes: implementer `wM:p6` (admitted follow-up `01a217b0-89fa-7c60-a8fc-2d5740eb84d8`), reviewer `wM:p7` (completed review `01a217ab-ea6e-7660-baa1-23f585ac6b13`). Both comments: `#14:#15`. Reviewed heads: `beb617a6a7bf8cb5737c267e9abed6828e4bedf3`, `059712eb92bb39e33f6c458dbcfc36156b4c7198`, `98d19b60f054cc8045ab9dc9b2df17b93e8ed2eb` (changes requested). Assigned feedback IDs: `01a217ab-ea6e-7660-baa1-23f585ac6b13#1` (remove GitHub-specific engine additions) and `01a217ab-ea6e-7660-baa1-23f585ac6b13#2` (prompt-only independent exact-head approval check before a SHA-pinned direct merge). [Owner clarification](https://github.com/milyin/hermes-herdr-github-project-manager/pull/15#issuecomment-7191140641) supersedes the prior runtime-isolation implementation requested under `01a21783-befa-7853-8840-17d004f2736e#1` and `01a217a2-5076-7050-beca-a26b6ea19ed9#1`. Dismissal tests for `01a21783-befa-7853-8840-17d004f2736e#2` and `01a217a2-5076-7050-beca-a26b6ea19ed9#2` passed on the reviewed head; retain fail-closed behavior in the revised workflow. Findings and scope sent directly to the implementer.

## In review

_None._

## Done

- [#6 — GitHub workflow prompts do not explain how to invoke the configured App identity](https://github.com/milyin/hermes-herdr-github-project-manager/issues/6) — [PR #9](https://github.com/milyin/hermes-herdr-github-project-manager/pull/9) merged into `main` as `b716fc3f8fbb97fc4302baab6e5a43407b107a66` without a human review; see [#14](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14). Review heads: `ee5e0957677f710e689024bf0afa0d7fe2a02eac` (clean worker verdict, turn `01a2176b-be38-7382-99ad-70d99397be5e`), `5ee54eb9e31d4734743a5fcc41c8f071113b8eb7` and `c995f0977dc5785f15e62362a774a64ac6de04b7` (changes requested). Assigned feedback IDs, verified resolved: `01a21757-be79-7d13-a5c5-1edf2f8fe70c#1`, `01a21757-be79-7d13-a5c5-1edf2f8fe70c#2`, `01a21762-ab04-7133-853d-235a75d365e4#2`. No pending pane closure: implementer `wM:p4`, reviewer `wM:p5` and prior launch pane `wM:p3` confirmed absent.
