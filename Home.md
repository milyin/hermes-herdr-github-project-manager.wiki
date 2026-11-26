Welcome to the hermes-herdr-github-project-manager wiki!

# Project manager dashboard

Tasks are tracked by issue. Each entry records assigned pane IDs, the PR link, review head SHAs, and assigned feedback IDs as applicable.

## Need attention

- [#14 — Require independent human approval of the exact PR head before any managed merge](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14) — [PR #15](https://github.com/milyin/hermes-herdr-github-project-manager/pull/15), current head `3ea9c71a85649301afd452018b81360f9d051fc5`. Re-review deferred: implementer `wM:p6` is now unlocked but active; its prior completed turn `01a21787-3f11-7593-85b0-b0f43bcc4e31` is queryable, with delivery `none` while active. Reconcile the latest result and PR head when idle before sending to reviewer `wM:p7`. Prior implementation report: scoped reads and one configured wiki page update only; merge-related and target-branch writes denied; legacy or unverifiable sessions held; App-enabled worker admission requires an operator; incomplete dismissal evidence blocks approval. Reported 39 tests and disposable-profile dispatch checks. Pane comments: `#14:#15` on both panes. Prior review: `98d19b60f054cc8045ab9dc9b2df17b93e8ed2eb` (changes requested, turn `01a21783-befa-7853-8840-17d004f2736e`). Assigned feedback IDs `01a21783-befa-7853-8840-17d004f2736e#1` (write boundary) and `01a21783-befa-7853-8840-17d004f2736e#2` (dismissal evidence) reported fixed, pending verification. No merge without independent human approval of the exact current head.

## In progress

- [#7 — Implementer launch leaves an unverified Codex pane occupying the worker slot](https://github.com/milyin/hermes-herdr-github-project-manager/issues/7) — implementer `wM:p9`, comment `#7:#-`, admitted turn `01a217a1-460d-7e90-8759-d32c5a3bceb3`. PR: none. Review heads: none. Assigned feedback IDs: none.

## In review

_None._

## Done

- [#6 — GitHub workflow prompts do not explain how to invoke the configured App identity](https://github.com/milyin/hermes-herdr-github-project-manager/issues/6) — [PR #9](https://github.com/milyin/hermes-herdr-github-project-manager/pull/9) merged into `main` as `b716fc3f8fbb97fc4302baab6e5a43407b107a66` without a human review; see [#14](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14). Review heads: `ee5e0957677f710e689024bf0afa0d7fe2a02eac` (clean worker verdict, turn `01a2176b-be38-7382-99ad-70d99397be5e`), `5ee54eb9e31d4734743a5fcc41c8f071113b8eb7` and `c995f0977dc5785f15e62362a774a64ac6de04b7` (changes requested). Assigned feedback IDs, verified resolved: `01a21757-be79-7d13-a5c5-1edf2f8fe70c#1`, `01a21757-be79-7d13-a5c5-1edf2f8fe70c#2`, `01a21762-ab04-7133-853d-235a75d365e4#2`. No pending pane closure: implementer `wM:p4`, reviewer `wM:p5` and prior launch pane `wM:p3` confirmed absent.
