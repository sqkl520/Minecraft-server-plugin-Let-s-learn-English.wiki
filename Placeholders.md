# 占位符

[简体中文](Placeholders) | [English](Placeholders-EN)

装 [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) 之后，本插件注册 `lle` 扩展，可以在计分板、Tab 栏、全息字等处显示学习数据。用 `/papi list` 确认 `lle` 在列表里就说明接上了。

## 占位符全表

### 学习数据

| 占位符 | 返回 | 示例 |
|---|---|---|
| `%lle_score%` | 学习总分 | `12480` |
| `%lle_words%` | 累计答对题次（与 `%lle_correct%` 同值；重复答对同一个词会重复计数，不是去重单词数） | `1032` |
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

`<id>` 取自 `Achievement` 枚举的 id，共 22 个：`first_word` `words_25` `words_100` `words_500` `perfect_session` `spelling_master` `streak_3` `streak_10` `daily_streak_3` `daily_streak_7` `sessions_10` `sessions_50` `coins_500` `coins_5000` `ai_chat_10` `ai_chat_50` `review_streak_7` `wrong_book_cleared` `accuracy_90` `duel_first_win` `helpful` `study_days_30`。例如 `%lle_achievement_first_word%`。未知 id 返回 `null`，交给其他扩展处理。

### 连击与金币

| 占位符 | 返回 | 示例 |
|---|---|---|
| `%lle_streak%` | 最后一次签到时记录的连续天数（断签后不会自动归零，直到下次签到才写成 1） | `12` |
| `%lle_longest_streak%` | 答题连击峰值 | `25` |
| `%lle_coins_earned%` | 累计获得金币 | `3200` |

`streak` 是签到连击，`longest_streak` 是答题连击，两者不是一回事。

`%lle_streak%` 有一个已知滞后：它直读 `checkin_data.streak_count`，不拿同一行的 `last_checkin_date` 做有效性判定，也没有任何后台任务在断签后归零（归零只发生在下一次签到的 `streakBroken` 分支）。所以玩家停学 20 天后，它仍显示停学前的旧值。家长报表侧已改用 `ReportRepository.effectiveStreak` 口径（最后签到非今天/昨天即视为 0），PAPI 侧尚未收口。

### 赛季

| 占位符 | 返回 | 赛季关闭时 |
|---|---|---|
| `%lle_season%` | 当前赛季号 | 空串 |
| `%lle_season_days_left%` | 剩余天数 | 空串 |
| `%lle_season_rank%` | 赛季榜名次 | 空串 |

`%lle_season_rank%` 的名次只覆盖内存快照的前 50 名（`SeasonManager.CACHE_LIMIT`）：`getRankOf` 只在快照里查找，未命中一律返回 -1，渲染成「未上榜」——所以实际排在第 51 名及以后的人**即使真的在榜也会显示未上榜**。该快照由每 `progress-system.leaderboard.update-interval` 秒（默认 300）一次的异步班车刷新。首次填充不靠这个班车：启服的赛季结算扫描收尾时会立刻刷一次，所以快照在开服几秒内就位；只有赛季未启用、或那次预热失败时，快照才会长时间为空。

`%lle_rank%`（总榜）走的是 `COUNT(*)` 口径，不受 50 名上限和快照刷新周期影响。两者虽然都叫「名次」，语义不同。

### 决斗与复习

| 占位符 | 返回 | 说明 |
|---|---|---|
| `%lle_duel_wins%` | 决斗胜场 | 首次读取时为空串，读到后填充 |
| `%lle_review_due%` | 待复习词数 | 纯数字；未知时为空串，边界见下文 |

## 给第三方插件做数值比较

AJLeaderboards / Autorank / ConditionalEvents 这类插件要的是一个能 parse 的数字，带符号的占位符过不去：

| 占位符 | 返回 | `parseDouble` / `parseInt` |
|---|---|---|
| `%lle_accuracy%` | `85.3%` | ✗ 失败 |
| `%lle_accuracy_raw%` | `85.3` | ✓ 成功 |
| `%lle_achievements%` | `3/22` | ✗ 失败 |
| `%lle_achievements_raw%` | `3` | ✓ 成功 |

