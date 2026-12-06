# 安装与依赖

[简体中文](Installation) | [English](Installation-EN)

装之前先确认三件事：服务端是 Paper、Java 版本对、JAR 选对。这三样错了后面全白搭。

## 1. 环境要求

| 项目 | 最低 | 推荐 |
|---|---|---|
| 服务端 | Paper 1.21.4 | Paper 1.21.4 – 1.21.11 |
| Java | Java 21 | Java 21 |
| 内存 | 服务端分配 2 GB 以上 | 4 GB 以上 |

插件自身约占用 15–30 MB 内存、5 MB 磁盘（含内置的 MySQL JDBC 驱动）。榜单刷新和数据库备份在异步线程跑；玩家退服、关服、重载时的全量落盘在主线程同步执行，周期性的增量保存才异步。

### 为什么只保证 Paper

代码直接用了 Paper 专属的 API：Adventure 的 `Component` / `Title` / `LegacyComponentSerializer`，以及 Paper 的 `Server#getMinecraftVersion()`。这些在 Spigot 上不存在，加载时会直接 `NoSuchMethodError` 或 `NoClassDefFoundError`，所以 **Spigot / Purpur / Folia 都不保证能用**。

## 2. 选对 JAR

项目发布两个 JAR，源码完全相同，只是编译目标不同：

| JAR | 支持的服务端 | 需要的 Java |
|---|---|---|
| `Let's Learn English!-<版本>.jar` | MC 1.21.4 – 1.21.11 | Java 21+ |
| `Let's Learn English!-<版本>-mc26.jar` | MC 26.1+（26.3 已构建核对，未在真机服务端实测；26.1 / 26.2 属同一代 API，同样未实测） | Java 25+ |

### 为什么要分两个

Paper 的 API 是编译期绑定的。用 1.21.4 的 API 编出来的代码能在 26.x 的 JVM 上跑（实测主类 78 个方法全部解析成功），但用不到 26.x 新增的 API；反过来，用 26.x 的 API 编译又要求构建机装 JDK 25。

### 装错了会怎样

| 场景 | 症状 |
|---|---|
| 26.x 服务端装普通包 | 大概率能启动，但触发 26.x 修正过的行为时可能报错 |
| 1.21.x 服务端装 `-mc26` 包 | 服务端直接拒绝加载（`api-version: 26.1` 高于服务端版本） |
| Java 版本不够 | `Unsupported class file major version` |

`plugin.yml` 里的 `api-version` 由构建 profile 注入：普通包是 `"1.21"`，`-mc26` 包是 `"26.1"`。

> 未经实测的部分：`-mc26` 包的 `api-version` 定在 `26.1` 是基于「26.1–26.3 属同一代 API、只做加法」的推断，手上只有 26.3 的 jar 可核对，没有 26.1 的真实服务端可跑。在 26.1 上遇到问题请反馈。

## 3. 安装步骤

### 3.1 放入 JAR

把选好的 JAR 放进服务端的 `plugins/` 目录：

```text
你的服务器/
└── plugins/
    └── Let's Learn English!-1.0.7.jar
```

重启服务器（不要用 `/reload`，插件首次加载需要完整启动流程）。

### 3.2 验证

```text
/lea info
```

应该看到版本号、服务端兼容性、数据库类型三项。如果报 `未知命令`，说明插件没加载成功——去看 `logs/latest.log` 里的报错。

### 3.3 首次启动生成的文件

首次启动会建好主配置、文案、词库、AI 场景和数据库。标「按需创建」的项要等对应功能第一次用到时才出现，装好重启后立刻去看目录会少这几个：

