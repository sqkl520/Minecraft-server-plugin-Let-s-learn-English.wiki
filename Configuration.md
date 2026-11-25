# 配置指南

[简体中文](Configuration) | [English](Configuration-EN)

主配置在 `plugins/LetsLearnEnglish/config.yml`，注释很详细（中文），大部分情况照着注释改就行。

这个页面只讲**容易踩坑的地方**和**改完不生效怎么办**。

---

## 一、改完要重载什么

大部分配置改完执行 `/lea reload` 就生效，**但有一批键只在启动时读一次，必须重启**。

### `/lea reload` 会重载的

- `config.yml` 的大部分段（含所有模块开关 `enabled`）
- `ai_config.yml` 的 `api-key`、`ai-chat.*`、场景文件
- `achievements-config.yml`
- `messages/zh.yml` 和 `messages/en.yml`（含版本落后时的**合并式**升级）
- `words/` 下所有词库
- GUI 布局与音效缓存
- 统计服务（`statistics-server.*`，reload 会重启 HTTP 服务）

### 必须重启才生效的（重要）

| 配置键 | 为什么 |
|---|---|
| `general.auto-save-interval` | 保存任务的周期在排程时固定，reload 不重排 |
| `general.backup.enabled` / `.interval` / `.max-backups` | 备份任务只在启动时排程 |
| `general.check-updates` | 只在启动时决定是否联网检查 |
| `daily-reminder.reminder-hours` | 小时集合在排程时固化成常量 |
| `tts.enabled` / `tts.cache-days` / `tts.voicerss-api-key` | `TtsManager` 只在启动时构造一次 |
| `progress-system.leaderboard.update-interval` | 榜单刷新周期在排程时固定 |
| `word-system.review.intervals` / `.mastered-review-interval-days` | 复习间隔数组在构造时固化 |
| `database.*`（`type` / `sqlite.*` / `mysql.*`） | 数据库连接只在启动时建立 |

### 关得掉、开不回来的开关

这几个开关有个共同特征：**启动时是 `false` 的话，改回 `true` 必须重启**（因为任务根本没被排程）。

| 开关 | 行为 |
|---|---|
| `daily-reminder.enabled` | 启动时开了 → reload 能关；启动时关了 → 必须重启才能开 |
| `word-system.review.enabled` | 同上 |
| `general.backup.enabled` | **更严格**：只在启动时读一次，reload 改成 `false` 也停不掉已排程的备份任务 |

---

## 二、模块开关

用开关关功能，**不要用权限**（权限门只管三个管理节点，见 [命令参考](Commands)）。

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

都是点读的，reload 立即生效。

> **关掉不删数据。** 重新开启后玩家进度完整。

---

## 三、经济配置

### 默认不发金币

```yaml
progress-system:
  rewards:
    money:
      enabled: false      # ← 默认关闭
      base-amount: 10.0
      combo-bonus: true
```

**这是有意的**：装 Vault 和真正发钱是两件事，先让服主确认再开。

改 `enabled: true` 之后，答对题、签到、每日挑战、赛季结算才会真的转账。

### 每日上限

```yaml
money:
  daily-cap: 500      # 每人每天最多拿 500 金币，0 = 不限制
```

防止刷币。超过后答题照常，只是不发币，玩家会收到提示。

---

## 四、学习模式配置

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

无参 `/le word` 优先用 `choice`。这是既定设计——选择题对新手最友好。

三个模式全关时，`/le word` 会回「没有可用的学习模式」。

### 命名注意

填空模式的规范键名是 `fill_blank`（**下划线**）。旧名 `fill-blank`（连字符）仍然兼容读取，新名存在时优先。

---

## 五、复习系统

```yaml
word-system:
  review:
    enabled: true
    intervals: [1, 6, 24, 72, 168]    # 小时：1h/6h/1d/3d/7d
    mastery-threshold: 0.85            # 掌握度达到 85% 后移出复习
    mastered-review-interval-days: 30  # 已掌握的词每 30 天复习一次
```

