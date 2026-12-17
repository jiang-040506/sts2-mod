# 事件字典和分析口径

## 采集

JSONL 的每一行是一个事件，schema 为 1。run 标识同一游戏进程内的对局对象，重新读档可能产生新会话。fight 标识一次战斗，seq 从 1 开始，branch 在撤销成功后递增。turn 为游戏回合，utc 为 UTC 自然时间，kind 决定 data 的字段。

| kind | data 主要字段 | 说明 |
| --- | --- | --- |
| start | hero, game, mod, apex, difficulty, floor, enemies, encounter, hp, shield, deck | 角色 ID、版本、进阶、楼层、开局敌人、遭遇、初始血量、护盾和牌组规模 |
| turn | hp, energy | 玩家回合开始时的快照 |
| draw / play | card, upgrade, auto, first | 抽取记录只含 card。打出含升级等级、自动打出、是否连打首张 |
| energy | card, amount | 游戏 AfterEnergySpent 回调的耗能，不按卡面费用估算 |
| incoming / outgoing | enemy, card, amount, block, overkill | 游戏报告的未格挡伤害、格挡量和过量伤害。未格挡伤害按 UnblockedDamage 记账，不再减过量伤害 |
| charge / absorb / shatter | amount, shield | FieldRig 实际补入、吸收、主动消耗及事件后余额 |
| undo | keep | 快照之前最后保留的事件编号。原日志不改写 |
| reward | options, picked, status, deck | 候选卡 ID、牌组新增匹配项、选择状态、选择前牌组规模 |
| end | result, hp, shield | 战斗结果、终点血量和护盾 |
| run_end | result | 对局胜利、失败或放弃。未捕获时记 unknown |

## 查询

- fights 每场一行。仅纳入有完整起止且结果为 win / loss 的战斗。events 为撤销后最终分支。每遇 undo 就删除当前路径中 seq 大于 keep 的操作，旧分支仍可在 JSONL 查看。缺失序号、冲突、未知回退点和中断战斗不纳入。重复导入同一行不会重复计数。
- totals 是 SQL 视图。战斗胜率分母为当前筛选的战斗数。受伤为 incoming.amount 之和，区别于初始血量减最终血量。elapsed 包含停顿和试牌时间。敌人来源按其 ID 归并，同种多个敌人不拆分。unknown 包括自伤和无来源。
- 卡牌打出次数取 first 为真的 play，包含自动打出。伤害效率为该卡有来源标记的 outgoing 伤害总和除以其总耗能，分母为零时留空。召唤物、能力、毒及其他角色扩展可能不提供卡牌来源。抽取不能代表可用机会，起始能量也不能代表全部可用能量。
- 护盾有效补充只计实际增加值。初始 + 补充 = 吸收 + 主动碎盾 + 剩余。仅平账战斗进入加权利用率，分母为各场初始值和补充之和。吸收后余额降到零计受击破盾。主动碎盾单列。跨战斗结余在下一场重新作为初始资源计算。结算时点为胜利回调开始，胜利后的恢复不计入本场。
- choices 每组每个候选 ID 一行。选择率 = 确认选入的奖励组数 / 该卡出现的已确认奖励组数。仅观测标准 CardReward，跳过以 OnSkipped 为准，牌组变换、替代奖励和无法辨认的操作可能为 unknown。奖励关联最近一场战斗，战斗前的奖励不采集。
- 按游戏版本、难度、角色、楼层、遭遇和是否撤销分层查看样本量。选择率、胜率、伤害效率仅供描述；卡牌可得时间、角色定位及玩家偏好会混淆结果。

## SQL 示例

```sql
SELECT hero, difficulty, game, apex, encounter, count(*) AS n,
       round(avg(loss),2) AS avg_loss,
       round(100.0*sum(absorb)/nullif(sum(shield+charge),0),1) AS shield_pct
FROM totals
WHERE undos=0 AND shield+charge=absorb+shatter+remaining
GROUP BY hero,difficulty,game,apex,encounter
ORDER BY n DESC;
```