```text
plugins/LetsLearnEnglish/
├── config.yml              # 主配置
├── achievements-config.yml # 成就开关与时间窗（按需创建）
├── ai_scenarios.yml        # AI 场景（自动释放）
├── ai_config.yml           # AI 密钥（需手动创建，不建则 AI 不可用）
├── player_lang.yml         # 玩家语言偏好（按需创建）
├── words-version.txt       # 词库版本闸门
├── messages/zh.yml         # 中文文案
├── messages/en.yml         # 英文文案
├── words/*.yml             # 词库（三档 1357 词）
├── backups/                # 自动备份（按需创建）
├── exports/                # CSV 与报告导出（按需创建）
├── audio/                  # TTS 缓存（启动即建）
├── player_scenarios/       # 玩家自定义场景（按需创建）
└── playerdata.db           # SQLite 数据库（启动即建表，不等玩家答题）
```

「按需创建」各项的生成时机：

| 路径 | 什么时候出现 |
|---|---|
| `achievements-config.yml` | 首次判定成就，或首次打开成就墙 |
| `player_lang.yml` | 玩家第一次改语言，或第一次停服时写盘 |
| `backups/` | 备份任务第一次运行（默认间隔 1440 分钟） |
| `exports/` | 第一次 `/lea export`、生成报告或导出诊断时 |
| `player_scenarios/` | 玩家第一次导入个人场景时 |

`words/` 与 `audio/` 不用等，启动阶段就建好。

### 3.4 文件权限（Linux）

如果用 Linux 且服务端不是 root 跑，确认数据目录可写：

```bash
chown -R <运行服务的用户>:<同组> plugins/LetsLearnEnglish/
```

权限不足时失败不是静默的：数据目录不可写会在启动阶段抛 `SQLException`，控制台打 `Database initialization failed!` 的 SEVERE，插件初始化失败；运行期单次落盘失败也会打 `Failed to save player data` 的 WARNING。游戏内玩家收不到任何提示，所以排查要看日志。

## 4. 可选依赖

插件没有硬性依赖，可以独立运行。

| 插件 | 用途 | 不装的后果 |
|---|---|---|
| Vault | 经济系统对接，答题得金币 | 所有金币功能自动跳过，不报错 |
| PlaceholderAPI | 提供 `%lle_*%` 占位符 | 计分板 / Tab 栏读不到学习数据 |

两者都在 `plugin.yml` 里声明了 `softdepend`，Bukkit 会自动保证它们先于本插件加载。

### 4.1 装 Vault

下载 [Vault](https://www.spigotmc.org/resources/vault.34315/) 和一个经济插件（EssentialsX、CMI 等）放进 `plugins/`，重启。

`config.yml` 里 `progress-system.rewards.types.money.enabled` 默认是 `false`，装好 Vault 之后要手动改成 `true` 才会发金币。这是有意的，先让服主确认再开。

### 4.2 装 PlaceholderAPI

下载 [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) 放进 `plugins/` 重启。本插件会自动注册 `lle` 扩展，日志里打印 `PlaceholderAPI expansion registered`；用 `/papi list` 能看到 `lle` 就说明接上了，具体占位符见 [占位符](Placeholders) 页。

## 5. 数据库选择

默认 SQLite，零配置。玩家多了或要开多子服时切 MySQL。

### SQLite（默认）

数据在 `plugins/LetsLearnEnglish/playerdata.db`。

备份注意：插件开了 WAL 模式，`playerdata.db` 不是完整数据库——未合并的事务在 `playerdata.db-wal` 里。停服后再备份，只拷 `.db` 会静默丢数据。详见 [更新与维护](Maintenance)。

### MySQL

在 `config.yml` 里改：

```yaml
database:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: minecraft
    username: youruser
    password: yourpassword
    table-prefix: "lle_"
```

MySQL 驱动已经 shade 进插件 JAR 了，不需要在服务端另外装 JDBC 驱动。

> 多子服：必须用 MySQL，且所有子服的系统时钟必须一致（同一个时区、开 NTP 同步）。时钟不一致会导致赛季结算错位、复习到期时间算错。见 [配置指南](Configuration)。

## 遇到问题

装不上或加载失败，去 [故障排查](Troubleshooting) 页；那里按症状列了排查顺序。