**`intervals` 改完必须重启**（构造时固化）。

含义：答对一个词后，1 小时后该复习；再过 6 小时；再过 24 小时……答错则回到第一档。

---

## 六、AI 对话

```yaml
ai-chat:
  enabled: true
  api-url: "https://api.deepseek.com/v1/chat/completions"
  max-tokens: 128
  daily-limit: 20          # 每人每天轮次上限
```

API 密钥在**单独的** `ai_config.yml`（不进版本控制）：

```yaml
api-key: "sk-your-key-here"
```

### 不用 AI 就关掉

```yaml
ai-chat:
  enabled: false
```

关掉后 `/le dialogue` 会被拒绝，其他功能不受影响。**不需要删除密钥文件。**

### 关于费用

AI 对话按量计费（DeepSeek 的 API）。有每日轮次上限和冷却，但配了就会花钱。

---

## 七、多子服时区一致性（硬性前提）

开多个子服并用 MySQL 共享数据时：

1. **必须用 MySQL**（SQLite 是单机文件，多服会互相覆盖）
2. **所有子服的系统时钟必须一致**

### 为什么

赛季的窗口是「锚点日期 + 固定时长」纯函数推导的（本地日粒度）。所有子服必须同一个时区，否则：

- 赛季边界错位：A 服认为今天是第 30 天，B 服认为是第 31 天
- 最坏情况：一服多发一次奖励，另一服空季
- 复习到期时间算错

### 怎么保证

```bash
# 检查时区
timedatectl

# 应该看到同一个时区，且 NTP 同步开启
#   Time zone: Asia/Shanghai (CST, +0800)
#   System clock synchronized: yes
```

多子服的 `config.yml` 里 `season.anchor-date` 必须**完全相同**。

---

## 八、数据库

### SQLite（默认）

零配置。文件在 `plugins/LetsLearnEnglish/playerdata.db`。

**备份必须停服**——WAL 模式下只拷 `.db` 会漏掉未合并的事务。见 [更新与维护](Maintenance)。

### MySQL

```yaml
database:
  type: mysql
  host: localhost
  port: 3306
  database: minecraft
  username: youruser
  password: yourpassword
  table-prefix: "lle_"
```

JDBC 驱动已 shade 进插件 JAR，不需要另外装。

**改 `database.*` 必须重启**（连接只在启动时建立）。

---

## 九、统计面板

```yaml
statistics-server:
  enabled: false            # 默认关闭
  bind-address: "127.0.0.1" # 只允许本机
  port: 8080
  ip-whitelist:
    - "127.0.0.1"
  auth:
    username: "admin"
    password: "changeme"    # ← 改掉！
  cache-seconds: 120
```

### 要暴露公网前必须做

1. **改掉默认密码**（`changeme` 是明文）
2. 确认 `ip-whitelist` 只包含你信任的网段
3. 最好放在反向代理后面加 HTTPS

### 缓存为什么是 120 秒

面板每次刷新要跑几条全表聚合，其中「被玩家答过的不同单词数」在 5 万玩家库上约 4.8 秒。这几条查询全程持数据库连接锁——不缓存就等于每 60 秒让全服数据库操作排队 5 秒。

---

## 十、语言文件

`messages/zh.yml` 和 `messages/en.yml`。

### 改了会被保留

插件升级时会**合并式**升级语言文件：保留你改过的取值、补齐新键、保留废弃键、升级前生成 `.bak` 快照。

所以你可以放心改文案，升级不会覆盖。

### 版本号别乱动

两个文件头部的 `config-version` 是合并闸门的依据。**改文案不用动它**，只有加了新键才需要（那是插件作者做的事）。

---

## 完整默认配置

默认配置文件有 740+ 行，全部带中文注释。直接看 `plugins/LetsLearnEnglish/config.yml` 最准——本文档不重复粘贴，避免两边不一致。

关键段的注释里通常写明了「为什么这样设计」，遇到想改的地方先读注释。
