# Clone Hackathon 2026-27 — Round 1 Proposal

Idea title: Offline-First Task Board — Clean-Room Clone Blueprint
Flagship reference software: PLANKA (self-hosted Kanban board) — https://github.com/plankanban/planka

## Builder
- GitHub: https://github.com/PandiChang
- Public work (status labelled honestly, links re-verified live 2026-12-28):
  hosted demo https://pandichang.github.io/meterkey-fiber/ (static interface
  demo) · https://github.com/PandiChang/poolbirth
  (public prototype repo with tests) ·
  https://github.com/PandiChang/briefscout (public repo, web-research agent
  with offline tests and 16/16 real-model comparison runs on 2026-12-25).
- Squad: solo (1 human builder), AI-assisted with full disclosure below.
- Declared gap: no shipped drag-and-drop/persistence app is claimed;
  nearest evidence is the static demo plus tested prototype/agent repos
  above. Mitigation is structural, not rhetorical: hardest workflow
  end-to-end first (hours 6-30 gate), persistence/keyboard parity on the
  never-cut list, and the hour 50-62 fidelity/demo block only starts
  after a reload-replay demonstration exists.

## Reference product decomposition (Round 1 proof, not the sealed finale target)
I decompose an offline-first task board (lists, cards, drag/keyboard reorder, filters,
detail drawer) because it concentrates the hardest clone problems in one surface:
dense layout geometry, immediate local state updates, persistence, and keyboard workflows.
Cards carry a deliberately small field set — title, labels, due date (date-only,
never timezone-shifted), archived flag — and filters match on text and label;
anything richer is out of scope.
Scope is deliberately single-device and single-user: no accounts, no server sync,
no real-time collaboration — those are non-goals, so "offline" means the board
keeps working and keeps its data with no network at all, not that it syncs later.
The method (parity checklist → component tree → event model → edge-state matrix)
is product-agnostic: the method transfers to the sealed finale target, while
the checklist content is rebuilt from that target at kickoff.
Reference surface: the PLANKA Kanban board (projects, boards, lists,
cards, card detail) observed as a user sees it. This is a clean-room
re-implementation: no PLANKA code, copy, or assets are reused — layout
and behaviour are re-derived into the parity checklist below and rebuilt
with original components and seed data. Scope is deliberately
single-device and single-user offline-first: no accounts, no server
sync, no real-time collaboration. At kickoff the same decomposition is
re-run against the sealed finale target as a user sees it. If that target is a different class
(media player, canvas editor, realtime tool), the transfer is explicit:
the parity checklist is re-derived screen by screen, the component tree
becomes viewport/layer/timeline or presence/room surfaces, the event log
becomes a command log keeping the same idempotent-replay and undo rules,
and the hardest workflow is re-picked (seek/buffer, transform/undo,
reconnect/replay) before any polish; server-side realtime stays a declared
non-goal, simulated locally if the target needs the feel of it. The surface mapping
judges can score against any real kanban-style board, without reproducing
any brand's copy or assets, is: sidebar = workspace/board navigation,
header = board title plus search and label filters, columns = workflow
stages, cards = work items, card drawer = item detail editor, archived
entry = completed/hidden items view; every specimen value below is
original and re-observed from the sealed target at kickoff.

### Component tree
AppShell → Sidebar / BoardHeader / BoardCanvas → ListColumn → CardItem,
CardDetailDrawer, CommandPalette (stretch goal — first on the cut list),
ToastStack, Empty/Error/Loading states.
Each state surface has defined behaviour, not just a placeholder: empty board
offers first-list creation, a filter with zero matches keeps the filter visible
with a one-click clear, loading shows a skeleton board while the event log
folds (never a blank page), and a persistence error keeps the in-memory board
editable and offers JSON export instead of blocking the UI. Exported JSON is
schema-validated and size-capped on import; import merge semantics are
defined in the state model below, and a bad import changes nothing.

