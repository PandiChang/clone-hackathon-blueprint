# Clone Hackathon 2026-27 — Round 1 Proposal (Draft)

## Builder
- GitHub: https://github.com/PandiChang
- Shipped work: https://pandichang.github.io/meterkey-fiber/ · https://github.com/PandiChang/briefscout · https://github.com/PandiChang/poolbirth
- Squad: solo (1 builder), AI-assisted with full disclosure below.

## Reference product decomposition (Round 1 proof, not the sealed finale target)
I decompose an offline-first task board (lists, cards, drag/keyboard reorder, filters,
detail drawer) because it concentrates the hardest clone problems in one surface:
dense layout geometry, optimistic state, persistence, and keyboard workflows.

### Component tree
AppShell → Sidebar / BoardHeader / BoardCanvas → ListColumn → CardItem,
CardDetailDrawer, CommandPalette, ToastStack, Empty/Error/Loading states.

### State model — event-sourced, not snapshot-only
Every mutation is a typed event (`card.moved`, `card.renamed`, `list.archived`)
appended to a local log; UI state is a pure fold over events. This gives undo,
crash recovery, and conflict replay for free, and makes edge cases testable as
event sequences instead of DOM scripts.

### Hardest workflow + edge-case tests
Drag-and-drop reorder while a filter is active and the app goes offline mid-drag.
Tests: (1) drop index mapping under filtered views, (2) event replay after
simulated crash, (3) keyboard-only reorder parity with pointer drag,
(4) empty-list / 500-card stress rendering, (5) 390px breakpoint collapse.

### Stack & responsiveness
React + TypeScript, self-written CSS grid (1440px → 390px), localStorage/
IndexedDB persistence, original components only, open-source icons.
No scraped bundles, DOM dumps, or hotlinked assets — clean-room throughout.

### 72-hour finale plan
Hour 0-6: parity checklist → component tree + design tokens.
Hour 6-30: layout geometry + core workflows. Hour 30-54: state depth,
persistence, keyboard shortcuts. Hour 54-72: edge states, demo video, disclosure.

### Rubric alignment
Architectural clarity: component tree + event model above. Visual fidelity:
design-token pass before workflows. Workflow depth: persistence + undo +
offline replay. Motion/feel: keyboard parity and drag feedback. Clean-room:
original code, commit history from kickoff, labeled Clone Hackathon build.

### AI disclosure
AI coding assistants used for scaffolding, tests, and schema types; every shipped
line reviewed and explainable by the builder. Exact tools listed in final dossier.

---
中文对照：Round 1 以离线优先任务看板为参考拆解（非决赛密封目标）：事件溯源状态机
（每次变更记为类型化事件，界面状态由事件折叠得出，天然支持撤销/崩溃恢复/冲突重放）、
键盘优先工作流、本地持久化、空/错/加载状态矩阵。技术栈 React+TypeScript、自写 CSS、
clean-room 不抓代码素材。决赛 72 小时计划分四段：清单与组件树→布局与核心流程→
状态深度与快捷键→边缘状态与演示视频。AI 工具使用全披露。
