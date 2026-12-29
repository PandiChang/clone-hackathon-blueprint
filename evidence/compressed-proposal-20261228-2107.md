# Compressed fallback proposal (2026-12-28 21:07 CST, local only)

Purpose: C32 insurance. Full English proposal is 24,466 chars (2026-12-29 09:07 parity-rows/builder-gap fix; compressed body 14,262 chars); live form
character limit is still unverified. Usage rule once the limit is read
from the live form: limit >= 24,466 use ROUND1-PROPOSAL.md as-is;
14,262-24,465 use the compressed text below; below 14,262 cut in this
order: (a) specimen colour values keep ink/accent only, (b) rubric
alignment paragraph, (c) heterogeneous-target transfer sentence,
(d) motion tokens. Never cut: builder links, event catalogue, edge
tests, 72h cut list, AI disclosure. This file is a fallback draft,
not submitted, not a replacement until the live limit is known.

--- BEGIN COMPRESSED ENGLISH TEXT ---

## Builder
- GitHub: https://github.com/PandiChang
- Public work (status labelled honestly, links re-verified live
  2026-12-28): hosted demo https://pandichang.github.io/meterkey-fiber/
  (static interface demo) · https://github.com/PandiChang/poolbirth
  (public prototype repo with tests) ·
  https://github.com/PandiChang/briefscout (web-research agent,
  offline tests, 16/16 real-model comparison runs on 2026-12-25).
- Squad: solo (1 human builder), AI-assisted, full disclosure below.
- Declared gap: no shipped drag/persistence app claimed; nearest
  evidence is the static demo + tested repos above. Mitigation:
  hardest workflow first (hours 6-30 gate), persistence/keyboard
  never cut, fidelity/demo block only after reload-replay is shown.

## Reference decomposition (Round 1 proof, not the sealed finale target)
I decompose an offline-first task board (lists, cards, drag/keyboard
reorder, filters, detail drawer): dense layout geometry, immediate
local state, persistence and keyboard workflows in one surface. Cards
carry a small field set — title, labels, due date (date-only, never
timezone-shifted), archived flag; filters match text and label. Scope
is single-device, single-user: no accounts, sync or realtime
collaboration; "offline" means it keeps working and keeps its data
with no network. Reference surface: the PLANKA Kanban board (projects,
boards, lists, cards, card detail) observed as a user sees it; clean-room
re-implementation, no PLANKA code, copy, or assets reused.
The method (parity checklist → component tree → event model →
edge-state matrix) transfers; checklist content is rebuilt from the
actual target at kickoff. For another class (media, canvas, realtime)
the checklist is re-derived screen by screen, the tree becomes
viewport/layer/timeline or presence/room surfaces, the log becomes a
command log with the same replay/undo rules, hardest workflow
re-picked before polish; server realtime stays a non-goal, simulated
locally if needed. Surface mapping judges can score against any real
kanban-style board without reproducing brand copy/assets: sidebar =
workspace/board navigation, header = title plus search/label filters,
columns = workflow stages, cards = work items, drawer = item detail
editor, archived entry = completed/hidden items view; specimen values
original, re-observed from the sealed target at kickoff.

Component tree: AppShell → Sidebar / BoardHeader / BoardCanvas →
ListColumn → CardItem, CardDetailDrawer, CommandPalette (stretch,
first cut), ToastStack, Empty/Error/Loading — each with defined
behaviour: empty board offers first-list creation; zero-match filter
stays visible, one-click clear; loading shows a skeleton while the
log folds; persistence error keeps the board editable with JSON
export. Imports are schema-validated, size-capped, merge-only (below);
bad import changes nothing.

Worked visual specimen (original values, re-observed/replaced from
the sealed target at kickoff, never copied from a brand): 1440px —
sidebar 240px, header 48px, padding 16px, columns 272px/12px gaps,
card padding 8/12px; spacing 4/8/12/16/24px; type 20/28 semibold,
14/20 card, 12/16 metadata; ink `#1B2430` on white 15.65:1, on board
`#F6F7F9` 14.60:1, muted `#475569` on white 7.58:1 / board 7.07:1,
accent white-on-`#1D4ED8` 6.70:1, danger `#B42318` text on white
6.57:1 / board 6.13:1, success `#067647` on white 5.69:1 / board
5.31:1 (filled badges carry white text at 6.57:1 / 5.69:1; no
danger/success text on tinted fills without re-measuring; colour
never the only signal). State tokens: label chips = ink text on
tints `#DBEAFE` 12.83:1 / `#DCFCE7` 14.25:1 / `#FEF3C7` 14.06:1 /
`#FFE4E6` 13.04:1 + 8px dot + name (hue redundant, never hue text);
overdue badge white-on-`#B42318` 6.57:1 + clock icon + "Overdue",
due-soon white-on-`#B54708` 5.43:1 + date, plain due muted-on-white
7.58:1; disabled = muted on `#EAECF0` 6.41:1 (above 4.5:1, no reliance
on the exemption) + not-allowed cursor + `aria-disabled` + adjacent
reason, never opacity alone; focus ring `:focus-visible`, 2px white
inner + 2px accent `#1D4ED8` outer at 2px offset (6.70:1 on white,
6.25:1 on board, above the 3:1 floor; white inner line stays visible
on coloured fills; outline never removed without it); radius
8/12/6px; shadows `0 1px 2px rgb(27 36 48/.12)` rest,
`0 8px 24px rgb(27 36 48/.18)` dragging. Every screen gets the same
token breakdown before workflows are built.

