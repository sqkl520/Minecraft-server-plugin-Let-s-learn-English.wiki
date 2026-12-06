# 命令参考

[简体中文](Commands) | [English](Commands-EN)

## 权限先说明

玩家功能基本没有权限门，所有玩家默认都能用；要关功能请用 `config.yml` 里的模块开关（见文末「模块开关」）。玩家命令里真正检查权限的只有两条：`/le load_scenario`（需 `letslearnenglish.scenario.import`）和 `/le duel cancel`（需 `letslearnenglish.admin`）。

早期文档让人配的 `letslearnenglish.use` / `.word.*` / `.dialogue.*` / `.progress.*` 四个节点从未被代码检查过，后来被移除了——配了也无效，可以安全删掉。

## 玩家命令 `/le`

命令 `/learnenglish`，别名 `/le`、`/learn`、`/english`

### 学习

| 命令 | 说明 |
|---|---|
| `/le` 或 `/le menu` | 打开主菜单 |
| `/le word` | 打开词库选择界面 |
| `/le word <词库名>` | 直接开始答题 |
| `/le word <词库名> <模式>` | 指定模式开始答题 |
| `/le review` | 查看待复习单词并开始复习 |
| `/le wrong` | 查看错题本（答错 3+ 次的词） |

答题模式：

| 参数 | 模式 | 玩法 |
|---|---|---|
| `spelling` | 拼写 | 看中文，输入英文单词 |
| `choice` | 选择 | 看中文，从 4 个选项里选（无参时的默认） |
| `fill_blank` | 填空 | 看英文句子，填入缺失的词 |

词库名：`beginner` / `intermediate` / `advanced`；无参 `/le word` 默认 `choice`，`choice` 被关时按 `spelling` → `fill_blank` 回落。

### AI 对话

| 命令 | 说明 |
|---|---|
| `/le dialogue` | 打开场景选择 |
| `/le dialogue <场景名>` | 直接开始该场景对话（再执行一次退出）；多余参数被忽略 |
| `/le history` | 查看对话历史与 AI 点评 |
| `/le save_scenario <名称>` | 把当前对话导出成分享码；多余参数被忽略 |
| `/le load_scenario <编码>` | 导入别人分享的场景码（需 `scenario.import`）；多余参数被忽略 |

内置场景：

| 场景名 | 内容 |
|---|---|
| `village_trade` | 村庄交易 |
| `enchanting` | 附魔台 |
| `nether_trip` | 下界探险 |
| `building` | 建造小屋 |
| `restaurant` | 村庄餐厅 |
| `free_talk` | 自由对话 |

### 数据与社交

| 命令 | 说明 |
|---|---|
| `/le progress` 或 `/le profile` | 查看自己的主页 |
| `/le profile <玩家名>` | 查看他人主页（仅能查在线玩家；对方隐身则被拒；多余参数被忽略）。离线玩家请用 `/le stats <玩家名>`（走 `player_data` 名册） |
| `/le stats` | 同上，打开个人主页 GUI |
| `/le stats <玩家名>` | 纯文本战绩（控制台也可执行，见下） |
| `/le leaderboard` | 排行榜 |
| `/le challenge` | 今日挑战进度 |
| `/le square [模式]` | 英语广场（`feed` / `weekly` / `monthly` / `alltime` / `all`；非法值与多余参数都被忽略，落默认页） |
| `/le duel <玩家名>` | 发起单词对决 |
| `/le duel accept` | 接受对决邀请 |
| `/le duel quit` | 退出对局 |
| `/le duel gui` | 重开当前对局界面 |
| `/le duel cancel <玩家名>` | 强制解散对局（需 `admin`，不判胜负） |
| `/le checkin` | 每日签到 |
| `/le season` | 查看当前赛季与排名 |
| `/le class` | 查看我的班级与班级榜（需开启 `class-system.enabled` 与 `season.enabled`，且当前赛季已开启——`season.anchor-date` 不晚于今天，否则赛季整体休眠） |
| `/le guide` | 新手引导进度 |
| `/le help` | 帮助 |

## `/le stats <玩家名>`（控制台可执行）

无参的 `/le stats` 打开个人主页 GUI，只有玩家能用；带上玩家名则输出纯文本，控制台 / QQ 机器人同样可执行。输出不带颜色码，方便机器人原样转发。

```text
/le stats Steve
```

```text
===== Steve 的学习战绩 =====
总学习分: 12480
答对: 1032 题
答错: 178 题
正确率: 85.3%
学习次数: 42
已解锁成就: 3/22
```

### 隐私

玩家查他人时，对方若关闭了「展示于广场」或「展示学习结果」，只会得到一行：

```text
Steve 已关闭成绩公开，无法查看其战绩。
```

控制台（含 QQ 机器人）**同样**受这两道门限制。`viewerId` 只在发送者是玩家时才有值，控制台恒为 null，所以 `selfView` 恒为 false——只要目标玩家关掉了任一开关，控制台和 QQ 机器人也会收到「已隐藏」。

> 这是当前实现的真实行为。`LearnCommand` 里的 javadoc 写的是「控制台刻意不套这两道门」，与代码不符；若要兑现那个意图，应改代码加 `sender instanceof Player` 守卫，而不是改文档。

## 管理员命令 `/lea`

命令 `/learnadmin`，别名 `/lea`

