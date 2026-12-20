# Review a revision for RKA Writer

This proposed exchange leaves standalone reviews unchanged. Version 0.22.0
checks one indexed edition per run and can audit individual candidate wordings.
[Issue 11](https://github.com/rka-project/review-academic-writing/issues/11)
proposes revision-wide alignment, recurrence tracking and a stop recommendation.
The current scripts do not exchange these messages automatically.

## Keep the two reading tasks separate

- **First reading.** Use the approved, reader-visible edition of the preview.
  Check that it excludes source comments, Sentence Intents, feedback, earlier
  reviews and private notes before indexing. Indexing normalizes line endings
  and can preserve TeX comments. If the edition contains annotations, request
  a clean export. Give each blind reader only its native packet and generic
  instructions. Keep the source map and exchange envelope with the coordinator.
- **Fidelity audit.** Give a separate auditor the original anchors, candidate
  wording, basis and original hedges per [staged review](staged-review.md).
  Compare against the original each time. Inspect the verdict and individual
  checks even when the command succeeds. Return changed or uncertain meaning
  for review. A preserved verdict grants no editing permission.

Writer V0 makes no model calls. A separately requested review follows the
authorized runtime and scope. An isolated audit covers only its supplied text.
Only a completed staged review can claim the full [report](output-contract.md).
At quick depth, wording and fidelity auditing remain outside coverage.

## Return evidence for the exact preview

Use Writer's proposed `rka.revision-handoff/1` contract in
`rka-project/rka-writer:docs/contracts/revision-handoff-v1/README.md` and
its adjacent `handoff.schema.json`. Keep native reports and receipts intact.

1. Bind the `review` reply to its `preview` parent by message ID. Match the
   workspace, paper, round, base revision, manifest and candidate digest.
   Do not substitute a Core project ID for the workspace ID.
2. Return the clean edition's `snapshot_id` and `snapshot_sha256`. Keep the
   native index ID (computed over normalized text) with the report. Neither
   replaces the raw source digest. Use `report` to reference the saved artifact
   and `findings` to reference its issues. Resolve each issue within the run
   and snapshot by `candidate_id`, block and exact quote. Writer maps anchors
   to the candidate and intent versions privately. A repeated quote, missing
   mapping or changed base needs reconciliation before reuse. Re-index revised
   text in a new run. `corrected-run` only corrects work on the same index.
3. Keep one logical review ledger in Writer's paper workspace. The reviewer
   contributes findings and audit evidence. An accepted finding means the
   reviewer retained it for reporting. Writer records the author's disposition
   and any actual edit. Proposal Desk links requests and follows up with their
   owners. A recurrence or stop recommendation is advisory.

The proposed `verdict` describes fidelity (`preserved`, `changed` or
`undetermined`). Use `not_assessed` when no audit covered the change, including
quick reviews. The independent `stop` recommendation concerns further review
(`continue`, `stop` or `undetermined`). Leave it `undetermined` without a basis.
An empty list of findings alone supports neither preservation nor stopping.

Never overwrite a manuscript, approve feedback, close a collaborator request
or infer delivery from a successful review.