### Worked visual specimen (one screen, original values)
To prove the fidelity method rather than only naming it, one screen is
already decomposed with concrete tokens. These are my own specimen values
for the PLANKA board surface — at kickoff each value is re-observed from the
sealed target and replaced, never copied from PLANKA. BoardCanvas at
1440px: sidebar 240px, header 48px, board padding 16px, list column 272px
with 12px gaps, column padding 12px, card padding 8px/12px, card gap 8px.
Tokens: spacing scale 4/8/12/16/24px; type 20px/28px semibold board title,
14px/20px card title, 12px/16px metadata; colour ink `#1B2430` on card
`#FFFFFF` (contrast 15.65:1) and on board `#F6F7F9` (14.60:1), muted
`#475569` on white (7.58:1) and on board (7.07:1), accent `#1D4ED8`
as white text on an accent fill (6.70:1); danger `#B42318` and success
`#067647` are each measured on both approved surfaces — danger text on
white card 6.57:1 and on board `#F6F7F9` 6.13:1, success text on white
5.69:1 and on board 5.31:1 — and as filled badges/buttons they carry
white text at the same 6.57:1 / 5.69:1, so every stated ratio names its
surface and both surfaces clear the 4.5:1 text floor; danger/success
text is never placed on a tinted or coloured fill (label chips included)
without re-measuring that pair first, and colour stays a redundant
signal beside icon/text, never the only one. State tokens close the
remaining surfaces: label chips carry ink text (never hue-coloured text)
on light tints `#DBEAFE` 12.83:1, `#DCFCE7` 14.25:1, `#FEF3C7` 14.06:1,
`#FFE4E6` 13.04:1, each with an 8px colour dot plus the label name, so
hue is redundant; an overdue due badge is white text on danger fill
`#B42318` (6.57:1) with a clock icon and the word Overdue, due-soon is
white on `#B54708` (5.43:1) with its date text, and a plain due badge is
muted `#475569` on white (7.58:1); disabled controls use muted text on
`#EAECF0` (6.41:1, still above the 4.5:1 floor rather than relying on
the disabled exemption), `cursor: not-allowed`, and `aria-disabled`
with the reason in adjacent text, never opacity alone; the focus ring
is `:focus-visible` only, a 2px white inner outline plus 2px accent
`#1D4ED8` outer ring at 2px offset — accent measures 6.70:1 against
white card and 6.25:1 against board `#F6F7F9`, above the 3:1 indicator
floor on both, and the white inner line keeps it visible on accent or
danger fills; outlines are never removed without this replacement.
Radius 8px cards,
12px columns, 6px controls; shadow `0 1px 2px rgb(27 36 48 / 0.12)` at
rest, `0 8px 24px rgb(27 36 48 / 0.18)` while dragging. Screen breakdown:
sidebar (board switcher, archived entry) → header (title, filter input,
label filter chips) → columns (list title, card stack, add-card row) →
card (label chips, title, due badge, archived state) → detail drawer
(title, labels, due date, archive action). Every other screen gets the
same treatment in the parity checklist before workflows are built.

Scored parity checklist — Round 1 specimen rows already filled (finale
rows re-observed at kickoff, same columns; status is honest: defined
here, not yet built):

| Surface | Specimen value | Pass criterion | R1 status |
|---|---|---|---|
| Sidebar | 240px, board switcher + archived entry | width ±2px at 1440px, archived reachable in 1 click | defined |
| Header | 48px, title + search + label chips | filter stays visible on zero matches | defined |
| Column | 272px, 12px gap, add-card row | horizontal scroll, no column shrink | defined |
| Card | padding 8/12px, radius 8px, gap 8px | title/labels/due readable, 44px touch target | defined |
| Label chip | ink on 4 tints, 12.83-14.25:1, 8px dot + name | hue never the only signal | defined |
| Due badge | overdue white/#B42318 6.57:1 + icon + word | date-only, never timezone-shifted | defined |
| Drawer | modal, focus trap, Esc returns focus | focus never lands on document body | defined |
| Empty/error | first-list prompt; export on persist error | board stays editable, no silent loss | defined |
| Focus/disabled | dual ring 6.70/6.25:1; disabled 6.41:1 + reason | outline never removed without replacement | defined |

Each finale row is scored pass/fail against its criterion before the
hour-50 fidelity block; a row without a measurable criterion is not
counted as done.