做排行榜或条件判断时一律用 `_raw` 版本。

## 空串代表什么

空串是「还不知道」，不是「没有」。空串在计分板上只是一个空位，下一轮刷新就填上；插件不会拿假数字占位，因为「不知道」和「第 0 名」是两件事。

| 情况 | 返回 |
|---|---|
| 未知占位符名 | `null`（遵守 PAPI 惯例，让其他扩展有机会解析） |
| 玩家数据还没加载 | `0` |
| 名次 / 金币读取失败 | 空串（不编造数字），下轮重试 |
| 决斗胜场读取失败 | 空串（未知），15 秒后退避重试 |
| `streak` / `longest_streak` 读库异常 | `0` |

### `%lle_review_due%` 的取值与边界

返回待复习词数，是一个纯数字（例如 `7`）。`0` 表示「查过了，确实没有到期的词」，是一个确定的结论。空串表示「还不知道」，来源有四类：① 本次会话的进度读取失败（`isStatsUnloaded`，内存是空壳）；② 复习数据未完整读过（从未载入 / 已下线 / reload 后由写路径把空表建回来——按 `reviewProgressReadComplete` 判定，不只看 map 在不在）；③ 运行时半初始化（reload 拆解中 `wordManager` 或 `reviewScheduler` 为 null）；④ 玩家 UUID 缺失（防御性判据，正常调用链不会出现）。

取值本身只读内存（两张复习 map，零 SELECT），所以计算这一步不查库。但整条解析链在它之前还有一次隐私门读取 `loadProfileSettingsForDisplay`，隐私缓存 miss 时同步 SELECT 一行 `player_profiles`，而离线目标必然 miss（退服时删键）。所以放在计分板上刷新**不等于**零查库：一块挂 20 个离线玩家的全息字，每个目标最多每 30 秒查一次——非空结果会进外层 30 秒缓存，所以并不是每 tick 都查；刷新间隔低于 30 秒时，多出来的次数都命中缓存。

**多子服共享同一个 MySQL 时，这个数字没有可靠上限。** 另一台服的复习不会回流到本服内存，而玩家数据的载入只补缺失的词、不覆盖已有的词。

**收敛点是 `/lea reload`，不是重进服。** reload 会 `clearCache()` 清空整张 map 再从库重建，因此重载确实会让它收敛到库里的值。重进服反而是**发散点**——退服时的全量落盘会把本服内存里的旧 `last_review_time` UPSERT 回库，覆盖掉别的子服刚写入的值，rejoin 读回的是本服旧值。

期间数字可能偏大（别的服刚复习过的词在本服仍算到期），也可能偏小（别的服新学的词本服还不知道）。只看数据源，它在单服下是即时准确的；但**展示层还有一层 30 秒外层缓存**（非空即缓存），所以玩家眼里的数字最坏滞后 30 秒。

**它受 `showResults` 门禁约束**：非本人查看且目标关掉了「展示学习结果」时，读到的是隐私占位串而不是真实词数。待复习词数透露「学过多少词、进度到哪」，与 `words` 同族。

## 隐私规则

玩家可以在个人设置里关掉两个开关，关掉后他人视角看到的占位符会被遮蔽。通过关系型入口以本人身份查看时不受影响（普通入口的例外情况见下文）。

**隐私开关的翻转最长有 30 秒生效延迟。** 外层缓存的键是 `玩家|参数|本人或他人|语言`，**不含目标的隐私位**，所以翻转前已经算好并缓存的值会在剩余 TTL 内继续供应——收窄（打开→关闭）和放开（关闭→打开）两个方向都是。这不是 `review_due` 独有：整条解析链上所有被外层缓存的占位符共享这个窗口。

