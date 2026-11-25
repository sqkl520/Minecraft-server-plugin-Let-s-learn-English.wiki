# 命令参考

[简体中文](Commands) | [English](Commands-EN)

分两组：玩家用的 `/le`，管理员用的 `/lea`。

---

## 一句话先说清权限

**`/le` 一族没有权限门**，所有玩家默认都能用。要关功能请用 `config.yml` 里的**模块开关**（`word-system.enabled` / `duel.enabled` 等）。

整张玩家命令表里真正受权限节点控制的只有两行：`/le load_scenario` 和 `/le duel cancel`。

在 LuckPerms 里给玩家配 `letslearnenglish.*` 节点**不会有任何效果**——那些功能本来就没检查过权限。

> 早期版本的文档让人配 `letslearnenglish.use` / `.word.*` / `.dialogue.*` / `.progress.*` 四个节点。**这四个节点从未被代码检查过**，已在 R12 移除。如果你配过，可以安全删掉——删与不删行为完全一致。

---

## 玩家命令 `/le`

别名：`/learnenglish`、`/learn`、`/english`

### 学习

| 命令 | 说明 |
|---|---|
| `/le` 或 `/le menu` | 打开主菜单 |
| `/le word` | 打开词库选择界面 |
| `/le word <词库名>` | 直接开始答题 |
| `/le word <词库名> <模式>` | 指定模式开始答题 |
| `/le review` | 查看待复习单词并开始复习 |
| `/le wrong` | 查看错题本（答错 3+ 次的词） |

**答题模式**：

| 参数 | 模式 | 玩法 |
|---|---|---|
| `spelling` | 拼写 | 看中文，输入英文单词 |
| `choice` | 选择 | 看中文，从 4 个选项里选（**无参时的默认**） |
| `fill_blank` | 填空 | 看英文句子，填入缺失的词 |

> 旧名 `fill-blank`（连字符）仍然兼容读取。

**词库名**：`beginner` / `intermediate` / `advanced`

```bash
/le word beginner choice        # 初级词库，选择题
/le word intermediate spelling  # 中级词库，拼写
```

### AI 对话

| 命令 | 说明 |
|---|---|
| `/le dialogue` | 打开场景选择 |
| `/le dialogue <场景名>` | 直接开始该场景对话（再执行一次退出） |
| `/le history` | 查看对话历史与 AI 点评 |
| `/le save_scenario <名称>` | 把当前对话导出成分享码 |
| `/le load_scenario <编码>` | 导入别人分享的场景码 |

**内置场景**：`airport`（机场值机）、`restaurant`（餐厅点餐）、`shopping`（购物）、`hotel`（酒店入住）、`hospital`（医院就诊）、`free_talk`（自由对话）

```bash
/le dialogue restaurant
```

### 数据与社交

| 命令 | 说明 |
|---|---|
| `/le progress` 或 `/le profile` | 查看自己的主页 |
| `/le profile <玩家名>` | 查看他人主页（对方隐身则被拒） |
| `/le stats` | 同上，打开个人主页 GUI |
| `/le stats <玩家名>` | **纯文本**战绩（可在控制台执行，见下） |
| `/le leaderboard` | 排行榜 |
| `/le challenge` | 今日挑战进度 |
| `/le square [模式]` | 英语广场（`feed` / `weekly` / `monthly` / `alltime` / `all`） |
| `/le duel <玩家名>` | 发起单词对决 |
| `/le duel accept` | 接受对决邀请 |
| `/le duel quit` | 退出对局 |
| `/le checkin` | 每日签到 |
| `/le season` | 查看当前赛季与排名 |
| `/le class` | 查看我的班级与班级榜 |
| `/le guide` | 新手引导进度 |
| `/le help` | 帮助 |

---

## `/le stats <玩家名>`（控制台可执行）

这条命令和别的**不一样**——它是纯文本输出、无 GUI、**支持控制台调用**。

### 为什么会有它

服主想通过 QQ 机器人让玩家查战绩。机器人是以**控制台身份**执行命令的，而普通的 `/le stats` 是开 GUI——控制台既开不了界面，GUI 内容也回传不到 QQ 群。

所以单独做了这条纯文本路径。

### 用法

```
/le stats Steve
```

输出形如：

```
===== Steve 的学习战绩 =====
学习总分: 12480
答对 / 答错: 1032 / 178
正确率: 85.3%
学习会话: 42
成就: 3/22
```

**不带颜色码**（QQ 侧显示 `§6` 是乱码）。

### 隐私

玩家查他人的时候，如果对方关掉了「展示于广场」或「展示学习结果」，会看到：

```
===== Steve 的学习战绩 =====
该玩家已隐藏战绩
```

