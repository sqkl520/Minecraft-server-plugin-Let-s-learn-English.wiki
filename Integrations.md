# 插件联动

[简体中文](Integrations) | [English](Integrations-EN)

本插件通过 **PlaceholderAPI** 和 **Vault** 对外提供数据，所以任何读 PAPI 的插件都能接。

这个页面列出经过**实际核实**的联动方案，包括每条方案的维护状态和已知的坑。

> 核实时间：2026 年 11 月。插件生态变化快，看到这篇时请先确认对方是否还在维护。

---

## 一、Tab 栏 / 计分板

**推荐：[TAB](https://github.com/NEZNAMY/TAB)**（1101 ★，最后提交 2026-11-24，活跃）

### 怎么接

TAB 支持 PAPI，直接在 tablist、header/footer、侧边栏里写 `%lle_*%` 就行。

```yaml
# TAB 的 config.yml
header-footer:
  enabled: true
  header:
    - "&6我的英语学习"
  footer:
    - "&7分数: &e%lle_score%"
    - "&7名次: &e%lle_rank%"
    - "&7连击: &e%lle_longest_streak%"
```

### 必须调刷新间隔（重要）

TAB 默认 `default-refresh-interval: 500`（毫秒）。也就是说**每秒解析 2 次**，一块挂 20 人的 Tab 榜 = 每秒 40 次 PAPI 解析，全在主线程。

学习数据本来变化就慢，500ms 刷新毫无意义还白烧 CPU。**一定要单独调高**：

```yaml
placeholder-refresh-intervals:
  default-refresh-interval: 500
  "%lle_score%": 5000
  "%lle_rank%": 5000
  "%lle_words%": 5000
  "%lle_accuracy%": 5000
```

本插件的缓存能挡住数据库压力，但调高间隔能省下主线程的解析开销。

### 首次加载会空一下

`%lle_rank%` 和 `%lle_coins_earned%` 是异步补读的。**第一次加载时那两格是空的，几秒后自动补上。**

这是设计如此——名次查询在 5 万玩家时要 2.5 秒，放主线程会卡 tick。详见 [占位符](Placeholders)。

---

## 二、排行榜

**推荐：[AJLeaderboards](https://github.com/ajgeiss0702/ajLeaderboards)**（31 ★，最后提交 2026-10-15，活跃）

### 为什么用它而不是自己做

它的 README 原话是：

> "Can be used to make leaderboards from basically any plugin, **it just needs to have a PAPI placeholder that returns a number**."

也就是说它会自己扫全服玩家、定期抓我们的占位符建榜。**我们不需要自己实现 top-N 占位符**——那是重复造轮子，而且做出来还不如它好用。

### 怎么接

1. 装 AJLeaderboards（依赖 PlaceholderAPI）
2. 用命令添加要追踪的占位符：
   ```
   /ajlb add %lle_score%
   /ajlb add %lle_words%
   /ajlb add %lle_accuracy_raw%
   ```
3. 用它的占位符显示：
   ```
   %ajlb_lb_<board>_1_alltime_name%     → 第 1 名是谁
   %ajlb_lb_<board>_1_alltime_value%    → 第 1 名多少分
   %ajlb_position_<board>_alltime%      → 我自己第几
   ```

`<type>` 可以是 `alltime` / `hourly` / `daily` / `weekly` / `monthly`。

### 坑：必须用 `_raw`

它**只认纯数字占位符**。`%lle_accuracy%` 返回 `85.3%`（带百分号）、`%lle_achievements%` 返回 `3/22`（带斜杠），这两个它**解析不了**，会静默失败。

做排行榜时一律用 `%lle_accuracy_raw%` / `%lle_achievements_raw%`。

### 展示位置

它支持全息字、NPC、告示牌、盔甲架。常见的组合是配 [DecentHolograms](https://modrinth.com/plugin/decentholograms) 做悬浮排行榜。

---

## 三、条件触发 / 任务

**推荐：[ConditionalEvents](https://github.com/ajneb97/ConditionalEvents)**（57 ★，最后提交 2026-10-09，活跃）

### 它解决什么问题

本插件**没有丰富的自定义事件**（准确说：1.0.7 起有了三个事件，但仍然有限）。所以没法直接告诉别的插件「这个玩家刚学会一个词」。

ConditionalEvents 的 `repetitive` 事件按 tick 周期读 PAPI 占位符做比较，**等于用轮询模拟了事件**：

```yaml
# 连续签到 7 天 → 发奖励
streak_reward:
  type: repetitive
  repetitive_time: 1200        # 每 60 秒检查一次
  conditions:
    - '%lle_streak% >= 7'
  actions:
    - 'console: give %player% diamond 3'
    - 'message: &a连续签到 7 天，奖励 3 颗钻石！'
```

### 代价

- **延迟**：最快也是秒级，不是即时
- **主线程开销**：每次检查都是一次 PAPI 解析
- **空串问题**：`%lle_rank%` 等异步占位符首次读是空串，条件比较会失败

所以 `repetitive_time` 不要设太小（建议 ≥ 600 tick），且**别用异步占位符做条件**。

---

## 四、RPG 等级 / 技能

**推荐：[AuraSkills](https://modrinth.com/plugin/auraskills)**（354 ★，最后提交 2026-11-22，GPL-3.0，免费）

### 能做什么

把「学英语」变成服务器的战斗力：答对一题给 RPG 技能经验。

它提供 Maven Central 构件 `dev.aurelium:auraskills-api-bukkit:2.3.3`，可以写一个小插件调：

```java
AuraSkillsApi.get().getUser(uuid).addSkillXp(Skills.FARMING, 100);
```

**这需要写代码**，不是纯配置能搞定的。如果你不想写插件，用下面的 ConditionalEvents 方案。

### 纯配置方案（不写代码）

```yaml
# ConditionalEvents：每答对 100 题给一次技能经验
skill_xp:
  type: repetitive
  repetitive_time: 1200
  conditions:
    - '%lle_correct% >= 100'
  actions:
    - 'console: auraskills xp add %player% farming 50'
```

---

## 五、权限 / 称号

**推荐：[LuckPerms](https://modrinth.com/plugin/luckperms)**（2329 ★，最后提交 2026-11-04，MIT，免费）

### 能做什么

成就 → 权限组，做「学习等级」：

```yaml
# 用 ConditionalEvents 驱动
promote_learner:
  type: repetitive
  repetitive_time: 2400
  conditions:
    - '%lle_achievements_raw% >= 10'
    - '!hasPermission: learner_lv2'
  actions:
    - 'console: lp user %player% parent add learner_lv2'
```

### 为什么值得做

22 个成就本来只是数字。接到权限组之后，它们能解锁**称号、颜色、飞行、传送**等实际特权——学习立刻有了回报。

---

## 六、经济

**Vault 已接入**，不需要额外配置。

`config.yml` 里 `progress-system.rewards.money.enabled` 默认 **false**，要手动改成 `true` 才发金币。

### 金币只有产出没有消耗

现在的设计是「答题给币、签到给币、挑战给币、赛季结算给币」，**没有任何消耗池**。长期跑必然通胀。

建议接一个商店插件给金币出口：

| 插件 | 说明 | 维护状态 |
|---|---|---|
| [EconomyShopGUI](https://www.spigotmc.org/resources/economyshopgui.69927/) | NPC 商店，卖实物 | 2026-10-29，活跃 |
| [QuickShop-Hikari](https://modrinth.com/plugin/quickshop-hikari) | 玩家互相开店，更社交 | 2026-11-07，活跃 |

---

## 七、多子服 / 代理

插件支持 Velocity / BungeeCord 的跨服广播（`/lea broadcast`）。

**硬性要求**：

1. 必须用 **MySQL**（SQLite 是单机文件，多服会互相覆盖）
2. 所有子服的**系统时钟必须一致**（同一时区 + NTP 同步）

时钟不一致的后果：赛季结算错位（最坏情况是一服多发一次、另一服空季）、复习到期时间算错。

配置见 [配置指南](Configuration) 的「多子服时区一致性」一节。

---

## 明确不推荐

这些看着诱人但实际接不了：

| 插件 | 为什么不推荐 |
|---|---|
| **go-cqhttp** | 最后一个发行版停在 **2023-10-09**，三年没更新。仓库虽然还有零星提交，但社区反馈它因腾讯强制登录签名校验已无法登录 |
| **NapCat / Lagrange** | 能跑，但都是**第三方协议实现**，腾讯服务条款不允许，有封号风险。要用 QQ 机器人就走官方路线（见下方） |

### 关于 QQ 机器人

如果你想让玩家在 QQ 群里查战绩，**不要用第三方协议端**。走腾讯官方：

1. 到 [q.qq.com](https://q.qq.com/) 申请机器人，拿到 **AppID** 和 **Secret**
2. 装 [HuHoBot Penguin](https://github.com/HuHoBot/PenguinAgent)（Spigot/Paper 适配器）

它是**直连 QQ 官方机器人网关**的，不是逆向协议，**没有封号风险**。

> **注意**：`HuHoBot/KotlinMergeAdapter` 和 `SpigotAdapter` 是**旧一代，已归档**。当前活跃的是 **Penguin** 系列，别照旧教程装。

#### 我们这一侧要做什么

本插件从 1.0.7 起提供了 `/le stats <玩家名>` 纯文本战绩命令，**支持控制台调用**：

```
/le stats Steve
```

输出是纯文本（不带颜色码，QQ 侧显示正常）。HuHoBot 的 `Bird.registerBotCommand` 可以把 QQ 群命令映射到这个服务器命令。

> **未验证**：`Bird.runCommand` 的输出**能否回传 QQ** 这一点没有实测过（需要真实的 QQ 机器人环境）。如果回传不了，需要在 HuHoBot 侧另想办法取输出。请以实际测试为准。

---

## 核实方法

本页所有「维护状态」都用 GitHub API 的 `pushed_at` 核实过，不是看网页上的「最后更新」。

**注意**：`pushed_at` 会骗人。go-cqhttp 的 `pushed_at` 是 2026-10-20（看着还在维护），但它的**最后一个发行版是 2023-10-09**。判断一个项目死没死，**看发行版时间，不是提交时间**。