| 开关 | 关掉后的效果 |
|---|---|
| 展示于广场（`showInSquare`） | 他人看到的占位符都变成隐私占位串（`rank` / `season_rank` 例外，显示「未上榜」；`season` / `season_days_left` 是服务器级状态，不受影响） |
| 展示学习结果（`showResults`） | 他人的成绩族占位符（`score` / `words` / `accuracy` / `sessions` / `correct` / `incorrect` / `achievements` / `longest_streak` / `duel_wins` / `review_due`、`achievement_<id>` 及 `_raw` 别名）变成隐私占位串 |

`%lle_streak%` 刻意不在成绩族里：它衡量的是「有没有每天来」，不透露任何答题对错。

`%lle_coins_earned%` 还有第三道门：只给本人看。非本人查看时无论两个开关开没开，一律返回隐私占位串。

### 计分板上的「本人」

普通的 `%lle_*%` 拿不到查看者身份，PAPI 只回传目标玩家，所以本插件一律按「非本人」处理（fail-closed）。这意味着玩家自己计分板上的 `%lle_score%` 也会被自己的隐私开关挡掉，`%lle_coins_earned%` 则恒显示隐私占位串。

要让玩家看到自己的真实数据，用关系型入口 `%rel_lle_<params>%`——它拿到真实的查看者身份，`viewer == target` 时才判定为本人。做「查看别人」的功能同样走这个入口，隐私门才会正确套用。

## 性能

### 缓存

占位符结果按 （玩家, 参数, 视角, 语言） 缓存 30 秒。计分板高频刷新不会持续查库。金币不走这层缓存，它自己缓存 60 秒（见下节）。

### 名次与金币的异步补读

`%lle_rank%` 和 `%lle_coins_earned%` 背后是数据库查询（名次是 `O(玩家数)` 的计数查询，5 万玩家实测 2.5 秒），所以取值本身走异步补读：命中就返回，没命中返回空串，后台读回来填上。

要注意「调用线程一次也不碰库」只对取值成立，不是整条链。每次解析开头都会读一次目标的隐私设置 `loadProfileSettingsForDisplay`，这个缓存对离线玩家必然 miss，miss 时同步 SELECT 一行 `player_profiles`，且刻意不写缓存。所以离线目标的占位符每次刷新仍有一次主线程查库。`coins_earned` 不进 30 秒外层缓存，所以它每次都会走到这条路径。

名次在「过期但还有旧值」时先返回旧值再后台刷新（stale-while-revalidate），金币没有这一步——过期就直接返回空串。名次多这一步是因为它的查询慢，每 30 秒空一格是玩家看得见的故障；金币只是一次普通单列查询，空一格的代价可以接受。

所以第一次加载时名次那格会是空的，几秒后自动补上。这是设计如此，不是 bug。

> 早期版本这里有个缺陷：名次每 30 秒会规律性空一次。现在返回旧值而不是空串，已经修掉了。

### 接 TAB 之类的高频刷新插件

TAB 默认每 500 毫秒刷新一次占位符。一块挂 20 人的 Tab 榜就是每秒 40 次解析，全在主线程。

本插件的缓存能挡住数据库压力，但 500ms 刷新学习数据毫无意义（数据本来变化就慢）。建议给 `lle` 的占位符单独调高刷新间隔：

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
| 名次 / 金币读取失败 | 空串，下轮重试 |
| 决斗胜场读取失败 | 空串（未知），15 秒后退避重试 |

决斗胜场走三态读面（`getDuelStatsWithStatus`）：查询失败时返回「未知」而不是 `0`，15 秒后退避重试。只有查过了、确实一场没赢，才渲染成 `0`。

**名次与金币读失败给空串而不是 `#0`**——「不知道」和「第 0 名」是两件事。

**但成就族与 PlayerStats 族目前还会发假 0：** 读库失败时 `getUnlockedCount` 返回 `0`（渲染成 `0/22`、`✗`），`loadPlayerData` 把四字段全 0 的空壳塞进缓存（渲染成 `0` / `0.0%`）。这两族在 PAPI 侧没有接 `isStatsUnloaded` 判别——仓库其它出口（`DataExporter`、`/le stats` 命令）都专门拦了这种假 0，PAPI 侧是已知的缺口。
