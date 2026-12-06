# 配置指南

[简体中文](Configuration) | [English](Configuration-EN)

主配置在 `plugins/LetsLearnEnglish/config.yml`，注释很详细（中文），大部分情况照着注释改就行。

## 改完要重载什么

`/lea reload` 覆盖大部分配置，但有一批键只在启动时读一次，改了必须重启。

### `/lea reload` 会重载的

- `config.yml` 的大部分段（含所有模块开关 `enabled`）
- `ai_config.yml` 的 `api-key`、`ai-chat.*`、场景文件
- `achievements-config.yml`
- `messages/zh.yml` 和 `messages/en.yml`（版本落后时合并式升级）
- `words/` 下所有词库
- GUI 布局与音效缓存
- 统计服务（`statistics-server.*`，reload 会重启 HTTP 服务）

### 必须重启才生效的

| 配置键 | 为什么 |
|---|---|
| `general.auto-save-interval` | 保存周期在排程时固定，reload 不重排 |
| `general.backup.enabled` / `.interval` / `.max-backups` | 备份任务只在启动时排程 |
| `general.check-updates` | 只在启动时决定是否联网检查 |
| `daily-reminder.reminder-hours` | 小时集合在排程时固化成常量 |
| `tts.enabled` / `tts.cache-days` / `tts.voicerss-api-key` | `TtsManager` 只在启动时构造一次 |
| `progress-system.leaderboard.update-interval` | 榜单刷新周期在排程时固定 |
| `word-system.review.intervals` / `.mastered-review-interval-days` | 复习间隔数组在构造时固化 |
| `database.*`（`type` / `sqlite.*` / `mysql.*`） | 数据库连接只在启动时建立 |

### 关得掉、开不回来的开关

这三个开关的定时任务只在启动时排程，所以「启动时是 `false`」意味着该任务根本没被排程，改回 `true` 也只在下次启动才生效。

| 开关 | 行为 |
|---|---|
| `daily-reminder.enabled` | 启动时开了 → reload 能关；启动时关了 → 必须重启才能开 |
| `word-system.review.enabled` | 同上 |
| `general.backup.enabled` | 更严格：只在启动时读一次，reload 改成 `false` 也停不掉已排程的备份任务 |

## 模块开关

关功能用开关，不要用权限（权限节点只覆盖少数管理/内容入口，见 [命令参考](Commands)）。下表的键都是点读式，reload 即生效；关掉不删数据，重新打开后玩家进度完整。

| 开关 | 关掉后 |
|---|---|
| `server.enabled` | 插件总开关，全部功能关闭 |
| `word-system.enabled` | 学习、复习、错题本 |
| `ai-chat.enabled` | AI 对话 |
| `social.enabled` | 广场动态与鼓励 |
| `duel.enabled` | 单词对决 |
| `checkin.enabled` | 签到 |
| `daily-challenges.enabled` | 每日挑战 |
| `progress-system.enabled` | 排行榜、成就、奖励 |
| `class-system.enabled` | 班级 |
| `onboarding.enabled` | 新手引导 |

## 经济配置

### 默认不发金币

```yaml
progress-system:
  rewards:
    types:
      money:
        enabled: false      # 默认关闭
        base-amount: 10.0
        combo-bonus: true
```

装 Vault 和真正发钱是两件事。发币要三道门同时为真——`progress-system.enabled`、`progress-system.rewards.enabled`、`progress-system.rewards.types.money.enabled`（前两道默认开）——并且 Vault 在线；答对题、签到、每日挑战、赛季结算都走这道门。

### 每日上限

```yaml
money:
  daily-cap: 500      # 每人每天最多拿 500 金币，0 = 不限制
```

防刷币。超过后答题照常，只是不发币，玩家会收到提示。

## 学习模式配置

```yaml
word-system:
  modes:
    spelling:
      enabled: true
      case-sensitive: false
    choice:
      enabled: true
      option-count: 4        # 钳位到 [2, 4]
    fill_blank:
      enabled: true
      show-first-letter: true
```

### 默认模式是 choice

无参 `/le word` 默认用 `choice`；`choice` 被关时按 `spelling` → `fill_blank` 回落，三个全关则返回 `word.no-modes-enabled`（提示玩家联系管理员）。

### 命名注意

填空模式的规范键名是 `fill_blank`（下划线），旧名 `fill-blank`（连字符）仍兼容读取，新名存在时优先。

## 复习系统

```yaml
word-system:
  review:
    enabled: true
    intervals: [1, 6, 24, 72, 168]    # 小时：1h/6h/1d/3d/7d
    mastery-threshold: 0.85            # 达此值标记为「已掌握」：只移出新词池，不影响复习队列
    mastered-review-interval-days: 30  # 走完全部间隔档后的低频复习周期，与掌握度无关
```

`intervals` 和 `mastered-review-interval-days` 改完必须重启（构造时固化）。