### State model — event-sourced, not snapshot-only
Every mutation is a typed event from a closed catalogue — `board.created`,
`board.renamed`; `list.created`, `list.renamed`, `list.moved`,
`list.archived`, `list.restored`; `card.created`, `card.renamed`, `card.moved`,
`card.labels.set`, `card.due.set`, `card.archived`, `card.restored` —
appended to a local log; UI state is a pure fold over events. Catalogue
semantics are closed too: `board.created` is the first event and seeds the
board title; list order is anchor-based at board level exactly as card
order is inside a list — `list.created` and `list.moved` record the
neighbour list id they land before/after (null anchor means board end),
never a raw column index, so a concurrently archived neighbour cannot
shift the intent: archived lists keep their slot in the folded sequence
and are only filtered out of the visible projection, which is also why
`list.restored` returns a list to its original slot rather than the end,
and undoing a `list.moved` is a compensating `list.moved` carrying the
prior anchor; board-level fractional rank keys materialise that order
under the same anchor-wins, fold-rebalance rule as cards below.
`card.created` carries its target list plus anchor neighbour
(same anchor rule as `card.moved`); `card.due.set` with a null date clears
the due date; labels are replaced as a whole set by `card.labels.set` (so
field-level last-writer-wins has one field to resolve), archiving a list hides it and
its cards without archiving the cards, restoring returns both, and filters
are view state, never events — archived cards and cards in archived lists
are excluded from board and filter-match counts alike. Each event carries a schema version, a unique id, an actor id (one per
tab instance, generated once and kept in sessionStorage so a reload of the
same tab keeps its actor while a new tab gets a new one; the per-actor
sequence resumes at one past that actor's highest sequence in the log), a
per-actor monotonic sequence number, and a Lamport clock. The clock rule is
fixed: a local append increments the clock first and stamps the event with
it; on receiving merged or imported events the clock advances to
max(local, highest received) so the next local event stamps above everything
seen, while received events keep their original stamps. Wall-clock
timestamps are display metadata only, never ordering keys, so clock
skew cannot reorder history. Applying an event twice is a no-op (idempotent),
so replay after a crash or a duplicate multi-tab delivery is safe, and two
tabs merge deterministically by (Lamport clock, actor id, event id). Moves are
anchor-based (`card.moved` records the target list plus the neighbour card id
it lands before/after), never raw indexes — indexes break under active
filters, anchors do not; if the anchor card was archived concurrently, the
card lands after the nearest surviving neighbour, or at the list end if none
survives. Ordering inside a list uses fractional rank keys so a move rewrites
one card, not the whole list; if keys ever grow too long they are
rebalanced deterministically inside the fold from the anchors — a derived
materialisation, never an extra event type outside the closed catalogue. The two mechanisms have one precedence rule: the anchor records user
intent and wins on any conflict; the rank key is only its materialisation
in the fold and is regenerated from the anchor, never the reverse. Undo
appends a compensating event rather than truncating the log, so
audit history survives, and the compensation type is fixed per original
type in the closed catalogue, never invented at build time:
`card.created` compensates as `card.archived`, `list.created` as
`list.archived`, `*.archived` as `*.restored`, `*.restored` as
`*.archived`, and every field/move type (`board.renamed`, `list.renamed`,
`list.moved`, `card.renamed`, `card.moved`, `card.labels.set`,
`card.due.set`) compensates as the same type carrying the prior field
value (or prior anchor) captured when the original event was applied;
`board.created` seeds the board and is never undoable. Redo appends the
inverse compensation as a fresh event with a new id — redoing an undone
`card.created` appends `card.restored`, not a second `card.created` —
never a replay of the same event id, which idempotent apply
would correctly no-op — and any new mutation
clears the redo stack, matching user expectation. Undo/redo stacks are
in-memory per tab and deliberately do not survive reload (the log does),
so a reload cannot resurrect stale compensations. Undo is scoped to the
actor's own events — a tab cannot undo another tab's edit; if a compensating
event targets state another tab has since superseded, it folds as a no-op
with a visible toast instead of resurrecting stale values. A folded snapshot is cached
every 500 events purely as a load-time optimisation; the log stays the source
of truth; the snapshot checksum is SHA-256 over the canonical JSON
(sorted keys) of schema version, event count, last event id and folded
state, stored beside the snapshot, and a snapshot whose version or
checksum mismatches is discarded and refolded. Unknown future event types are skipped with a visible warning,
never a crash. Import is merge-only, never replace: the export header and
`board.created` carry the board id, and the whole file (schema, size cap,
board id) is validated before any event is appended, so a rejected import
is atomic and changes nothing. Into an empty log the file is adopted
as-is; into a log with the same board id, events merge by event id —
already-present ids are idempotent no-ops, new events keep their original
id, actor, sequence and Lamport clock and fold in the same deterministic
order as multi-tab merge, and the existing log is never truncated, so
import cannot silently destroy local history. A file whose board id
differs from a non-empty log is rejected unchanged with the reason shown;
replacing a board is an explicit user action (export, then start an empty
board), never an import side effect. Imported events belong to their
original actors, so they are not undoable in this tab; import clears the
redo stack, invalidates the cached snapshot for a refold, and reports how
many events were added versus skipped as duplicates. This makes edge cases testable as event sequences instead of
DOM scripts.

### Hardest workflow + edge-case tests
Drag-and-drop reorder while a filter is active, interrupted mid-drag (pointer
cancel, reload, or tab switch — a local-first board has no network dependency
to lose, so the real hazards are interruption and persistence, not connectivity).
Tests: (1) anchor mapping under filtered views — a card dropped between two
visible cards lands between them in the full order, hidden cards undisturbed;
(2) event replay after simulated crash, including a torn last write and a
corrupt snapshot; (3) keyboard-only reorder parity with pointer drag for cards and lists
(grab card, arrow keys move it; grab list by its header handle, Left/Right
move it; Enter drops, Esc cancels), focus retained on the moved card or list
handle, and each keyboard move announced via aria-live as item name plus
"position N of M" (cards also name the destination list); pointer drag
announces once on drop, never per hover, so the live region cannot spam.
Drag auto-scroll is defined, not left to the library: while dragging, a
pointer within 48px of a scroll container's edge (board horizontally, list
vertically) scrolls that container toward the edge at 240-960px/s scaled by
proximity, stopping when the pointer leaves the zone, drops, or cancels; the
anchor is computed from the final drop point after scrolling, and a keyboard
move scrolls the moved item into view (nearest block/inline). The same test
covers the detail drawer's focus trap (below): Tab/Shift+Tab cycle inside
only, Esc closes, focus returns to the invoking card; (4) empty-list / 500-card stress
rendering against a 60fps drag target (≤16.7ms per frame on a mid-range
laptop; measured, reported honestly if missed), with list virtualisation
only if profiling demands it (virtualisation fights drag
geometry, so it is a measured decision, not a default); (5) 390px breakpoint
collapse; (6) undo/redo across archive and move, including a
`list.moved` undone to its prior anchor and a list archived, its
neighbours reordered around the gap, then restored to its original
folded slot; (7) two tabs editing at once —
events merge deterministically by (Lamport clock, actor id, event id), last
writer wins per field, no lost cards, archived-anchor fallback covered;
(8) hostile card titles (markup, 500-char titles, emoji, RTL text) render as
inert text, truncated visually, never as HTML; (9) import semantics — an oversized or schema-invalid JSON import changes
nothing and reports why; a valid same-board import merges by event id
(duplicates no-op, local-only events survive, added/duplicate counts
reported); a different-board file into a non-empty log is rejected
unchanged; the same file into an empty log is adopted whole;
(10) persistence failure mid-write keeps the in-memory board editable and
exports the full log as JSON; (11) IndexedDB unavailable (private mode)
boots into memory mode with the export prompt visible, no silent data loss.
Carrier and pass criteria: event-fold, merge, undo, and import tests run
in Vitest as pure event-sequence assertions (folded state equals the
expected board, byte-for-byte on ids and order); drag, keyboard, 390px,
and hostile-title tests run in Playwright against the built app (asserted
DOM order, focus element, aria-live text, and board/list scroll positions
for the auto-scroll sub-case). The 60fps target is measured
on a 4-core/16GB laptop in Chrome via a performance trace, median of five
500-card drags; if the median frame exceeds 16.7ms, the remediation ladder
is drop drag shadow/blur first, then virtualise columns, then re-measure —
the number and the ladder step taken are reported either way.

