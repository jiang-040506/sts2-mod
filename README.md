# 杀戮尖塔 2 · 单人模组

三个模组可以单独安装。战斗撤销与 Apex英雄需要 BaseLib 3.4.9 或更高版本，SpireAnalytics 可独立运行。

| 模组 | 安装包 | 最低游戏版本 |
| --- | --- | --- |
| 战斗数据分析 | [SpireAnalytics v0.1.0 预发布版](https://github.com/jiang-040506/sts2-mod/releases/tag/analytics-v0.1.0) | 0.115.0 |
| 战斗撤销 | [UndoPracticeMod v0.4.1](https://github.com/jiang-040506/sts2-mod/releases/download/undo-v0.4.1/UndoPracticeMod-v0.4.1.zip) | 0.113.1 |
| Apex英雄 | [Apex v0.1.31](https://github.com/jiang-040506/sts2-mod/releases/download/v0.1.31/Apex-v0.1.31.zip) | 0.115.0 |

## 战斗数据分析 · SpireAnalytics

记录单人战斗中的出牌、耗能、伤害和奖励选择。看板支持按角色、难度和版本筛选，另提供 Apex 护盾收支和撤销后的操作复盘。数据保存在本机。初版已通过自动化测试，游戏内实战待验证。

1. **安装采集器**。退出游戏，下载 [Mod 安装包](https://github.com/jiang-040506/sts2-mod/releases/download/analytics-v0.1.0/SpireAnalytics-v0.1.0.zip)，将其中的 `SpireAnalytics` 文件夹解压到游戏的 `mods` 目录。启用模组并完成一场单人战斗。
2. **启动看板**。将 [Windows 看板包](https://github.com/jiang-040506/sts2-mod/releases/download/analytics-v0.1.0/SpireAnalytics-Dashboard-v0.1.0.zip) 解压到可写目录。使用 CPython 3.13，在含 `start.cmd` 的目录打开 PowerShell，执行以下命令。

```powershell
python --version
python -m pip install -r .\analysis\requirements.txt
.\start.cmd
```

3. 打开 [本机看板](http://127.0.0.1:8517)，选择「本地对局」并刷新。「模拟演示」附带 16 场虚构战斗，仅用于体验功能。
4. 如需生成报告，在看板目录执行 `python .\analysis\report.pyc`。报告和对局日志位于 `%LOCALAPPDATA%\SpireAnalytics`。详见[指标口径](SpireAnalytics-METRICS.md)和[模拟报告](SpireAnalytics-demo.md)。

## 战斗撤销 · UndoPracticeMod

单人战斗中按 **Ctrl + Z**，或在暂停菜单选择撤销，即可退回到上一次出牌或结束回合之前。最多保留最近 10 步。联机和回放时停用。

退出游戏，将压缩包里的 `UndoPracticeMod` 文件夹解压到游戏目录的 `mods` 下。确认 `mods/UndoPracticeMod/` 下直接包含 DLL、JSON 和 `LICENSE-combat-undo.txt`，再启动游戏并启用 BaseLib 和 UndoPracticeMod。

安装包保留了 inggom 的 Combat Undo MIT 许可证。

## Apex英雄

在单人模式中选择探路者，使用抓钩和护盾挑战尖塔。模组还为第一幕加入了新的普通遭遇组合，支持简体中文和英文。

### 安装 v0.1.31

1. 确认游戏版本为 0.115.0 或更高，并安装 BaseLib 3.4.9 或更高版本。
2. 在 [Releases](https://github.com/jiang-040506/sts2-mod/releases) 下载 `Apex-v0.1.31.zip`。
3. 退出游戏，在 Steam 中浏览《杀戮尖塔 2》的本地文件。把压缩包中的整个 `Apex` 文件夹解压到游戏目录的 `mods` 下。
4. 确认 `mods/Apex/` 下直接包含 `Apex.dll`、`Apex.json` 和 `Apex.pck`。
5. 启动游戏并启用 BaseLib 和 Apex，进入「单人模式」→「Apex英雄」。

## 反馈问题

请在 [Issues](https://github.com/jiang-040506/sts2-mod/issues) 中说明游戏、BaseLib 和相关模组的版本，并附上复现步骤。

作者 · ZHUOHUA