`mastery-threshold` 的含义：掌握度达到此值的词被标记为「已掌握」，**不再被抽进新学习会话的词池**，同时是 `PlayerWordLearnedEvent` 的跨阈判据。它**不影响复习队列**——复习到期完全由 `intervals` 档位 + `reviewCount` 推导：答对一个词后，1 小时后该复习；再过 6 小时；再过 24 小时……答错回到第一档；走完全部档位后进入 `mastered-review-interval-days` 低频池（这是 `reviewCount` 走到头的结果，与掌握度无关）。

## AI 对话

```yaml
ai-chat:
  enabled: true
  api-url: "https://api.deepseek.com/v1/chat/completions"
  max-tokens: 128
  daily-round-limit: 30    # 每人每天轮次上限，0 或负数 = 不限
```

API 密钥在单独的 `ai_config.yml`（不进版本控制，插件不会自动生成，要自己建）：

```yaml
api-key: "YOUR_API_KEY_HERE"    # 换成真实的 sk- 开头密钥
```

只有**空值、缺失、或字面量 `YOUR_API_KEY_HERE`** 会被识别为「未填写」：此时插件打 WARNING 并禁用 AI。像 `sk-your-key-here` 这类形似占位符的字符串会被当成**真 Key** 发出去，直到 DeepSeek 返回 401 才进入鉴权熔断——所以请务必换成真密钥，不要保留示例串。

### 不用 AI 就关掉

把 `ai-chat.enabled` 设为 `false` 后，`/le dialogue` 会被拒绝，其他功能不受影响，密钥文件不用删。

### 关于费用

按量计费（DeepSeek API）。每日轮次上限和冷却只是限速，配了就会花钱。

## 多子服时区一致性

多子服共用数据时：

1. 必须用 MySQL——SQLite 是单机文件，多服会互相覆盖
2. 所有子服的系统时钟必须一致

### 为什么

赛季窗口是「锚点日期 + 固定时长」纯函数推导的（本地日粒度），时区不一致会让赛季边界错位——A 服算今天第 30 天、B 服算第 31 天，最坏是一服多发一次奖励、另一服空季；复习到期时间也会算错。

### 怎么保证

```bash
# 检查时区
timedatectl

# 应该看到同一个时区，且 NTP 同步开启
#   Time zone: Asia/Shanghai (CST, +0800)
#   System clock synchronized: yes
```

多子服的 `config.yml` 里 `season.anchor-date` 必须完全相同；改 `duration-days` 或 `anchor-date` 要所有子服同步改、同时 reload。

代理网络的完整部署（入站签名、`proxy.server-name`、回环去重、跨服缓存限制）见 [Velocity 多子服](Velocity)。

## 数据库

### SQLite（默认）

零配置。文件在 `plugins/LetsLearnEnglish/playerdata.db`。

**手工备份必须停服**——WAL 模式下只拷 `.db` 会漏掉未合并的事务。见 [更新与维护](Maintenance)。

### MySQL

```yaml
database:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: letslearnenglish
    username: youruser
    password: yourpassword
    table-prefix: "lle_"
```

JDBC 驱动已 shade 进插件 JAR，不需要另外装。

**改 `database.*` 必须重启**（连接只在启动时建立）。

## 统计面板

```yaml
statistics-server:
  enabled: false            # 默认关闭
  bind-address: "127.0.0.1" # 只允许本机
  port: 8080
  ip-whitelist:               # 支持 CIDR
    - "127.0.0.1"
    - "192.168.1.0/24"        # 默认值里的内网示例段
  auth:
    username: "admin"
    password: "changeme"    # ← 改掉！
  cache-seconds: 120
```

### 要暴露公网前必须做

1. 改掉默认密码（`changeme` 是明文）
2. 确认 `ip-whitelist` 只包含你信任的网段
3. 最好放在反向代理后面加 HTTPS

### 缓存为什么是 120 秒

面板每次刷新要跑 6 条聚合读取（5 条计数 + 1 组 7 天曲线，后者内部含 2 条 SQL，合计 7 条语句）。其中「被玩家答过的不同单词数」在 5 万玩家库上约 4.8 秒，5 条计数合计约 5.5 秒（7 天曲线另计）。这些查询全程持数据库唯一连接锁——不缓存就等于每 60 秒让全服数据库操作排队 5 秒多。

## 语言文件

`messages/zh.yml` 和 `messages/en.yml`。

### 改了会被保留

插件升级时会合并式升级语言文件：保留你改过的取值、补齐新键、保留废弃键、升级前生成 `.bak` 快照。升级不会覆盖你的文案。

### 版本号别乱动

两个文件头部的 `config-version` 是合并闸门的依据。改文案不用动它，只有加了新键才需要（那是插件作者做的事）。

## 完整默认配置

默认配置 850 行以上，全带中文注释，以 `plugins/LetsLearnEnglish/config.yml` 为准。

关键段的注释里通常写明了「为什么这样设计」，遇到想改的地方先读注释。