### Stack, responsiveness, accessibility
React + TypeScript, self-written CSS grid, IndexedDB as the event-log store
(localStorage only for small UI preferences; if IndexedDB is unavailable —
private mode, quota — the board runs in memory with a persistent export
prompt rather than failing silently). Layout: 1440px shows sidebar + multi-
column board with horizontal list scroll; between 768px and 1439px the
sidebar collapses to a 56px icon rail and columns narrow to 240px, so the
mid-range is defined behaviour, not an accident; at 390px the sidebar
collapses to a
top bar, lists become a single snap-scrolling column, and the detail drawer
becomes a full-screen sheet. On touch, drag starts only from a long-press
(300ms) or the card's drag handle, so ordinary swipes keep scrolling the
snap column instead of fighting it. Touch targets ≥44px, visible focus rings,
`prefers-reduced-motion` disables drag animation, and colour is never the only
signal for card state. Accessibility acceptance is checked, not asserted:
text contrast ≥4.5:1 and large-text/focus indicators ≥3:1 (specimen values
above already clear both), a keyboard-only script completes create → move →
archive with focus visible throughout, and one screen-reader pass
(NVDA or VoiceOver) verifies card and list position announcements beyond the
aria-live move message. The detail drawer is modal while open (including the
390px full-screen sheet): opening moves focus to its close button,
Tab/Shift+Tab cycle within the drawer only with the board behind it inert,
Esc closes it, and focus returns to the invoking card — or to that card's
list heading if the card was archived while the drawer was open, never to
the document body. Motion is tokenised too: 120ms ease-out for hover
and drawer entry, 180ms ease-out for card settle after drop, drag ghost at
the lifted shadow above; reduced-motion turns all three off. Original components only; icons from a permissively
licensed open-source set with attribution kept in the repo. No scraped
bundles, DOM dumps, copied copy, or hotlinked assets — clean-room throughout:
layout and behaviour are observed from the reference as a user would see them,
then re-implemented from the parity checklist, with original seed data.

### 72-hour finale plan (with cut list and buffer)
The 72 hours are elapsed time for one builder, itemised as 50 working
hours + 22 rest hours, not 72 awake hours; working hours include meals
and short breaks, rest blocks are off/sleep, and no segment borrows from
a rest block or from packaging to recover scope — an overrun eats the
cut list below instead. Hour 0-6 (6 working, 0 rest): parity checklist
3h, component tree + design tokens 2h, repo/deploy skeleton + disclosure
log 1h; gate: checklist scored item-by-item so "done" is measurable,
not vibes (6 cumulative working hours). Hour 6-30 (18 working, 6 rest at
hours 14-20): layout geometry 6h, drag/keyboard core 6h, list/card CRUD,
drawer and filters 4h, hardest-workflow integration 2h; gate at hour 30:
the single hardest workflow works end-to-end before any polish (24
cumulative working hours), or the cut list starts immediately. Hour
30-50 (14 working, 6 rest at hours 30-36): event log, persistence and
import 5h, undo/redo and two-tab merge 4h, edge-state matrix and the 11
edge tests 3h, responsive/accessibility pass 2h (38 cumulative working
hours); this segment's cut trigger is pre-declared, not improvised: at
elapsed hour 44 (8 working hours into the segment after the 30-36 rest),
if the two-tab merge tests are not green, two-tab merge is cut at once —
ahead of its place in the general cut list — and its remaining time goes
to the edge tests and accessibility pass, while the single-tab event
log, idempotent replay, and undo are never cut; if instead the event
log/persistence/import block is not done by hour 44, merge is cut the
same way and no new surface starts until persistence is green. Hour 50-62 (8 working, 4 rest at hours 50-54): fidelity pass
against the checklist 4h, demo recording 2h, disclosure/README/footer 1h,
clean-profile deployment verification 1h (46 cumulative working hours).
Hour 62-72 (4 working, 6 rest): submission packaging and final
verification 4h at hours 62-66, then rest; nothing new starts here, and
packaging finishing early only lengthens rest, never scope (50 working
hours total). Cut
list if behind, in order: command palette, toasts beyond
errors, two-tab merge (the single-tab event log, idempotent replay, and
undo stay — merge is depth, not the core), extra breakpoints between 1440px
and 390px. Never cut: persistence,
keyboard parity, empty/error states, disclosure. Deployment is decided now,
not at kickoff: GitHub Pages primary (the hosted demo above already runs
there), Cloudflare Pages as fallback if Pages deployment fails; either way
the demo is verified from a clean browser profile
before the deadline, not assumed.