**控制台查不受这两道门限制**——否则服主自己都查不了。

### 与 `/le stats`（无参）的区别

| | `/le stats` | `/le stats <玩家名>` |
|---|---|---|
| 输出 | 打开个人主页 GUI | 纯文本 |
| 控制台 | ✗ 拒绝 | ✓ 可用 |
| 参数 | 无 | 必须 1 个玩家名 |

**无参形式一字未改**，仍然是打开 GUI。

---

## 管理员命令 `/lea`

别名：`/learnadmin`

| 命令 | 说明 | 权限 |
|---|---|---|
| `/lea reload` | 热重载配置、AI 段、词库、语言文件、音效、统计服务 | `admin` |
| `/lea info` | 查看版本、兼容性、数据库类型 | `admin` |
| `/lea export` | 导出在线玩家数据为 CSV（落 `exports/`） | `admin` |
| `/lea reset <玩家名>` | 重置玩家数据（两段式确认） | `admin` |
| `/lea exportwordbank <难度>` | 导出词库 YAML | `admin` |
| `/lea importwordbank <文件>` | 导入词库 YAML | `admin` |
| `/lea broadcast <消息>` | 跨子服广播（需 Velocity / BungeeCord） | `admin` |
| `/lea duel cancel <玩家名>` | 强制解散对局（不判胜负） | `admin` |
| `/lea report <玩家\|all> [周期]` | 生成家长/老师报告（TXT） | `report` 或 `admin` |
| `/lea class create\|delete\|add\|remove\|list` | 班级管理 | `admin` |
| `/lea ignore-update` | 忽略本次启动的更新提醒 | `admin` |
| `/lea help` | 管理命令帮助 | `admin` |

### 重置玩家数据是两段式

```
/lea reset Steve           # 第一次：只出确认提示
/lea reset Steve confirm   # 第二次：真正执行
```

防手滑。

### 报告命令

```
/lea report Anna week      # Anna 的本周报告
/lea report Anna lastweek  # 上周
/lea report Anna 30d       # 最近 30 天
/lea report all            # 全服批量对比（上限 50 人，超出会标注截断）
```

报告落 `plugins/LetsLearnEnglish/exports/reports/`，是给家长/老师看的 TXT。

> **`/lea report` 可以单独授权给老师**，不含 reset / reload / broadcast 等危险能力。这是 `letslearnenglish.report` 节点存在的意义。

---

## 权限节点

**只有三个节点，没有第四个。**

| 节点 | 管什么 | 默认 |
|---|---|---|
| `letslearnenglish.admin` | `/lea` 全部子命令（`report` 除外）、`/le duel cancel`、场景页的「刷新 API 密钥」 | OP |
| `letslearnenglish.scenario.import` | `/le load_scenario`、个人场景管理 | OP |
| `letslearnenglish.report` | `/lea report` | OP |

这份表和代码里的 `hasPermission` 调用**双向一一对应**，由 `PermissionContractLintTest` 钉死——声明了不检查、或者检查了没声明，测试都会变红。

### LuckPerms 配置

```
# 管理员
/lp user Admin permission set letslearnenglish.admin true

# 老师：只发报告
/lp user Teacher permission set letslearnenglish.report true

# 内容作者：导入场景
/lp user Steve permission set letslearnenglish.scenario.import true

# 整组
/lp group admin permission set letslearnenglish.admin true
/lp group teacher permission set letslearnenglish.report true
```

**玩家功能不需要授任何权限。**

---

## 模块开关

想关掉某个功能，改 `config.yml` 里的开关，**不是权限**：

| 开关 | 关掉后 |
|---|---|
| `server.enabled` | 整个插件功能关闭（总开关） |
| `word-system.enabled` | 单词学习、复习、错题本全部拒绝 |
| `ai-chat.enabled` | AI 对话全部拒绝 |
| `social.enabled` | 广场动态、鼓励按钮隐藏 |
| `duel.enabled` | 对决入口隐藏、新邀请不受理 |
| `checkin.enabled` | 签到拒绝（连击数据保留） |
| `daily-challenges.enabled` | 每日挑战不分配 |
| `progress-system.enabled` | 排行榜、成就、奖励全关 |
| `class-system.enabled` | 班级功能关闭 |
| `onboarding.enabled` | 新手引导关闭 |

这些都是**点读**的，`/lea reload` 后立即生效，不用重启。

> 关掉功能**不会删数据**。重新开启后玩家的进度、成就、连击都还在。

---

## Tab 补全

`/le` 和 `/lea` 都支持 tab 补全。补全候选会**按模块开关和权限过滤**——关掉的功能不会出现在候选里，没权限的子命令也不会。

答题模式的补全顺序固定为 `spelling` → `choice` → `fill_blank`。
