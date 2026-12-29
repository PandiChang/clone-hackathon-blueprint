# Clone Hackathon 本地清格式轮证据（2026-12-28 15:38 CST）

- 范围：纯本地。未报名/未提交/未推仓/未登录/未花钱/未发帖，未用活浏览器。
- 奖金约 $2,000.00 USD/前五（聚合页口径，官方页未标）；提案截
  2026-12-31 02:29 CST，内部冻结 2026-12-29 02:29 CST。

## gate 亲跑
- 脚本：bounty-scan5/gate-enforcement/scripts/gate-check.py stage=submit
- 基线（实改前）：exit1，FAIL=32，NOT-IMPLEMENTED=1。
- 复跑（实改后）：exit1，FAIL=29，NOT-IMPLEMENTED=1，日志
  evidence/gate-check-20261228-1538.log。注意：定级修好后脚本解锁
  深层检查（矩阵60行/真实轮≥30/十族/三类轮），FAIL 数不降反升是
  机械门开始真判 M 级，非实改倒退；格式 FAIL 已清 20 项。
- 本地清掉的格式 FAIL：定级非法 1、处置无前缀 14、B25 证据 sha256
  缺失 1、STOP 数值字段解析 4（P0剩余/埋雷/总轮次/连续零改）、STOP 十族
  名单格式 10（名单+未齐注，非已覆盖宣称）。
- 剩余 FAIL 29 构成：到期条目不过 14（P0 11 + P1 C32 C33 C37）、
  未到期冒充已清 2（B13 C44，submit 段判）、矩阵缺 41 行 P1
  （现 19/60，补齐须逐条按判据判、临截不灌水，未补）、真实轮
  6<30、尾零改 2<3、十族缺 6 族轮次、三类轮缺红队/换人、冻结
  hash unfrozen、STOP P0剩余 11 非 0、NOT-IMPLEMENTED 1。
  全为外部/未到期/未冻结，本地不假翻。

## 本地实改
1. GATE-MATRIX：定级改「定级: M」+定级依据单列；14 行不过处置补
   「修:」前缀；B25 补证据 sha256；C30 理由收窄（见下）；C32/C33
   本地半落 manifest；阶段行更新 15:38。
2. C30 本地半：briefscout 16/16 证据核实——文件
   evidence/real-model-kilo-20261225.md 在 briefscout 仓 tracked 且
   在 origin/main（HEAD 1bc0f67），公开链接
   https://github.com/PandiChang/briefscout/blob/main/evidence/real-model-kilo-20261225.md
   日期 2026-12-25 有据；README 中文对照口径统一（summary/摘要废止，
   改 Chinese translation/中文对照）；claim-evidence-map 同步。
   C30 仍不过：meterkey/poolbirth 强宣称待换人复核确认。
3. C32 本地半：英文正文机械计数 8,184 字符/1,221 词，逐节计数入
   evidence/manifest-20261228.md；表单字限未核，仍不过。
4. C33 本地半：manifest 已建（全文件 sha256）；附件要求/表单快照
   未核未绑，仍不过。
5. STOP-DECISION：数值字段对版（P0剩余 11/总轮次 6/连续零改 2），
   口径留痕在文件内，非改数过闸，停检不成立。
6. B25 脱敏：evidence/idle-0706-20261228.md 地名扫描词表 3 处移除，
   B25 证据 sha256 已更新入矩阵。

## B25 敏感扫描重跑（15:38，含新增文件）
- 工作区 14 文件 + git 历史 7 blob，14 类模式（私钥头/AWS/GitHub/
  OpenAI token/Bearer/密码赋值/助记词/邮箱/手机号/身份证/EVM/
  Solana 形/真实姓名/地名）：全部 0 命中。无 .env/.pem/.key。
- 输出只记模式名与计数，未打印命中值。

## 文档一致性核
- 截止 2026-12-31 02:29 CST、内部冻结 2026-12-29 02:29 CST、
  约 $2,000.00 USD、未报名未提交、令牌 0：四件套/README/evidence
  口径一致（grep 逐文件核）。
- 提案 72h 分段 6+24+20+12+10=72 闭合；TODO/TBD/FIXME 零命中；
  英文字数 8,184 与 fieldmap 03:10 实测一致。

## 未清（外部，见父路清单）
P0 不过 11：A3 A4 A5 A6 A11 C29 C30 C34 C35 C36 D51。
未到期 2：B13 C44。不适用 2：B14 B26。P1：C32 C33 C37。
