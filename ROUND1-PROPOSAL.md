# Clone Hackathon 2026-27 — Round 1 Proposal

## Builder
- GitHub: https://github.com/PandiChang
- Public work (status labelled honestly, links verified live 2026-12-17):
  hosted demo https://pandichang.github.io/meterkey-fiber/ (static interface +
  one-command local demo) · https://github.com/PandiChang/poolbirth
  (working prototype with tests and live sample data) ·
  https://github.com/PandiChang/briefscout (public repo, mock-mode pipeline
  with offline tests; real-trace run still pending — not claimed as shipped).
- Squad: solo (1 human builder), AI-assisted with full disclosure below.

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

### Component tree
AppShell → Sidebar / BoardHeader / BoardCanvas → ListColumn → CardItem,
CardDetailDrawer, CommandPalette (stretch goal — first on the cut list),
ToastStack, Empty/Error/Loading states.
Each state surface has defined behaviour, not just a placeholder: empty board
offers first-list creation, a filter with zero matches keeps the filter visible
with a one-click clear, loading shows a skeleton board while the event log
folds (never a blank page), and a persistence error keeps the in-memory board
editable and offers JSON export instead of blocking the UI. Exported JSON is
schema-validated and size-capped on import; a bad import changes nothing.

### State model — event-sourced, not snapshot-only
Every mutation is a typed event (`card.created`, `card.moved`, `card.renamed`,
`list.archived`, …) appended to a local log; UI state is a pure fold over
events. Each event carries a schema version, a unique id, an actor id (one per
tab instance), a per-actor monotonic sequence number, and a Lamport clock;
wall-clock timestamps are display metadata only, never ordering keys, so clock
skew cannot reorder history. Applying an event twice is a no-op (idempotent),
so replay after a crash or a duplicate multi-tab delivery is safe, and two
tabs merge deterministically by (Lamport clock, actor id, event id). Moves are
anchor-based (`card.moved` records the target list plus the neighbour card id
it lands before/after), never raw indexes — indexes break under active
filters, anchors do not; if the anchor card was archived concurrently, the
card lands after the nearest surviving neighbour, or at the list end if none
survives. Ordering inside a list uses fractional rank keys so a move rewrites
one card, not the whole list, with a rebalance event if keys ever grow too
long. Undo appends a compensating event rather than truncating the log, so
audit history survives; redo replays the undone event, and any new mutation
clears the redo stack, matching user expectation. A folded snapshot is cached
every 500 events purely as a load-time optimisation; the log stays the source
of truth, and a snapshot whose version or checksum mismatches is discarded
and refolded. Unknown future event types are skipped with a visible warning,
never a crash. This makes edge cases testable as event sequences instead of
DOM scripts.

### Hardest workflow + edge-case tests
Drag-and-drop reorder while a filter is active, interrupted mid-drag (pointer
cancel, reload, or tab switch — a local-first board has no network dependency
to lose, so the real hazards are interruption and persistence, not connectivity).
Tests: (1) anchor mapping under filtered views — a card dropped between two
visible cards lands between them in the full order, hidden cards undisturbed;
(2) event replay after simulated crash, including a torn last write and a
corrupt snapshot; (3) keyboard-only reorder parity with pointer drag (grab card, arrow keys
move it, Enter drops, Esc cancels), with focus retained on the moved card and
position changes announced via aria-live; (4) empty-list / 500-card stress
rendering against a 60fps drag target (≤16.7ms per frame on a mid-range
laptop; measured, reported honestly if missed), with list virtualisation
only if profiling demands it (virtualisation fights drag
geometry, so it is a measured decision, not a default); (5) 390px breakpoint
collapse; (6) undo/redo across archive and move; (7) two tabs editing at once —
events merge deterministically by (Lamport clock, actor id, event id), last
writer wins per field, no lost cards, archived-anchor fallback covered;
(8) hostile card titles (markup, 500-char titles, emoji, RTL text) render as
inert text, truncated visually, never as HTML.

### Stack, responsiveness, accessibility
React + TypeScript, self-written CSS grid, IndexedDB as the event-log store
(localStorage only for small UI preferences; if IndexedDB is unavailable —
private mode, quota — the board runs in memory with a persistent export
prompt rather than failing silently). Layout: 1440px shows sidebar + multi-
column board with horizontal list scroll; at 390px the sidebar collapses to a
top bar, lists become a single snap-scrolling column, and the detail drawer
becomes a full-screen sheet. Touch targets ≥44px, visible focus rings,
`prefers-reduced-motion` disables drag animation, and colour is never the only
signal for card state. Original components only; icons from a permissively
licensed open-source set with attribution kept in the repo. No scraped
bundles, DOM dumps, copied copy, or hotlinked assets — clean-room throughout:
layout and behaviour are observed from the reference as a user would see them,
then re-implemented from the parity checklist, with original seed data.

