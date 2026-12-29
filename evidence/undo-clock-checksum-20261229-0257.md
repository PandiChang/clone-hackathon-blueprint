# 撤销补偿映射 + Lamport/checksum/actor 定版（2026-12-29 02:57 CST，本地实修）

来源：换人盲审 evidence/blind-review-20261229-0206.md（78/100 达 M 底线
75）。本轮盲审 P0 五项全为外部/提交层（资格/注册截止、活表单字限、
奖档/收款/KYC、推仓对账、拟稿待批与问询渠道），本地关不掉、不冒充；
gate P0 剩 11（A3 A4 A5 A6 A11 C29 C30 C34 C35 C36 D51）不变。
本地可实修的是扣分源两项 P1 + 两项一致性，冻结后只查修不加新功能、
不改提案实质角度：

## 修了什么（正稿 + 压缩稿 + 中文对照同步）

1. P1-2 撤销补偿类型未定 → 写死映射（闭合目录内）：
   `card.created`→`card.archived`、`list.created`→`list.archived`、
   `*.archived`→`*.restored`、`*.restored`→`*.archived`；字段/移动类
   （`board.renamed`、`list.renamed`、`list.moved`、`card.renamed`、
   `card.moved`、`card.labels.set`、`card.due.set`）同类型携带先前
   字段值/先前锚点补偿；`board.created` 种子事件永不撤销。
   重做改逆补偿新 id（撤销过的 `card.created` 重做为
   `card.restored`，非第二次 `card.created`，堵重复建卡口），
   永不重放同一事件 id。
2. P1-3 Lamport/checksum/actor/撤销栈未定 → 逐项写死：
   - Lamport：本地追加先自增再盖戳；收到合并/导入事件时钟推进到
     max(local, highest received)，下个本地事件高于一切已见，
     收到事件保留原戳。
   - actor id：每标签页实例生成一次存 sessionStorage，同页重载
     保持、新标签页新 actor；序号从日志中该 actor 最高序号+1 续。
   - 快照 checksum：SHA-256 over 规范 JSON（键排序）的
     （schema version, event count, last event id, folded state），
     与快照并存，版本/校验不符丢弃重折。
   - 撤销/重做栈：每标签页内存态、不跨重载存续（日志存续）。
3. P1-5 中文对照主体旧口径 → 「发再平衡事件」改折叠内再平衡
   永不新增事件类型；「重做重放」改新 id 逆补偿；72h 主段改
   工时 50+休息 22 并指向 00:09 补段逐项（不另立口径）；
   中文事件目录补 `board.created`/`list.moved`；文末加 02:57 补段。
4. P2-2 压缩稿半句差 → 「archived cards excluded」补
   「and cards in archived lists … alike」，与正稿一致。

## 机械检查（亲跑）

- 英文正稿 17,940→19,260 字符 / 2,760→2,954 词；压缩稿英文体
  10,278→11,052 字符 / 1,430→1,530 词。两稿都变长，C32 字限
  风险不降（活表单字限仍未核）。
- 选用阈值同步：≥19,260 正稿 / 11,052–19,259 压缩稿 /
  <11,052 按压缩稿头砍序（压缩稿头/文末、预填包 F11/F12、
  GATE-MATRIX C32 同步；预填包拆框 State model 5,028→6,348）。
- 关键词对位：两稿 sessionStorage / max(local / SHA-256 /
  cards in archived lists / never undoable 各 1 处；中文旧口径
  「发再平衡事件」「重做重放」清零。
- B25 敏感扫描与 gate 亲跑结果见 RECHECK 02:57 轮与
  evidence/gate-check-20261229-0257.log；manifest 重建
  evidence/manifest-20261229-0257.md。

## 未关（不冒充）

盲审 P0 五项外部层全未关；gate P0 剩 11、令牌 0、未报名未提交
禁交不变。本轮实修后盲审分仍为 02:06 的 78/100，未复判不报新分。
下一棒卡：活浏览器核注册截止冲突/报名 OTP/表单真字段字限/官方
联系渠道 + 号主批队名/标题/短简介/问询确切文本（攒批）、A11
防撞现状、C30 换人复核三链接、C34 推仓授权、换人复判。
