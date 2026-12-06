# 插件联动

[简体中文](Integrations) | [English](Integrations-EN)

本插件通过 PlaceholderAPI 和 Vault 对外提供数据，任何读 PAPI 的插件都能接。

> 维护状态需自行按文末方法核实。插件生态变化快，看到这篇时请先确认对方是否还在维护。核实方法和它的盲区见文末；本页不对任何插件的维护状态作时效承诺。

## Tab 栏 / 计分板

推荐：[TAB](https://github.com/NEZNAMY/TAB)。开源，支持 1.21；采用前请按文末方法自行确认它仍在维护。

### 怎么接

TAB 支持 PAPI，直接在 tablist、header/footer、侧边栏里写 `%lle_*%` 就行。

```yaml
# TAB 的 config.yml
header-footer:
  enabled: true
  designs:
    default:
      header:
        - "&6我的英语学习"
      footer:
        - "&7分数: &e%lle_score%"
        - "&7名次: &e%lle_rank%"
        - "&7连击: &e%lle_longest_streak%"
```

`header` / `footer` 必须放在某个设计下面（例如 `designs.default.header`）。TAB 现行版本的 `header-footer` 段只认 `enabled` 和 `designs` 两个键，照旧版写成扁平的 `header:` / `footer:` 会被当成未知键告警，`designs` 为空，header/footer 不显示。扁平格式的自动迁移由 `config-version` 驱动，逐版补齐到最新。只要手里是从当前版本导出的配置就不会触发迁移；从很旧的版本升上来的配置才会走一遍转换——那正是它的用途，不是错误。

### 必须调刷新间隔

TAB 默认 `default-refresh-interval: 500`（毫秒），每秒解析 2 次。一块挂 20 人的 Tab 榜 = 每秒 40 次 PAPI 解析，这些解析跑在 TAB 自己的占位符刷新线程（`TAB Placeholder Refreshing Thread`）上，不占服务器主线程，但会占用 TAB 的刷新线程和 CPU。学习数据本来变化就慢，500ms 刷新白烧 CPU，一定要按占位符单独调高：

```yaml
placeholder-refresh-intervals:
  default-refresh-interval: 500
  "%lle_score%": 5000
  "%lle_rank%": 5000
  "%lle_words%": 5000
  "%lle_accuracy%": 5000
```

本插件的缓存能挡住数据库压力，调高间隔省的是 TAB 刷新线程的解析开销和 CPU。

### 首次加载会空一下

`%lle_rank%` 和 `%lle_coins_earned%` 是异步补读的。第一次加载时那两格是空的，几秒后自动补上。名次查询在 5 万玩家时要 2.5 秒，放主线程会卡 tick，所以只能异步。详见 [占位符](Placeholders)。

## 排行榜

推荐：[AJLeaderboards](https://github.com/ajgeiss0702/ajLeaderboards)。开源，专门做「读 PAPI 数值建榜」这一件事；采用前请按文末方法自行确认它仍在维护。

### 为什么用它而不是自己做

它的 README 原话是：

> "Can be used to make leaderboards from basically any plugin, it just needs to have a PAPI placeholder that returns a number."

它靠「玩家上线时逐个加入」来建榜，装好之后不会自动覆盖全服存量玩家：装的时候在线、以及之后上过线的玩家会进榜（在线玩家由它的定时刷新逐个更新），装之前就已经离线且不再上线的玩家不会自己出现，要用 `/ajlb updatealloffline <board> start` 手动补录（进度用 `/ajlb updatealloffline <board> progress` 查）。它的配置里也有 `offline-update-boards`（默认空，等于关闭）可以定期扫离线玩家，但同样要你显式填榜名。我们不用自己实现 top-N 占位符——重复造轮子，做出来还不如它好用。

### 怎么接

1. 装 AJLeaderboards（依赖 PlaceholderAPI）
2. 用命令添加要追踪的占位符：
```text
   /ajlb add %lle_score%
   /ajlb add %lle_words%
   /ajlb add %lle_accuracy_raw%
   ```
3. 补录存量离线玩家（不补的话，装之前就已经离线、之后也不再上线的人不会有名次）：
```text
   /ajlb updatealloffline <board> start
   ```
4. 用它的占位符显示：
```text
   %ajlb_lb_<board>_1_alltime_name%     → 第 1 名是谁
   %ajlb_lb_<board>_1_alltime_value%    → 第 1 名多少分
   %ajlb_position_<board>_alltime%      → 我自己第几
   ```

`<type>` 可以是 `alltime` / `hourly` / `daily` / `weekly` / `monthly`。

### 坑：必须用 `_raw`

它只认纯数字占位符，做排行榜时一律用 `%lle_accuracy_raw%` / `%lle_achievements_raw%`：`%lle_accuracy%` 返回 `85.3%`（带百分号）、`%lle_achievements%` 返回 `3/22`（带斜杠），这两种它解析不了，会静默失败。

### 展示位置

它支持全息字、NPC、告示牌、盔甲架。常见的组合是配 [DecentHolograms](https://modrinth.com/plugin/decentholograms) 做悬浮排行榜。

## 条件触发 / 任务

推荐：[ConditionalEvents](https://github.com/ajneb97/ConditionalEvents)。免费，通过定时读占位符实现条件触发。

### 它解决什么问题

本插件有三个自定义 Bukkit 事件——`PlayerWordLearnedEvent` / `PlayerQuizCompleteEvent` / `PlayerAchievementUnlockEvent`，能写监听器的插件可以直接接。ConditionalEvents 本身只读 PAPI，接不了事件，所以它的 `repetitive` 事件按 tick 周期读占位符做比较，等于用轮询模拟了事件：

```yaml
# 连续签到 7 天 → 发奖励
# 三个必须写对的地方：顶层 Events:、动作组 default:、动作名 console_command
Events:
  streak_reward:
    type: repetitive
    repetitive_time: 1200        # 每 60 秒检查一次
    conditions:
      - '%lle_streak% >= 7'
    actions:
      default:
        - 'console_command: give %player% diamond 3'
        - 'message: &a连续签到 7 天，奖励 3 颗钻石！'
```

### 代价

- 延迟：最快也是秒级，不是即时
- 主线程开销：每次检查都是一次 PAPI 解析，所以 `repetitive_time` 建议 ≥ 600 tick
- 空串：`%lle_rank%` 等异步占位符首次读是空串，条件比较会失败，别拿它们做条件

## RPG 等级 / 技能

推荐：[AuraSkills](https://modrinth.com/plugin/auraskills)。GPL-3.0，免费，提供 Maven 构件。

### 能做什么

把「学英语」变成服务器的战斗力：答对一题给 RPG 技能经验。

### 写代码调 API

它提供 Maven Central 构件 `dev.aurelium:auraskills-api-bukkit:2.3.3`，可以写一个小插件调：

```java
AuraSkillsApi.get().getUser(uuid).addSkillXp(Skills.FARMING, 100);
```

这需要写代码，不是纯配置能搞定的。不想写插件就用下面的方案。

### 纯配置方案

```yaml
# ConditionalEvents：累计答对 ≥ 100 题后，每个检查周期发一次技能经验
Events:
  skill_xp:
    type: repetitive
    repetitive_time: 1200
    conditions:
      - '%lle_correct% >= 100'
    actions:
      default:
        - 'console_command: skills xp add %player% farming 50'
```

命令要写 `skills`，不是 `auraskills`：AuraSkills 的技能命令主名是 `/skills`，默认别名 `/sk`、`/skill`（都在它自己的 `config.yml` 的 `commands.skills.aliases` 里，可改），`xp add` 挂在它下面。另外 `repetitive` 是「条件一直成立就每个周期都执行」，不是「每满 100 题只给一次」——要每人只给一次加 `one_time: true`，要限频加 `cooldown: <秒>`。

## 权限 / 称号

推荐：[LuckPerms](https://modrinth.com/plugin/luckperms)。MIT，免费，权限管理的事实标准。

### 能做什么

成就 → 权限组，做「学习等级」：

```yaml
# 用 ConditionalEvents 驱动
Events:
  promote_learner:
    type: repetitive
    repetitive_time: 2400
    # 已有该节点的人直接跳过整个事件
    ignore_with_permission: lle.rank.learner_lv2
    conditions:
      - '%lle_achievements_raw% >= 10'
    actions:
      default:
        - 'console_command: lp user %player% permission set lle.rank.learner_lv2 true'
```

`ignore_with_permission` 走的是 Bukkit 的 `player.hasPermission(...)`，**只认权限节点，不认 LuckPerms 的组名**。所以上面用的是 `lle.rank.learner_lv2` 这种节点名，授予动作也必须是 `permission set`；写成 `lp user ... parent add learner_lv2` 授予的是组，`hasPermission("learner_lv2")` 对它恒返回 false，整行去重失效，事件会每个周期重复触发。

ConditionalEvents 支持的条件只有文本/数值比较（`==`、`!=`、`contains`、`startsWith`、`>=` 之类），没有 `!hasPermission:` 这种权限条件，照抄那一行只会让整条条件恒不成立、事件永不触发。想按组而不是按节点去重，只能改用组占位符（例如 LuckPerms 的 `%luckperms_primary_group_name%`）做文本比较。

### 为什么值得做

22 个成就本来只是数字。接到权限组之后，它们能解锁称号、颜色、飞行、传送等实际特权——学习立刻有了回报。

## 经济

Vault 已接入，不需要额外配置。

`config.yml` 里 `progress-system.rewards.types.money.enabled` 默认 `false`，要手动改成 `true` 才发金币。

### 金币只有产出没有消耗

现在的设计是「答题给币、签到给币、挑战给币、赛季结算给币」，没有任何消耗池，长期跑必然通胀。建议接一个商店插件给金币出口：

| 插件 | 说明 | 维护状态 |
|---|---|---|
| [EconomyShopGUI](https://www.spigotmc.org/resources/economyshopgui.69927/) | NPC 商店，卖实物 | 维护状态请按文末方法自行核实 |
| [QuickShop-Hikari](https://modrinth.com/plugin/quickshop-hikari) | 玩家互相开店，更社交 | 维护状态请按文末方法自行核实 |

## 多子服 / 代理

Velocity 与 BungeeCord 的完整部署说明单独成页：[Velocity 多子服](Velocity)。

最短版本：必须用 MySQL（SQLite 是单机文件，多服会互相覆盖），所有子服时钟必须一致，并配好 `proxy.server-name` 与 `proxy.inbound-secret`。

## 明确不推荐

这些看着诱人但实际接不了：

| 插件 | 为什么不推荐 |
|---|---|
| go-cqhttp | 最后一个发行版停在 2023-10-09，三年没更新（已核实 Release 页）；仓库虽然还有零星提交，但据社区反馈（未在本次核实中实测）它因腾讯强制登录签名校验已无法登录 |
| NapCat / Lagrange | 能跑，但都是第三方协议实现，腾讯服务条款不允许，有封号风险。要用 QQ 机器人就走官方路线（见下方） |

### 关于 QQ 机器人

如果你想让玩家在 QQ 群里查战绩，**不要用第三方协议端**。走腾讯官方：

1. 到 [q.qq.com](https://q.qq.com/) 申请机器人，拿到 AppID 和 Secret
2. 装 [HuHoBot Penguin](https://github.com/HuHoBot/PenguinAgent)（Spigot/Paper 适配器）

它是直连 QQ 官方机器人网关的，不是逆向协议，没有封号风险。

> 注意：`HuHoBot/KotlinMergeAdapter` 和 `SpigotAdapter` 是旧一代，已归档。当前活跃的是 Penguin 系列，别照旧教程装。

#### 我们这一侧要做什么

本插件提供了 `/le stats <玩家名>` 纯文本战绩命令，支持控制台调用：

```text
/le stats Steve
```

输出是纯文本（不带颜色码，QQ 侧显示正常）。HuHoBot 的 `Bird.registerBotCommand` 可以把 QQ 群命令映射到这个服务器命令。

> 未验证：`Bird.runCommand` 的输出能否回传 QQ 这一点没有实测过（需要真实的 QQ 机器人环境）。如果回传不了，需要在 HuHoBot 侧另想办法取输出。请以实际测试为准。

## 自己怎么复核

本页不写具体日期和 star 数，因为它们每天都在变，钉死在文档里很快就成了错的。要判断某个插件还活着没有，看两个地方：

| 看什么 | 怎么看 | 为什么 |
|---|---|---|
| 最新发行版 | 仓库的 Releases 页 | 三年没发版基本等于弃坑 |
| Issues 有没有人回 | 打开 issue 列表看最近几条 | 有人在维护才有人回 |

**不要只看提交时间。** 有的仓库还在零星提交，但发行版早就停了——这类项目看着活着，实际已经不能用。