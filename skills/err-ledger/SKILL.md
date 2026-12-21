---
name: err-ledger
description: >
  错误账本闭环——平时把犯的错、待完善项、可复用经验记进 dept_loop 工具（结构化
  JSONL 账本），月度巡检汇总出 HTML 面板，销账后形成「记→汇→销」循环。凡确认了
  一个可修的错误/教训/待完善项要记账、月度巡检要汇总账本、用户要看账本面板时加载。
  触发词：记个错 / 记账 / 错误账本 / 记到账本 / 这个教训记下来 / 账本汇总 / 销账 /
  err ledger / dept_loop。与灵枢不冲突：灵枢管记忆检索（长上下文），本 skill 管
  结构化条目的记账纪律。
allowed-tools: Read, Glob, Grep
---

# Err Ledger — 错误账本记账纪律

> 灵枢回答「我以前知道什么」；账本回答「我错过什么、改了没有」。
> 两者互补：记忆是素材，账本是债务。账本条目必须结构化、可销账、可统计。

## 一、何时记账（record 判据）

工作中**确认**了以下任一情况，当场调 `dept_loop(action=record)`，不等收口：

1. **mistake**：做了错事且已确认（排错后找到根因、验收打回、用户指出）。
   格式要求：summary 一句话说现象；detail 写根因+修复方式；refs 给 `文件:行`。
2. **gap**：发现可改进但没翻车（工具缺能力、流程有摩擦、文档缺失）。
3. **lesson**：踩坑后提炼的可复用判据（下次遇到同类问题该怎么判）。录入门槛=
   有证据，不是有覆盖（2026-12-20 吸收自 teach："Coverage is not learning. Wait
   for evidence."——学过≠学会，须经一次真实使用或复现才算证据）。

**不记**：未确认的猜测（先排查，确认了再记）；用户已明确不修的偏好；
同一坑的重复记录（先 query 看有没有同 area 同 summary 的 open 条目，有就在
resolve 备注里补充观察，不新增）。

## 二、severity 分级（用户定的语义，不许漂移）

- **high 急**：阻塞交付、或会再犯的系统性坑 → 下次巡检必须处理。判断口诀：
  「不修它，下个任务还会栽」。
- **medium 缓**：该做但不阻塞 → 排进季度治理。「不修它，效率受损但不翻车」。
- **low 观察**：单次失误/不确定是否复现 → 只统计不排期。「修了更好，不修也罢，
  先看看它还会不会出现」。

拿不准时降一档记（宁缺勿滥），并在 detail 里写明不确定原因。

## 三、字段口径

- `area`：领域短标签，沿用既有标签优先（fluent / thesis / plugin-dev / monthly-check /
  governance 等），新领域才造新词。统计按 area 聚合，乱造词会稀释统计。
- `refs`：最多 5 条，格式 `路径:行号`。这是销账时复核的锚点，没有出处的条目
  在月度汇总里标 `[未溯源]`。
- `summary` ≤300 字、`detail` ≤2000 字，超长会被截断——长分析放 detail，
  一句话现象放 summary。

## 四、月度巡检怎么用（query/stats 判据）

巡检时按顺序跑：

1. `dept_loop(action=stats)` — 看 open 计数与 top area；high>0 必须逐条处理。
2. `dept_loop(action=query, severity=high, status=open)` — 逐条给处置
   （修复 / 豁免理由+复查日期 / 降级），处置完 resolve。
3. `dept_loop(action=query, status=open)` — medium/low 浏览一遍，顺手销已失效的。
4. 跑 `dept-loop/build_dashboard.py` 出 HTML 面板（见该脚本头注释），连同
   stats 文本一起进月度报告。
5. **环境复盘议程**（2026-12-19 吸收自 mattpocock retro）：复盘对象是**环境**
   （改规则/加检查器让下轮不再犯），不是当事人。按七类扫一遍——导航 / 自动检查 /
   编码标准 / 全局 AGENTS / 工具经济 / no-ops（不改任何行为的指令，删）/ 信息可达；
   机械性错误优先固化成确定性检查器（"Default to building the check over writing
   the rule"）；**没有任何护栏产出本身就是一条发现**，照样记 gap
   （"A repo with no guardrail is itself a finding"，缩引自 retro 原句）。

## 五、销账纪律（resolve）

- 只销**已确认处理完**的条目；resolve 必须带 note（怎么销的：修了/豁免/降级）。
- 「不再适用」的条目销成 wontfix 而不是 resolved（语义：我们决定不修），
  注明理由。wontfix 保留统计价值（它说明我们主动放弃了什么）。
- resolve 不许顺手改写 summary/detail 的事实部分——账本是流水，改历史用新条目。

## 六、红线

- 账本真源只有 `~/.dsh/dept-loop/ledger.jsonl`；不许绕过工具手改文件
  （工具保证 id 唯一、原子写、坏行跳过）。
- 不许把账本当任务清单用（那是 todo/看板的事）；账本只记「错误与改进」。
- 记账是几秒钟的事，不许为记账发起新的调研——排查过程中顺手记。