### Rubric alignment
Architectural clarity: component tree + event model above. Visual fidelity:
design-token pass (spacing, type scale, colour, radius, shadow) extracted by
observation before workflows, then checked screen-by-screen against the parity
checklist. Workflow depth: persistence + undo/redo + crash replay + multi-tab
merge. Motion/feel: drag ghost with drop indicator, keyboard parity, reduced-
motion respect. Clean-room: original code and seed data, commit history from
kickoff, build labelled as a Clone Hackathon entry in the UI footer and README,
no reference branding, logos, or copy reproduced.

### AI disclosure
AI coding assistants are used for scaffolding, tests, and schema types —
for this Round 1 draft, Muse (Meta's AI assistant) for drafting,
review, and consistency fixes, named here so judges need not open the
repo to see it; the
builder reviews every diff before it lands, and the disclosure log below is
the verifiable record of what each tool produced. `AI-DISCLOSURE-LOG.md`
in the repo records tool names and what each was used for; it was created on
2026-12-28, so Round 1 entries are marked retrospective, and finale entries
will be added as work happens.

---
中文对照：参赛者为单人（1 名真人），AI 辅助并全披露；公开作品三条链接
2026-12-28 已复验可达且状态如实标注（托管演示／可运行原型／公开仓，
含 2026-12-25 真模型 16/16 对照跑）。Round 1 以离线优先任务看板为参考拆解（非决赛密封
目标）：卡片字段刻意做小（标题、标签、截止日（仅日期、永不做时区偏移）、
归档标记），筛选按文本与
标签匹配，更丰富的功能不在范围内。范围明确为单机单人、无账号无服务器同步
无实时协作，「离线」指无网也能用且数据不丢；方法（对等清单→组件树→事件
模型→边缘状态矩阵）与具体产品无关，可迁移到决赛密封目标，清单内容开赛时
按该目标重建。组件树含侧栏/看板头/画布/列表列/卡片/详情抽屉/命令面板
（拉伸目标、砍单第一位）/提示栈及空/错/加载状态，且每种状态都有定义好的
行为（空看板引导建首列、筛选零结果保留筛选一键清除、加载时骨架屏而非
白页、持久化出错保持可编辑并提供 JSON 导出；导入做模式校验与大小上限，
坏导入不改任何数据）。状态模型为事件溯源：每次变更记为类型化事件（带模式
版本、唯一 id、每标签页一个 actor id、该 actor 的单调序号、Lamport 时钟；
墙钟时间戳只作展示、永不作排序键，时钟偏差不能重排历史；重复应用为无
操作，双标签按 Lamport+actor+事件 id 确定性合并），界面状态由事件折叠
得出；移动用锚点（目标列表+相邻卡 id）不用原始下标，避免筛选下错位，
锚点卡被并发归档时落到最近存活邻居之后、无存活邻居则落列尾；列内排序用
分数 rank 键，移动只改一张卡，键过长时在折叠内按锚点确定性再平衡、
属派生物化永不新增事件类型；撤销追加补偿事件不截断日志，保留审计，
重做追加新 id 的逆补偿事件、永不重放同一事件 id，任何新变更清空重做栈；每 500 个
事件缓存折叠快照仅为加载优化，版本/校验不符即丢弃重折；未知未来事件
跳过并可见警告、不崩溃。最难工作流为筛选激活时拖拽排序且中途被打断
（指针取消/刷新/切页）；边缘测试十一项（前八项为：筛选下锚点映射、崩溃重放（含撕裂
末写与损坏快照）、键盘排序与指针等价（抓卡、方向键移动、Enter 放下、
Esc 取消，焦点保留、aria-live 播报）、空列/500 卡压力渲染（60fps 拖拽目标、
每帧 ≤16.7ms、中端笔记本实测、达不到如实报告，虚拟化仅在性能实测要求时
上）、390px 折叠、归档与移动的撤销/重做、双标签页并发编辑合并（确定性
合并、字段级后写胜、不丢卡、含锚点被归档的回退）、恶意卡标题（标记语言/
500 字/表情/RTL）只作惰性文本渲染；新增三项见文末补段）。技术栈 React+TypeScript、自写 CSS 网格、
IndexedDB 存事件日志（localStorage 只存小偏好；IndexedDB 不可用时内存运行
加持续导出提示，不静默失败）；1440px 侧栏+多列横滚，390px 侧栏收为顶栏、
列表单列吸附滚动、抽屉变全屏页；触控目标 ≥44px、焦点环可见、尊重
prefers-reduced-motion、颜色不作唯一状态信号；图标用宽松许可开源集并在仓内
保留署名；clean-room：以用户视角观察布局行为后按对等清单重写，种子数据
原创，不抓包、不抄 DOM、不抄文案、不热链素材。决赛 72 小时计划带关口与
砍单清单（流逝 72 小时逐项拆工时 50+休息 22，逐段子项与休息块位置见
文末 00:09 补段，此处不另立口径）：0-6 对等清单（逐项打分）+组件树+
设计令牌；6-30 布局几何+核心流程（最难工作流先端到端跑通）；30-50
状态深度+持久化+快捷键+边缘状态矩阵；50-62 对清单保真打磨+演示录制+
披露；62-66 打包终验后休息，不开新活。落后时依次砍：命令面板、错误外提示、双标签合并、1440
与 390 之间的额外断点；永不砍持久化、键盘等价、空/错状态、披露。部署
现定 GitHub Pages 主选、Cloudflare Pages 备选，截止前用干净浏览器配置
实测演示。评分对齐：架构清晰（组件树+
事件模型）、视觉保真（观察提取设计令牌后逐屏对清单核）、工作流深度
（持久化+撤销/重做+崩溃重放+多标签合并）、动效手感（拖拽影子+落点指示+
键盘等价+减少动效尊重）、clean-room（原创代码与种子数据、开赛起提交历史、
界面页脚与 README 标注 Clone Hackathon 参赛、不复制对方品牌标志文案）。
AI 披露：AI 助手用于脚手架、测试、模式类型，参赛者逐 diff 审阅后才落地，
披露日志为可核记录；仓内 `AI-DISCLOSURE-LOG.md` 记工具名与用途，
2026-12-28 建立、Round 1 条目标事后补记，决赛条目随做随记。
2026-12-29 号主批准指名补段（与英文正文对应）：参考表面为 PLANKA 看板
（项目/看板/列表/卡片/卡详情），以用户视角观察；clean-room 重写，
不复用其代码文案素材，布局行为重导出对等清单后用原创组件与种子数据
重建；范围为单机单人离线优先，无账号无服务器同步无实时协作。
开赛按密封目标以用户视角重跑拆解；异类目标
（媒体/画布/实时）迁移预案：清单逐屏重建、组件树转为视口/图层/时间线或
在场/房间面、事件日志转命令日志保留幂等重放与撤销、最难工作流重选
（寻轨/缓冲、变换/撤销、重连/重放），服务器实时仍为明示非目标、需要手感
时本地模拟。已做视觉样例屏（原创值，开赛逐值按密封目标重观察替换、非抄
品牌）：1440px 侧栏 240px、页眉 48px、看板内距 16px、列宽 272px 列距 12px、
列内距 12px、卡内距 8/12px、卡距 8px；间距阶 4/8/12/16/24px；字阶标题
20/28px 半粗、卡题 14/20px、元数据 12/16px；墨色 `#1B2430` 对白卡对比
15.65:1、对看板底 `#F6F7F9` 14.60:1，弱化色 `#475569` 对白 7.58:1，强调
`#1D4ED8` 配白字 6.70:1，危险 `#B42318` 6.57:1，成功 `#067647` 5.69:1；
圆角卡 8px/列 12px/控件 6px；阴影静止 `0 1px 2px rgb(27 36 48 / 0.12)`、
拖拽 `0 8px 24px rgb(27 36 48 / 0.18)`；逐屏拆解为侧栏（看板切换、归档
入口）→页眉（标题、筛选输入、标签筛选片）→列（列题、卡堆、加卡行）→卡
（标签片、标题、截止徽标、归档态）→详情抽屉（标题、标签、截止日、归档
动作）。事件目录闭合：`board.created/renamed`、`list.created/renamed/moved/
archived/restored`、`card.created/renamed/moved/labels.set/due.set/
archived/restored`；
标签整集替换、归档列隐藏其卡但不归档卡本身、恢复一并返回、筛选为视图
状态非事件且归档卡与归档列内卡不计入看板与筛选匹配数。锚点与 rank 键
优先级：锚点记用户意图冲突时为准，rank 键只是折叠物化、由锚点再生；
撤销只限本 actor 事件、不能撤他标签页编辑，补偿事件目标已被他页取代时
折叠为无操作加可见提示。边缘测试扩至 11 项，新增导入校验（超限/模式非法
零改动并报因）、持久化中途失败保可编辑并导出全日志 JSON、IndexedDB
不可用内存模式加导出提示；载体与判据：折叠/合并/撤销/导入用 Vitest 纯
事件序列断言（折叠态与预期看板 id 与顺序逐字节一致），拖拽/键盘/390px/
恶意标题用 Playwright 断言 DOM 顺序、焦点元素、aria-live 文本；60fps 在
4 核/16GB 笔记本 Chrome 性能轨迹测、500 卡拖拽五次取中位，超 16.7ms
补救梯：先去拖拽阴影/模糊、再列虚拟化、再复测，数字与所用梯级都报告。
响应式中段 768–1439px 侧栏收 56px 图标轨、列窄至 240px；触摸拖拽只由
长按 300ms 或拖拽把手触发、普通滑动保持吸附滚动不打架。无障碍验收：
文本对比 ≥4.5:1、大字/焦点指示 ≥3:1、键盘全流程脚本完成建卡→移动→归档
且焦点全程可见、一次读屏（NVDA 或 VoiceOver）核位置播报。动效令牌：
悬停/抽屉入场 120ms ease-out、落卡稳定 180ms ease-out、拖拽影子用抬升
阴影，减少动效三者全关。72 小时为单人流逝时间，30-50 与 50-62 段内各
排 6 小时休息、范围按剩余工时定；砍单序：命令面板、错误外提示、双标签
合并（单标签事件日志/幂等重放/撤销保留，合并是深度非核心）、1440 与
390 之间额外断点。部署现定：GitHub Pages 主选（上方托管演示已在其上）、
Cloudflare Pages 备选，干净浏览器配置实测不变。Builder 强宣称已降：
meterkey 为静态界面演示、poolbirth 为含测试的公开原型仓，不再宣称一条
命令本地演示/真实样本数据。

2026-12-28 22:10 红队实修补段（与英文正文对应）：事件目录闭合自洽修正——目录补 `board.created`（首事件、种子看板标题）；`card.created` 带目标列加锚点邻居；`card.due.set` 日期为 null 即清除截止日；rank 键过长时在折叠内按锚点确定性再平衡，属派生物化、永不新增目录外事件类型（旧稿「rebalance event」与闭合目录自相矛盾，已删）；撤销补偿事件携带其恢复的先前字段值/先前锚点（原事件应用时捕获）；重做追加新 id 的新事件重应用原载荷，永不重放同一事件 id（幂等应用会正确地将其 no-op，旧稿 redo 说法自相矛盾，已改）。

2026-12-28 22:57 导入语义补段（与英文正文对应）：导入只合并、永不替换——
导出头与 `board.created` 带 board id，整份文件（模式/大小上限/board id）
先校验完才追加任何事件，被拒导入原子化零改动；空日志整份采纳；同 board
id 按事件 id 合并（已有 id 幂等无操作、新事件保留原 id/actor/序号/Lamport
并按双标签同一确定性序折叠、既有日志永不截断，导入不能静默毁本地历史）；
不同 board id 导入非空日志直接拒绝零改动并报因，换看板是用户显式动作
（先导出再开空看板）、永不作导入副作用。导入事件属原 actor、本标签页不可
撤销；导入清重做栈、作废快照重折，并报新增/重复跳过数。边缘测试第 9 项
同步扩为四子例（无效零改动/同板合并去重保本地独有事件/异板拒入非空/
异板入空日志整份采纳），仍为 11 项。

2026-12-28 23:07 列重排补段（与英文正文对应）：闭合事件目录补
`list.moved`——此前列可建/改名/归档/恢复却不能重排，是故意不支持还是
缺口未声明（22:10 红队遗留）。列序与列内卡序同规则、看板级锚点化：
`list.created` 与 `list.moved` 记录落点相邻列 id（落其前/其后，锚点为
null 即看板末尾），永不用原始列下标，并发归档相邻列不能挪走用户意图；
归档列保留其在折叠序列中的位置、只从可见投影中滤除，故
`list.restored` 回到原位而非末尾，撤销 `list.moved` 为携带先前锚点的
补偿 `list.moved`；看板级分数 rank 键按与卡相同的锚点为准、折叠内
再平衡规则物化该顺序。边缘测试第 6 项同步扩子例（list.moved 撤销回
先前锚点；列归档后邻居绕空位重排、恢复回原折叠位），仍为 11 项。

2026-12-28 23:57 对比度背景面补段（与英文正文对应）：危险色
`#B42318` 与成功色 `#067647` 此前只报对比度数字、未写背景面
（22:10 红队遗留），现逐面定清——危险色文字对白卡 `#FFFFFF`
6.57:1、对看板底 `#F6F7F9` 6.13:1；成功色文字对白卡 5.69:1、
对看板底 5.31:1；两者作填充徽标/按钮时配白字，分别为 6.57:1 与
5.69:1。每个数字都指明背景面，两个批准面（白卡、看板底）都过
4.5:1 文本底线；弱化色 `#475569` 同步补看板底 7.07:1（对白
7.58:1 不变），强调色明示为白字压 `#1D4ED8` 填充 6.70:1。
危险/成功色文字永不放在染色或彩色填充上（含标签片），除非先对
该配对重新实测；颜色始终是图标/文字旁的冗余信号、永不作唯一信号。

2026-12-29 00:09 72 小时工时逐项补段（与英文正文对应，取代此前「两段
6 小时休息」口径）：72 小时为单人流逝时间，逐项拆为工时 50 小时 +
休息 22 小时，非 72 小时清醒工时；工时含吃饭与短休，休息块为离线/
睡眠，任何一段超支只吃砍单清单、永不借休息块与打包时间补范围。
0-6（工时 6、休息 0）：对等清单 3 小时、组件树+设计令牌 2 小时、
仓/部署骨架+披露日志 1 小时，关口为清单逐项打分（累计工时 6）。
6-30（工时 18、休息 6 小时置于 14-20）：布局几何 6、拖拽/键盘核心
6、列/卡增删改+抽屉+筛选 4、最难工作流集成 2；30 小时关口（累计
工时 24）最难工作流须端到端跑通，否则立即启动砍单。30-50（工时
14、休息 6 小时置于 30-36）：事件日志/持久化/导入 5、撤销重做/
双标签合并 4、边缘状态矩阵+11 项测试 3、响应式/无障碍 2（累计
38）。50-62（工时 8、休息 4 小时置于 50-54）：对清单保真 4、演示
录制 2、披露/README/页脚 1、干净配置部署实测 1（累计 46）。62-72
（工时 4、休息 6）：62-66 打包+终验 4 小时后休息，不开新活，打包
提前完成只延长休息、不扩范围（总工时 50）。各段子项合计与段工时
逐段闭合，段工时+休息合计 72。

2026-12-29 02:57 撤销补偿映射与时钟/校验定版补段（与英文正文对应，
盲审 P1-2/P1-3 实修）：撤销补偿类型按原类型在闭合目录内写死——
`card.created`→`card.archived`、`list.created`→`list.archived`、
`*.archived`→`*.restored`、`*.restored`→`*.archived`，字段/移动类
（`board.renamed`、`list.renamed`、`list.moved`、`card.renamed`、
`card.moved`、`card.labels.set`、`card.due.set`）以同类型携带原事件
应用时捕获的先前字段值/先前锚点补偿；`board.created` 为种子事件
永不撤销。重做追加新 id 的逆补偿（如撤销过的 `card.created` 重做为
`card.restored`、非第二次 `card.created`），永不重放同一事件 id；
撤销/重做栈为每标签页内存态、不跨重载存续（日志存续），重载不能
复活过期补偿。actor id 每标签页实例生成一次存 sessionStorage，同页
重载保持、新标签页新 actor，序号从日志中该 actor 最高序号+1 续。
Lamport 规则写死：本地追加先自增再盖戳；收到合并/导入事件时时钟
推进到 max(本地, 收到最高)，下个本地事件盖戳高于一切已见，收到事件
保留原戳。快照 checksum 为对（模式版本、事件数、末事件 id、折叠态）
规范 JSON（键排序）的 SHA-256、与快照并存，版本或校验不符即丢弃重折。

2026-12-29 04:06 状态令牌补段（与英文正文对应，盲审 P1-4 实修）：
标签片、逾期徽标、禁用态、焦点环此前无色值，现逐面定清——标签片
用墨色文字压浅色底（`#DBEAFE` 12.83:1、`#DCFCE7` 14.25:1、
`#FEF3C7` 14.06:1、`#FFE4E6` 13.04:1），永不用色相色文字，每片带
8px 色点加标签名，色相只是冗余信号；逾期徽标为白字压危险填充
`#B42318`（6.57:1）加时钟图标与「Overdue」字样，将到期为白字压
`#B54708`（5.43:1）加日期，普通到期为弱化色压白 7.58:1；禁用控件
为弱化色文字压 `#EAECF0`（6.41:1，仍过 4.5:1 底线、不靠禁用豁免）
加 not-allowed 光标、`aria-disabled` 与相邻原因文字，永不只靠透明度；
焦点环只在 `:focus-visible` 出现，2px 白色内描边加 2px 强调色
`#1D4ED8` 外环、偏移 2px，强调色对白卡 6.70:1、对看板底
`#F6F7F9` 6.25:1，都过 3:1 指示底线，白色内线保证在彩色填充上
也可见，描边永不无替代地移除。

2026-12-29 06:06 交互行为定义补段（与英文正文对应，盲审 P2-1 实修）：
拖拽自动滚动、列重排播报、抽屉焦点陷阱此前未定义，现逐项定清——
键盘重排对卡片与列同等（抓卡用方向键、抓列标题手柄用左右键，
Enter 放下、Esc 取消），焦点保留在被移卡片/列手柄上，每次键盘移动
经 aria-live 播报「名称 + 第 N / 共 M 位」（卡片另报目标列名）；
指针拖拽只在放下时播报一次、悬停不播，防播报刷屏。拖拽中指针进入
滚动容器边缘 48px 内（看板横向、列纵向），该容器按接近程度以
240–960px/s 向边缘滚动，指针离开边缘区、放下或取消即停，锚点按
滚动后的最终落点计算；键盘移动把被移项滚入可见区（nearest）。
详情抽屉打开期间为模态（390px 全屏 sheet 同）：打开时焦点移到关闭
按钮，Tab/Shift+Tab 只在抽屉内循环、背后看板 inert，Esc 关闭，
焦点回到触发卡片——卡片在抽屉打开期间被归档则回到其列标题，
永不落回 document body。边缘测试第 3 项扩此三子例，仍为 11 项，
Playwright 断言含 DOM 顺序、焦点元素、aria-live 文本与看板/列
滚动位置。
2026-12-29 08:07 补段（与英文正文对应）：表面对位明示——侧栏=工作区/
看板导航、页眉=看板标题加搜索与标签筛选、列=工作流阶段、卡=工作项、
抽屉=事项详情编辑、归档入口=已完成/隐藏事项视图，可对任何真实看板类
产品打分而不复制品牌文案素材，样例值原创、开赛按密封目标重观察。
30-50 段砍单触发预先写死：流逝 44 小时（休息后段内 8 工时）双标签
合并测试未绿即当场砍合并（提前于通用砍单序），余时转边缘测试与无障碍，
单标签事件日志/幂等重放/撤销永不砍；若事件日志/持久化/导入块 44 小时
未完，同样砍合并且持久化绿前不开新面。AI 披露正文列工具名：本 Round 1
稿用 Muse（Meta 的 AI 助手）起草、审阅与一致性实修，评委不点仓
也能看到，日志链接推仓后生效。
2026-12-29 09:07 补段（与英文正文对应，盲审 P1-6 与完整性扣分实修）：
Builder 明示缺口——不宣称已交付拖拽/持久化应用，最近证据为静态演示加
带测试的原型/agent 仓；缓解靠结构：最难工作流 6-30 小时关口先端到端、
持久化/键盘等价永不砍、50-62 保真演示段须在重载重放演示存在后才开。
对等清单补已打分实物行九行（侧栏/页眉/列/卡/标签片/到期徽标/抽屉/
空错状态/焦点禁用），每行含样例值、可量测通过判据与如实状态（已定义、
未建造），决赛逐行按判据打 pass/fail，无可量测判据的行不计完成。
