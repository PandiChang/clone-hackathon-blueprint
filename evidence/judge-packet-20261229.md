# Clone Hackathon 判定包（送判定池草稿，2026-12-29 10:10 CST）

项目：Clone Hackathon Round 1，约 $2,000.00 USD/前五（未核实，预期 $0.00 USD）
官方截：2026-12-31 02:29 CST（30 Dec 23:59 IST）；注册 CLN-TQ3DRQ Solo 已确认
仓：https://github.com/PandiChang/clone-hackathon-blueprint
head：d725a7b9db846aabe6af88cf4f1ed86be26fcf6e（已推仓回读）
号主批准：2026-12-29 10:10 指名 PLANKA+填表稿+推仓
**令牌 0，禁提交表单；本包请判定池放行/驳回，令牌绑 head+manifest hash。**

## 版本绑定
- ROUND1-PROPOSAL.md sha256 e1f3a6b4cf91e37513eddeea956c637fd13e8dc028d685a197572a085735831c
- FORM-FILL-20261229.md sha256 bc8d078411148d27689670fe133392f95ec8e73c9276d10980707288ba84c544
- evidence/manifest-20261229-1010.md sha256 38d9ff21e2de7fb5e38f568d6b592bbabf8f06e9bb9150827cd18d389d4240a6（60 文件）
- 压缩稿 sha256 834c580d783c750ba803fc5f88766fd4a92faefea07da5c85098260eee444fdf

## 本轮变更（指名 PLANKA）
正稿复合面段替换为批准替换段：Reference surface: the PLANKA Kanban
board (projects, boards, lists, cards, card detail) observed as a user
sees it; clean-room re-implementation, no PLANKA code/copy/assets reused;
single-device single-user offline-first。样例屏/中文对照/压缩稿同步，
复合面旧口径 grep 清零。Idea Title: Offline-First Task Board —
Clean-Room Clone Blueprint。Flagship: PLANKA https://github.com/plankanban/planka

## 盲审（换人复判 2026-12-29 02:06，指名前分，未复判不报新分）
原文 evidence/blind-review-20261229-0206.md sha256
94987161c870509907caabfe22c920a306005735e7a148742d05bb890016a752
四维：要求贴合与完整性 24/30、技术架构与可执行性 21/25、
视觉保真与体验细节 15/20、证据可信与赢面 18/25，总分 **78/100**
达 M 底线 75、未达目标 90。结论①达底线可进入放行流程（仅盲审层）。
注：扣分项含「复合面非指名 -3」，本轮已指名 PLANKA 修复该项，
但未换人复判，分数仍按 78 报，不冒充新分。

## gate（亲跑 2026-12-29 10:10）
gate-check.py --stage submit：exit1，FAIL=29，NOT-IMPLEMENTED=1，
output_hash=b793dd1eb2237f676c836326bedacd03d01282294e6729cf88c34946ccb24e86
日志 evidence/gate-check-20261229-1010.log。P0 剩 11 全外部/结构
（A3 A4 A5 A6 A11 C29 C30 C34 C35 C36 D51），本地可清 0。
**gate 未 exit0，按规矩不发令牌则禁交；请判定池裁定豁免/补包项。**

## RECHECK 尾（原文节选）
- 09:28 填表稿轮：必填九项逐项备齐，链接实测四条可达，
  指名冲突登记备替换段待批，gate exit1 令牌0，盲审78未复判。
- 10:10 号主批准轮：正稿/压缩稿/中文对照指名 PLANKA 同步，
  FORM-FILL 待批改已批，复合面旧口径清零，推仓 head 见上。
  禁提交表单、令牌0不变。

## 表单快照字段（活浏览器回读，FORM-FILL-20261229.md 全文）
必填：GitHub URL（预填 https://github.com/PandiChang）、Idea Title、
Flagship Reference Software=PLANKA、Flagship Repository URL、
Past work #1 标题+https（GiftBack Pages，另 MeterKey/BriefScout 选填）、
04 三段各 ≥20 字无上限（04A 布局键盘动效/04B 状态持久化/
04C 架构72h边缘测试，源正稿拆框）、Primary Stack、AI Disclosure、
确认框。字数上限：页面未显示最大值，仅 04 三段最低 20 字。

## 查库
自己未提交（注册 CLN-TQ3DRQ，提案未交）；公开未见同源雷同
（PLANKA 为参考表面非抄袭，clean-room 明示）；仓为我方提案仓，
head 已对账。

## 请判定
放行令牌（绑 head d725a7b+manifest 38d9ff21）或驳回列全问题。
没令牌禁提交表单。收款/奖档官方未核，预期 $0.00 USD 如实。