Scored parity rows (specimen defined, not yet built; finale rows
re-observed, same columns): sidebar 240px/archived 1 click; header
48px/filter visible on zero matches; column 272px/no shrink; card
8/12px padding, 44px target; label chip ink-on-tint 12.83-14.25:1 +
dot + name; overdue badge 6.57:1 + icon + word, date-only; drawer
modal focus trap, Esc returns focus; empty/error keeps board editable
with export; focus dual ring 6.70/6.25:1, disabled 6.41:1 + reason.
Each row scored pass/fail on its criterion before hour-50 fidelity;
no measurable criterion = not counted done.

## State model — event-sourced
Every mutation is a typed event from a closed catalogue —
`board.created/renamed`; `list.created/renamed/moved/archived/restored`;
`card.created/renamed/moved/labels.set/due.set/archived/restored` —
appended to a local log; UI state is a pure fold. `board.created` seeds
the title first; list order is anchor-based at board level like card
order in a list — `list.created`/`list.moved` record the neighbour list
id landed before/after (null = board end), never a raw index; archived
lists keep their folded slot and are only filtered from the visible
projection, so `list.restored` returns to the original slot and undo is
a compensating `list.moved` with the prior anchor; board-level rank
keys materialise it under the same anchor-wins rule. `card.created`
carries target list + anchor neighbour;
`card.due.set` with null clears the date. Labels are replaced
as a whole set; archiving a list hides it and its cards without
archiving the cards; filters are view state, never events; archived
cards and cards in archived lists are excluded from board/filter
counts alike. Each event carries schema version, unique id, per-tab
actor id (sessionStorage-kept across same-tab reload, new tab = new
actor; sequence resumes past that actor's log maximum), per-actor
sequence and a Lamport clock (local append increments then stamps; on
merge/import the clock advances to max(local, highest received),
received events keep original stamps); wall-clock is display only,
never an ordering key.
Re-applying an event is a no-op (crash replay/duplicate delivery
safe); two tabs merge deterministically by (Lamport, actor, event
id), last writer wins per field. Moves are anchor-based (target list
+ neighbour card id), never raw indexes, which break under filters;
a concurrently archived anchor falls back to nearest surviving
neighbour or list end. Fractional rank keys materialise in-list order
(one card rewritten per move; long keys rebalanced deterministically
in the fold, never an extra event type); on
conflict the anchor (user intent) wins, rank key regenerated. Undo
appends a compensating event whose type is fixed per original type:
`card.created`→`card.archived`, `list.created`→`list.archived`,
`*.archived`→`*.restored`, `*.restored`→`*.archived`, field/move types
compensate as the same type carrying the prior value/anchor;
`board.created` is never undoable. Redo appends the inverse compensation
as a fresh event (new id; undone `card.created` redoes as
`card.restored`, not a second create) — never a same-id replay, which
idempotent apply would no-op — and a new mutation clears redo;
undo/redo stacks are in-memory per tab, not surviving reload; undo
covers only the actor's own events, a superseded compensation folds as
no-op with a toast. Snapshot cached every 500 events (load optimisation
only); checksum is SHA-256 over canonical JSON (sorted keys) of schema
version, event count, last event id and folded state;
version/checksum mismatch discards and refolds. Unknown future events are skipped with a warning. Import is merge-only,
never replace: export header and `board.created` carry the board id; the
whole file is validated before any append (rejection is atomic). Empty
log adopts the file as-is; same board id merges by event id (duplicates
no-op, original id/actor/sequence/Lamport kept, existing log never
truncated); a different board id into a non-empty log is rejected
unchanged with the reason — replacing a board is an explicit export-then-
start-empty action, never an import side effect. Imported events keep
their original actors (not undoable here); import clears redo, invalidates
the snapshot for refold, and reports added vs duplicate counts.

## Hardest workflow + edge tests
Drag reorder under an active filter, interrupted mid-drag (pointer
cancel, reload, tab switch — interruption and persistence are the
hazards, not connectivity). Tests: (1) anchor mapping under filters,
hidden cards undisturbed; (2) crash replay incl. torn last write and
corrupt snapshot; (3) keyboard parity for cards and lists (grab card, arrows; grab list by
header handle, Left/Right; Enter drops, Esc cancels), focus retained on
card/handle, each move announced via aria-live as name + "position N of M"
(cards also name destination list); pointer drag announces once on drop,
never per hover. Drag auto-scroll defined: pointer within 48px of a scroll
container edge (board horizontal, list vertical) scrolls it toward the edge
at 240-960px/s scaled by proximity, stops on leaving zone/drop/cancel,
anchor from final drop point; keyboard move scrolls item into view
(nearest). Same test covers drawer focus trap (below); (4) empty/500-card stress vs
60fps (≤16.7ms/frame), virtualisation only if profiling demands;
(5) 390px collapse; (6) undo/redo across archive and move, incl.
`list.moved` undone to its prior anchor and an archived list restored
to its original folded slot after neighbours reordered; (7) two
tabs merging deterministically, no lost cards, archived-anchor
fallback; (8) hostile titles (markup, 500 chars, emoji, RTL) render
as inert text; (9) import: oversized/invalid changes nothing and says why; valid
same-board merge dedups by event id and keeps local-only events;
different-board into non-empty log rejected unchanged; into empty log
adopted whole; (10) persistence failure mid-write stays editable, exports full
log JSON; (11) IndexedDB unavailable boots to memory mode with export
prompt, no silent loss. Carrier: fold/merge/undo/import in Vitest (folded ids/order
byte-equal); drag/keyboard/390px/hostile titles in Playwright (DOM
order, focus, aria-live, scroll positions). 60fps on a 4-core/16GB laptop, Chrome,
median of five 500-card drags; if missed: drop drag shadow/blur,
then virtualise columns, then re-measure — number and step reported.

## Stack, responsiveness, accessibility
React + TypeScript, hand-written CSS grid, IndexedDB log store
(localStorage only for small preferences; unavailable → memory mode
+ export prompt). 1440px: sidebar + multi-column scroll. 768–1439px:
56px icon rail, 240px columns. 390px: top bar, single snap column,
full-screen drawer; touch drag only from 300ms long-press/handle so
swipes scroll. Targets ≥44px, visible focus, reduced-motion disables
drag animation, colour never the only signal. Checked acceptance:
contrast ≥4.5:1 text, ≥3:1 large/focus (specimen clears both),
keyboard-only create → move → archive, one screen-reader pass
(NVDA/VoiceOver) over card/list announcements. Drawer is modal while open
(390px sheet too): focus to close button on open, Tab/Shift+Tab cycle
inside only, board behind inert, Esc closes, focus returns to invoking
card (or its list heading if archived while open, never body). Motion: 120ms hover/drawer, 180ms settle, lifted
shadow; reduced-motion off. Original components, licensed icons with
attribution; clean-room observation, original seed data, no scraped
bundles/DOM/copy/hotlinks.

## 72-hour finale plan
Elapsed time itemised as 50 working + 22 rest hours (working hours
include meals/short breaks; overruns eat the cut list, never rest or
packaging). 0–6 (6 working): checklist 3h, tree+tokens 2h, repo/deploy
skeleton+disclosure 1h; gate: checklist scored item-by-item. 6–30 (18
working, rest hours 14–20): layout 6h, drag/keyboard 6h, CRUD/drawer/
filters 4h, hardest-workflow integration 2h; gate at 30 (24 cumulative
working hours): hardest workflow end-to-end or cut list starts. 30–50
(14 working, rest 30–36): event log/persistence/import 5h, undo/merge
4h, edge matrix+11 tests 3h, responsive/a11y 2h; pre-declared trigger:
at elapsed hour 44, if two-tab merge tests are not green — or the
log/persistence/import block is not done — merge is cut at once (ahead
of the general cut list), remaining time to edge tests/a11y, no new
surface until persistence is green; single-tab log, replay and undo
are never cut. 50–62 (8 working,
rest 50–54): fidelity 4h, demo 2h, disclosure 1h, clean-profile deploy
check 1h. 62–72 (4 working, 6 rest): packaging+final verification
hours 62–66, then rest, nothing new; early packaging only lengthens
rest. Cut list in order: command palette, non-error toasts, two-tab
merge (single-tab log, replay, undo stay), extra breakpoints. Never
cut: persistence, keyboard parity, empty/error states, disclosure.
Deployment decided now: GitHub Pages primary (demo above runs there),
Cloudflare Pages fallback; verified from a clean browser profile
before the deadline.

## Rubric alignment
Architecture: tree + event model. Fidelity: observed token pass,
checked screen-by-screen. Depth: persistence, undo/redo, crash
replay, multi-tab merge. Motion: drag ghost + drop indicator,
keyboard parity, reduced-motion. Clean-room: original code/seed
data, commit history from kickoff, entry labelled in footer/README.

## AI disclosure
AI assistants are used for scaffolding, tests and schema types — for
this Round 1 draft, Muse (Meta's AI assistant) for drafting, review
and consistency fixes, named here so judges need not open the repo; the
builder reviews every diff before it lands. `AI-DISCLOSURE-LOG.md`
records tool names and uses; created 2026-12-28, so Round 1 entries
are marked retrospective, finale entries added as work happens.

--- END COMPRESSED ENGLISH TEXT ---

中文说明：本压缩稿保留全部评分项（链接/拆解与异类迁移/组件树/样例
令牌/事件目录闭合/11 项测试与载体判据/响应式中段与触摸拖拽/无障碍
验收/动效令牌/72h 休息与砍单序/部署主备/AI 披露），删的是展开论证
与重复表述。活表单字限未核前不替换正稿；字限落 14,262–24,465 用本
稿，低于 14,262 按文件头砍单序再删，禁超限硬交。