| 命令 | 说明 | 权限 |
|---|---|---|
| `/lea reload` | 热重载配置、AI 段、词库、语言文件、音效、统计服务 | `admin` |
| `/lea info` | 查看版本、兼容性、数据库类型 | `admin` |
| `/lea diagnose [save]` | 自检：打印实际生效的开关与运行时状态；`save` 另存 `exports/diagnose-<时间戳>.txt` | `admin` |
| `/lea export` | 导出在线玩家数据为 CSV（落 `exports/`） | `admin` |
| `/lea reset <玩家名>` | 重置玩家数据（两段式确认） | `admin` |
| `/lea exportwordbank <难度>` | 导出词库 YAML | `admin` |
| `/lea importwordbank <文件>` | 导入词库 YAML | `admin` |
| `/lea broadcast <消息>` | 跨子服广播（需 Velocity / BungeeCord） | `admin` |
| `/lea duel cancel <玩家名>` | 强制解散对局（不判胜负） | `admin` |
| `/lea report <玩家\|all> [周期]` | 生成家长/老师报告（TXT） | `report` 或 `admin` |
| `/lea class create\|delete\|add\|remove\|list` | 班级管理 | `admin` |
| `/lea ignore-update` | 忽略本次启动的更新提醒（仅玩家可执行，控制台执行会回 `admin.player-only`） | `admin` |
| `/lea help` | 管理命令帮助 | `admin` |

### 重置玩家数据

```text
/lea reset Steve           # 第一次：只出确认提示
/lea reset Steve confirm   # 第二次：真正执行
```

### 报告命令

```text
/lea report Anna week      # Anna 的本周报告
/lea report Anna lastweek  # 上周
/lea report Anna 30d       # 最近 30 天
/lea report all            # 全服批量对比（上限 50 人，超出会标注截断）
```

报告落 `plugins/LetsLearnEnglish/exports/reports/`。

报告默认**不受**玩家隐私开关约束：`report.respect-privacy` 出厂为 `false`，所以持 `letslearnenglish.report` 的老师/家长代表能读到隐身玩家的完整学习数据与错题（监护通道，权限即同意边界）。需要尊重 `showInSquare` 就把它设为 `true`——届时光标在隐身玩家上的单报会被拒发、批量报告也会跳过他们。

## 权限节点

| 节点 | 管什么 | 默认 |
|---|---|---|
| `letslearnenglish.admin` | `/lea` 除 `report` 外的全部子命令、`/le duel cancel` | OP |
| `letslearnenglish.ai.reload` | 场景页的「刷新 API 密钥」按钮（重载 `ai_config.yml` 与场景文件，不含其他管理能力） | OP |
| `letslearnenglish.scenario.import` | `/le load_scenario`、个人场景管理 | OP |
| `letslearnenglish.report` | `/lea report`（可单独授给老师，不含 reset / reload / broadcast 等危险能力） | OP |

`admin` 与 `ai.reload` 是两个独立节点，刷新按钮只认后者；只授 `admin` 时点不动它，需要就单独给。

### LuckPerms 配置

```text
# 管理员
/lp user Admin permission set letslearnenglish.admin true

# 老师：只发报告
/lp user Teacher permission set letslearnenglish.report true

# 内容作者：导入场景
/lp user Steve permission set letslearnenglish.scenario.import true

# 运营：只能刷新 AI 密钥，不能动其他配置
/lp user Ops permission set letslearnenglish.ai.reload true
```

整组授权同理，把 `user <玩家名>` 换成 `group <组名>`。

## 模块开关

想关掉某个功能，改 `config.yml` 里的开关，不是权限：

| 开关 | 关掉后 |
|---|---|
| `server.enabled` | 整个插件功能关闭（总开关）。关闭时 `/le` 与 `/lea` 全部子命令拒绝，**唯 `/lea reload` 保留**（仍需 `admin`）：改回 `true` 后执行它即恢复，无需重启 |
| `word-system.enabled` | 单词学习、复习、错题本全部拒绝 |
| `ai-chat.enabled` | AI 对话入口拒绝（`/le dialogue`、开场白、进行中会话结束）；`/le history` 等只读历史的入口不受此门 |
| `social.enabled` | 广场动态、鼓励按钮隐藏 |
| `duel.enabled` | 对决入口隐藏、新邀请不受理 |
| `checkin.enabled` | 签到拒绝（记录保留，停用期间连续签到会断） |
| `daily-challenges.enabled` | 每日挑战不分配 |
| `progress-system.enabled` | 排行榜、成就、奖励全关 |
| `report.enabled` | `/lea report` 拒绝 |
| `season.enabled` | 赛季榜、`/le season`、赛季奖励全关 |
| `class-system.enabled` | 班级功能关闭 |
| `onboarding.enabled` | 新手引导关闭 |

`class-system.enabled` 与 `season.enabled` 出厂默认 `false`（运营功能，要用得手动打开），其余默认 `true`。

改完执行 `/lea reload` 立即生效，不用重启。关掉功能不会删数据，重新开启后进度、成就仍在；例外是 `checkin.enabled`，停用期间连续签到会自然断签。

## Tab 补全

`/le` 和 `/lea` 都支持 tab 补全。

`/le` 的一级子命令只按前缀匹配，不看模块开关——`word-system.enabled=false` 时敲 `/le w<TAB>` 仍会补出 `word`。按开关过滤的只有答题模式候选（被关的模式不出现）；`/le duel` 的 `cancel` 只对 `admin` 显示。

`/lea` 侧按权限过滤：只有 `report` 权限的人看不到其他子命令名，参数补全对其他情况一律返回空。关闭态（`server.enabled: false`）下 `/lea` 只补出 `reload`，且仅对 `admin` 可见。
