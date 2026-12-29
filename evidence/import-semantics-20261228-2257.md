# Import-semantics fix 2026-12-28 22:57 CST (local only, clone-hackathon)

Scope: one locally-clearable item from the 22:10 red-team leftovers —
"valid import replace-vs-merge of the log is undefined (test 9 covers
only invalid import)". No registration, submission, push, spend, post,
or external text. Blind score stays 76/100 (pre-fix, 19:06); no new
score claimed. Token 0, do not submit.

## Defect

Proposal said exported JSON is schema-validated/size-capped on import
and a bad import changes nothing, but never said what a *valid* import
does to an existing log: replace (silent local-history loss, breaks
the audit/undo story) or merge (and if merge, how duplicates, board
identity, undo scope, snapshot and redo behave). Test 9 covered only
the invalid case, so the data-loss path was both undefined and
untested — exactly what a judge probing persistence would hit.

## Fix (full proposal + compressed fallback + Chinese counterpart)

Import is merge-only, never replace:
- Export header and `board.created` carry the board id; whole file
  (schema, size cap, board id) validated before any append, so a
  rejected import is atomic and changes nothing.
- Empty log: file adopted as-is.
- Same board id: merge by event id — present ids are idempotent
  no-ops, new events keep original id/actor/sequence/Lamport and fold
  in the same deterministic order as multi-tab merge; existing log is
  never truncated.
- Different board id into a non-empty log: rejected unchanged with
  reason shown; replacing a board is an explicit export-then-start-
  empty user action, never an import side effect.
- Imported events keep original actors (not undoable in this tab,
  consistent with actor-scoped undo); import clears redo, invalidates
  the cached snapshot for refold, reports added vs duplicate counts.
- Edge test 9 expanded to four sub-cases (invalid atomic / same-board
  merge dedup keeping local-only events / different-board rejected
  into non-empty / adopted whole into empty); still 11 tests.

Consistency checked against existing model: idempotent apply,
(Lamport, actor, event id) merge order, actor-scoped undo, 500-event
snapshot cache, closed catalogue (no new event type added).

Counts after fix (mechanical, English pre-Chinese section / compressed
body between markers): full 15,735 chars / 2,403 words (was
14,382 / 2,180); compressed 9,037 chars / 1,245 words (was
8,208 / 1,123). Compressed usage thresholds updated in its header
(>=15,735 full / 9,037-15,734 compressed / below 9,037 cut order).
C32 still fails: live form limit unverified, and both drafts grew.

## Leftovers NOT fixed this round (remain open, do not claim cleared)

- Danger/success contrast ratios state no background surface.
- List reordering has no event (`list.moved` absent) — deliberate or
  gap unstated.
- 72h rest blocks inside segments whose hour gates are unchanged;
  working-hour sizing asserted, not itemised.
- All external P0 (registration/OTP, live form fields+limit,
  eligibility/payment/KYC, anti-collision status, C30 link re-verify,
  blind re-judge, push authorisation) untouched. C29 still fails.