### 72-hour finale plan (with cut list and buffer)
Hour 0-6: parity checklist → component tree + design tokens; gate: checklist
scored item-by-item so "done" is measurable, not vibes.
Hour 6-30: layout geometry + core workflows; gate: the single hardest
workflow works end-to-end before any polish.
Hour 30-50: state depth, persistence, keyboard shortcuts, edge-state matrix.
Hour 50-62: fidelity pass against the checklist, demo recording, disclosure.
Hour 62-72: reserved buffer — submission packaging first, then rest; nothing
new starts here. Cut list if behind, in order: command palette, toasts beyond
errors, extra breakpoints between 1440px and 390px. Never cut: persistence,
keyboard parity, empty/error states, disclosure. Deployment is a static host
decided at kickoff, with the demo verified from a clean browser profile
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
AI coding assistants are used for scaffolding, tests, and schema types; every
shipped line is reviewed and explainable by the builder. A disclosure log in
the repo records tool names and what each was used for, updated as work
happens — not reconstructed from memory at the end.

---
中文对照：参赛者为单人（1 名真人），AI 辅助并全披露；公开作品三条链接
2026-12-17 已实测可达且状态如实标注（托管演示／可运行原型／公开仓 mock
流水线，未冒充已交付）。Round 1 以离线优先任务看板为参考拆解（非决赛密封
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
分数 rank 键，移动只改一张卡，键过长时发再平衡事件；撤销追加补偿事件不
截断日志，保留审计，重做重放被撤销事件，任何新变更清空重做栈；每 500 个
事件缓存折叠快照仅为加载优化，版本/校验不符即丢弃重折；未知未来事件
跳过并可见警告、不崩溃。最难工作流为筛选激活时拖拽排序且中途被打断
（指针取消/刷新/切页）；边缘测试八项：筛选下锚点映射、崩溃重放（含撕裂
末写与损坏快照）、键盘排序与指针等价（抓卡、方向键移动、Enter 放下、
Esc 取消，焦点保留、aria-live 播报）、空列/500 卡压力渲染（60fps 拖拽目标、
每帧 ≤16.7ms、中端笔记本实测、达不到如实报告，虚拟化仅在性能实测要求时
上）、390px 折叠、归档与移动的撤销/重做、双标签页并发编辑合并（确定性
合并、字段级后写胜、不丢卡、含锚点被归档的回退）、恶意卡标题（标记语言/
500 字/表情/RTL）只作惰性文本渲染。技术栈 React+TypeScript、自写 CSS 网格、
IndexedDB 存事件日志（localStorage 只存小偏好；IndexedDB 不可用时内存运行
加持续导出提示，不静默失败）；1440px 侧栏+多列横滚，390px 侧栏收为顶栏、
列表单列吸附滚动、抽屉变全屏页；触控目标 ≥44px、焦点环可见、尊重
prefers-reduced-motion、颜色不作唯一状态信号；图标用宽松许可开源集并在仓内
保留署名；clean-room：以用户视角观察布局行为后按对等清单重写，种子数据
原创，不抓包、不抄 DOM、不抄文案、不热链素材。决赛 72 小时计划带关口与
砍单清单：0-6 小时对等清单（逐项打分）+组件树+设计令牌；6-30 布局几何+
核心流程（最难工作流先端到端跑通）；30-50 状态深度+持久化+快捷键+边缘
状态矩阵；50-62 对清单保真打磨+演示录制+披露；62-72 预留缓冲，先打包提交
再休息，不开新活。落后时依次砍：命令面板、错误外提示、1440 与 390 之间
的额外断点；永不砍持久化、键盘等价、空/错状态、披露。部署为静态托管，
开赛时定，截止前用干净浏览器配置实测演示。评分对齐：架构清晰（组件树+
事件模型）、视觉保真（观察提取设计令牌后逐屏对清单核）、工作流深度
（持久化+撤销/重做+崩溃重放+多标签合并）、动效手感（拖拽影子+落点指示+
键盘等价+减少动效尊重）、clean-room（原创代码与种子数据、开赛起提交历史、
界面页脚与 README 标注 Clone Hackathon 参赛、不复制对方品牌标志文案）。
AI 披露：AI 助手用于脚手架、测试、模式类型，每行交付代码经参赛者审阅且
能讲解；仓内披露日志随做随记工具名与用途，不事后凭记忆补。
