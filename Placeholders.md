# 占位符

[简体中文](Placeholders) | [English](Placeholders-EN)

装 [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) 之后，本插件注册 `lle` 扩展，可以在计分板、Tab 栏、全息字等处显示学习数据。

用 `/papi list` 确认 `lle` 在列表里就说明接上了。

## 占位符全表

### 学习数据

| 占位符 | 返回 | 示例 |
|---|---|---|
| `%lle_score%` | 学习总分 | `12480` |
| `%lle_words%` | 已学单词数 | `236` |
| `%lle_accuracy%` | 正确率，带百分号 | `85.3%` |
| `%lle_accuracy_raw%` | 正确率，纯数字 | `85.3` |
| `%lle_sessions%` | 累计学习会话数 | `42` |
| `%lle_correct%` | 累计答对题数 | `1032` |
| `%lle_incorrect%` | 累计答错题数 | `178` |

### 排名与成就

| 占位符 | 返回 | 示例 |
|---|---|---|
| `%lle_rank%` | 总榜名次 | `#7` / `未上榜` |
| `%lle_achievements%` | 成就进度 | `3/22` |
| `%lle_achievements_raw%` | 已解锁成就数，纯数字 | `3` |
| `%lle_achievement_<id>%` | 单个成就状态 | `✓` / `✗` |

`%lle_achievement_<id>%` 的 `<id>` 见 [命令参考](Commands) 里的成就列表，例如 `%lle_achievement_first_word%`。未知 id 返回 `null`（交给其他扩展处理）。

### 连击与金币

| 占位符 | 返回 | 示例 |
|---|---|---|
| `%lle_streak%` | 当前连续签到天数 | `12` |
| `%lle_longest_streak%` | 答题连击峰值 | `25` |
| `%lle_coins_earned%` | 累计获得金币 | `3200` |

> `streak` 是签到连击，`longest_streak` 是答题连击，两者不是一回事。

### 赛季

| 占位符 | 返回 | 赛季关闭时 |
|---|---|---|
| `%lle_season%` | 当前赛季号 | 空串 |
| `%lle_season_days_left%` | 剩余天数 | 空串 |
| `%lle_season_rank%` | 赛季榜名次 | 空串 |

### 决斗与复习

| 占位符 | 返回 | 说明 |
|---|---|---|
| `%lle_duel_wins%` | 决斗胜场 | 首次读取时为空串，读到后填充 |
| `%lle_review_due%` | 待复习词数 | 当前恒为空串，见下方说明 |

## 给第三方插件做数值比较

这一节是给 AJLeaderboards / Autorank / ConditionalEvents 这类需要「读一个数字」的插件看的。

### 为什么要用 `_raw`

带符号的占位符没法做数值比较：

| 占位符 | 返回 | `parseDouble` / `parseInt` |
|---|---|---|
| `%lle_accuracy%` | `85.3%` | ✗ 失败 |
| `%lle_accuracy_raw%` | `85.3` | ✓ 成功 |
| `%lle_achievements%` | `3/22` | ✗ 失败 |
| `%lle_achievements_raw%` | `3` | ✓ 成功 |

所以做排行榜或条件判断时一律用 `_raw` 版本。

### `%lle_review_due%` 为什么是空的

这是个刻意的留空，不是没做完。

待复习词还是要查 `word_progress` 表，而 PAPI 的 `onRequest` 跑在主线程上——在主线程查库会让计分板刷新变成 tick 卡顿。现有代码里没有「只读缓存、miss 直接返回未知」的访问器，所以这个占位符诚实地空着。

空串在计分板上只是一个空位，不会误导任何人。 等访问器补上之后会改成真实数字。

## 隐私规则（重要）

玩家可以在个人设置里关掉两个开关，关掉后他人视角看到的占位符会被遮蔽。

### 两道门

| 开关 | 关掉后的效果 |
|---|---|
| 展示于广场（`showInSquare`） | 他人看到的所有占位符都变成隐私占位串（`rank` 例外，显示「未上榜」） |
| 展示学习结果（`showResults`） | 他人的成绩族占位符（`score` / `words` / `accuracy` / `sessions` / `correct` / `incorrect` / `achievements` / 及 `_raw` 别名）变成隐私占位串 |

本人查看自己的数据永远不受影响。

### 哪个占位符不受 `showResults` 约束

`%lle_streak%` 刻意不在成绩族里：它衡量的是「有没有每天来」，不透露任何答题对错。

### 建议

**计分板只对玩家本人解析 `%lle_*%`**。如果要做「查看别人」的功能，用 `%rel_lle_<params>%` 关系型入口——它会拿到真实的查看者身份，正确套用隐私门。

## 性能说明

### 缓存

占位符结果按 （玩家, 参数, 视角, 语言） 缓存 30 秒。计分板高频刷新不会持续查库。

### 名次与金币的特殊处理

`%lle_rank%` 和 `%lle_coins_earned%` 背后是数据库查询（名次是 `O(玩家数)` 的计数查询，5 万玩家实测 2.5 秒）。它们走的是异步补读：

1. 命中缓存 → 直接返回（零 IO）
2. 过期但有旧值 → 返回旧值，同时后台补读（stale-while-revalidate）
3. 从未读到过 → 返回空串，后台补读

所以第一次加载时名次那格会是空的，几秒后自动补上。 这是设计如此，不是 bug。

> 早期版本这里有个缺陷：名次每 30 秒会规律性空一次。现在返回旧值而不是空串，已经修掉了。

### 接 TAB 之类的高频刷新插件

TAB 默认每 500 毫秒刷新一次占位符。一块挂 20 人的 Tab 榜就是每秒 40 次解析，全在主线程。

虽然本插件的缓存能挡住数据库压力，但 500ms 刷新学习数据毫无意义（数据本来变化就慢）。建议给 `lle` 的占位符单独调高刷新间隔：

```yaml
# TAB 的 config.yml
placeholder-refresh-intervals:
  default-refresh-interval: 500
  "%lle_score%": 5000
  "%lle_rank%": 5000
  "%lle_words%": 5000
```

详见 [插件联动](Integrations)。

## 出错时的表现

| 情况 | 返回 |
|---|---|
| 未知占位符名 | `null`（遵守 PAPI 惯例，让其他扩展有机会解析） |
| 玩家数据还没加载 | `0` |
| 后台读取失败 | 空串（不编造数字），下轮重试 |

不会返回假数字。比如名次读失败时给空串而不是 `#0`——「不知道」和「第 0 名」是两件事。
