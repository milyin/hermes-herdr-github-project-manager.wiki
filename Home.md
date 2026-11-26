Welcome to the hermes-herdr-github-project-manager wiki!

# Project manager dashboard

Tasks are tracked by issue. Each entry records assigned pane IDs, the PR link, review head SHAs, and assigned feedback IDs as applicable.

## Need attention

- [#7 — Implementer launch leaves an unverified Codex pane occupying the worker slot](https://github.com/milyin/hermes-herdr-github-project-manager/issues/7) — [PR #17](https://github.com/milyin/hermes-herdr-github-project-manager/pull/17). Changes requested on current head `503ddd0bd49e6a18d7d9e3f47ad4d080c419a5ca` by reviewer `wN:p4`, comment `#7:#17`, turn `01a217dc-5f18-7213-ae31-a2ffbf1bf7b7`; prior head `4aa2b5c37f3658031127aec8c0b1c36cf0d4809f` also had changes requested. Former assignments `wM:p9` and `wM:pA` unavailable in the current workspace. Follow-up deferred, not admitted: the only slot is occupied by `wN:p3`. At the next free slot recheck the head, then dispatch an implementer in a fresh checkout if the former assignment is still unavailable. Pending feedback `01a217dc-5f18-7213-ae31-a2ffbf1bf7b7#1`: the installed receiver omits parameters for active turns, so a lost run reply can suppress approval escalation; preserve verified managed-turn identity and distinguish it from operator work (engine around line 276; receiver around line 284; reproduce with the real response shape). Pending feedback `01a217dc-5f18-7213-ae31-a2ffbf1bf7b7#2`: guarded close checks pane ID and zoom, not native turn state; an operator turn can start after the idle check (engine around line 578; pane-manager around line 607). Serialize cleanup with admission or defer closure when safety cannot be verified. Prior assigned feedback IDs: `01a217ae-0c2f-7980-80a7-f62980314e94#1` (proven no-write retries verified), `01a217ae-0c2f-7980-80a7-f62980314e94#2` (blocked turn escalation still incomplete after lost reply).

## In progress

_None._

## In review


- [#14 — Require independent human approval of the exact PR head before any managed merge](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14) — [PR #15](https://github.com/milyin/hermes-herdr-github-project-manager/pull/15). Active reviewer `wN:p3`, comment `#14:#15`, admitted turn `01a217dc-1cfe-7891-a192-b63743706dc9`. Former assignments unavailable in the current workspace: implementer `wM:p6`, reviewer `wM:p7`. Review heads: `9ff04e24cdad99fe60072edede42109ec8e14de5` (current, verdict pending), `beb617a6a7bf8cb5737c267e9abed6828e4bedf3`, `059712eb92bb39e33f6c458dbcfc36156b4c7198`, `98d19b60f054cc8045ab9dc9b2df17b93e8ed2eb` (changes requested). Assigned feedback IDs: `01a217ab-ea6e-7660-baa1-23f585ac6b13#1` (remove GitHub-specific engine additions), `01a217ab-ea6e-7660-baa1-23f585ac6b13#2` (prompt-only exact-head human approval). Prior runtime feedback `01a21783-befa-7853-8840-17d004f2736e#1` and `01a217a2-5076-7050-beca-a26b6ea19ed9#1` superseded by [owner clarification](https://github.com/milyin/hermes-herdr-github-project-manager/pull/15#issuecomment-7191140641). Dismissal feedback `01a21783-befa-7853-8840-17d004f2736e#2` and `01a217a2-5076-7050-beca-a26b6ea19ed9#2` passed on the prior head; verify behavior on the current head. Current pushed head verified on GitHub; prior implementation report unavailable. No merge without independent human approval of the exact current head.

## Done

- [#6 — GitHub workflow prompts do not explain how to invoke the configured App identity](https://github.com/milyin/hermes-herdr-github-project-manager/issues/6) — [PR #9](https://github.com/milyin/hermes-herdr-github-project-manager/pull/9) merged into `main` as `b716fc3f8fbb97fc4302baab6e5a43407b107a66` without a human review; see [#14](https://github.com/milyin/hermes-herdr-github-project-manager/issues/14). Review heads: `ee5e0957677f710e689024bf0afa0d7fe2a02eac` (clean worker verdict, turn `01a2176b-be38-7382-99ad-70d99397be5e`), `5ee54eb9e31d4734743a5fcc41c8f071113b8eb7` and `c995f0977dc5785f15e62362a774a64ac6de04b7` (changes requested). Assigned feedback IDs, verified resolved: `01a21757-be79-7d13-a5c5-1edf2f8fe70c#1`, `01a21757-be79-7d13-a5c5-1edf2f8fe70c#2`, `01a21762-ab04-7133-853d-235a75d365e4#2`. No pending pane closure: implementer `wM:p4`, reviewer `wM:p5` and prior launch pane `wM:p3` confirmed absent.
