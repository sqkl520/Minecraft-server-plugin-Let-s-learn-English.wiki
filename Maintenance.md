# 更新与维护

[简体中文](Maintenance) | [English](Maintenance-EN)

## 更新插件

### 步骤 1：备份

```bash
# 停服后备份整个数据目录
cp -r plugins/LetsLearnEnglish/ ~/lle_backup_$(date +%Y%m%d)/
```

或者游戏内执行 `/lea export` 导出在线玩家数据为 CSV。

### 步骤 2：换 JAR

```bash
# 1. 删旧包：两种命名都可能残留，一起清掉
rm -f plugins/Let.s.Learn.English.-*.jar "plugins/Let's Learn English!"-*.jar

# 2. 放入新包
cp ~/downloads/Let.s.Learn.English.-1.0.7.jar plugins/
```

从 GitHub Releases 下载到的文件名是**点号形式**（`Let.s.Learn.English.-1.0.7.jar`，空格和 `!` 被替换成 `.`；`-mc26` 包同理是 `Let.s.Learn.English.-1.0.7-mc26.jar`），本地 `mvn` 构建的产物才是 `Let's Learn English!-1.0.7.jar`。JAR 文件名不影响插件加载（插件名取自 `plugin.yml`），两种名字都能用，但 `plugins/` 下只能留一份——新旧包并存时服务端只会加载其中一个，症状是「换了 JAR 但 `/lea info` 的版本号没变」。

### 步骤 3：重启

`stop` 然后重新启动。别用服务端自带的 `/reload`——数据库连接和一些周期任务不会正确重建。

## 四类配置的升级行为完全不同

| 资产 | 升级时会发生什么 | 你改过的内容 |
|---|---|---|
| `config.yml` | 不迁移。缺键在读取时回落默认值 | 完整保留 |
| `ai_config.yml` | 插件既不生成也不迁移，只有一个 `api-key` 被读取；缺失或仍是占位符时打 WARNING 并禁用 AI 对话，**不回落默认值** | 完整保留 |
| `messages/*.yml` | 版本落后时合并式升级，升级前生成 `.bak` | 完整保留（注释会丢，键顺序保留） |
| `words/*.yml` | 整份覆盖 | 会被冲掉，但有回滚点 |

### 词库为什么会被覆盖

`saveResourceIfNotExists` 只在文件缺失时释放内置词库，所以新版词库对存量服永远是旧文件——玩家感知到的是「说好的新词没了」，日志里却毫无提示。

所以插件按 `words-version.txt` 做一次「备份 + 替换」：磁盘版本低于内置版本时，先把现有三份词库复制到 `words-backup-v<旧版本>-<时间戳>/`，再整份写入新版。三档全部成功才盖章新版本号；任一档失败就保持旧版本号，下次启动重试。

它不做逐条合并——「服主删掉的词要不要加回来」「改过的释义以谁为准」没有正确答案，备份 + 整体替换至少是可解释、可回滚的。

### 备份失败时插件不会替换

宁可升级不生效，也不让你在没有回滚点的情况下丢改动。控制台会打 SEVERE，提示你手工备份后删掉 `words-version.txt` 再重启（删文件 = 把磁盘版本按 0 处理，从而强制重跑升级路径）。

### 如果你改过内置词库

| 做法 | 怎么操作 | 结果 |
|---|---|---|
| 升级后手工合并 | 从 `words-backup-v*/` 取回你的版本，合并到新文件 | 改动和新版词库都保住 |
| 跳过这次覆盖 | 启动前把当前版本号写进 `words-version.txt` | 词库保持原样，新版词库拿不到 |
| 另存为新文件名（推荐） | 在 `words/` 下新建任意 `*.yml` | 两份词都在，且永久不会被覆盖 |

跳过覆盖的判据是「磁盘版本 >= 内置版本」就早退，写够版本号即可；删掉这个文件是反效果——读不出内容按 0 处理，反而触发升级。另存新文件名之所以永久安全，是因为 `words/` 下任意 `*.yml` 都会被自动发现，只有 `beginner` / `intermediate` / `advanced` 三个固定名会被覆盖。

## 日常维护

| 任务 | 频率 | 怎么做 |
|---|---|---|
| 数据库备份 | 每日 | 默认每 1440 分钟自动备份，建议额外手动备 |
| 日志检查 | 每周 | `grep -i letslearnenglish logs/latest.log` |
| 清理旧备份 | 每月 | 删 `backups/` 里超过一个月的，或调低 `max-backups` |
| 词库更新 | 按需 | 改 `words/*.yml` 后 `/lea reload` |
| 报告清理 | 自动 | `exports/reports/` 超过 `report.keep-days`（默认 30 天）的会在下次生成时惰性清理 |
| 动态流清理 | 自动 | 超过 `social.feed.retention-days`（默认 7 天）的动态连同鼓励记录一起清 |

## 备份数据库

### 必须停服

插件开了 WAL 模式，`playerdata.db` 不是完整数据库——未合并的事务在 `playerdata.db-wal` 里。

**只拷 `.db` 会静默丢数据**，不报任何错，恢复时才发现最近的数据没了。

### 正确做法

```bash
# 1. 停服后先进数据目录
cd plugins/LetsLearnEnglish/

# 2. 把 WAL 合并回主库
sqlite3 playerdata.db "PRAGMA wal_checkpoint(TRUNCATE);"

# 3. 用 SQLite 自带的备份命令（正确处理 WAL）
sqlite3 playerdata.db ".backup 'playerdata.db.bak'"
```

### 插件自动备份是安全的

插件生成的备份走 `VACUUM INTO`（WAL 安全，产出的是自洽快照），之后跑 `PRAGMA quick_check` 校验。只有校验**明确报告损坏**（校验跑完但结果不是 `ok`，或连接时报错信息里带 `malformed` / `not a database` / `corrupt`）时才删除该备份并告警。校验本身跑不起来（`SQLITE_BUSY`、磁盘 IO 错误等）时无法判定对错，插件只记 SEVERE 并**保留**文件——所以备份目录里可能留下未经确认的文件，恢复前最好自己再跑一次 `PRAGMA quick_check`。

## SQLite 整理（VACUUM）

### 什么时候需要

SQLite 的 `DELETE` / `UPDATE` 只把页面标记为可复用，不归还操作系统。`ai_chat_history`、`social_feed`、`word_progress` 这些持续增删的表长期跑下来，`playerdata.db` 只涨不缩。

自动备份回收不了这些空洞：`VACUUM INTO` 只生成副本文件，主库一个字节都不变。整理必须用就地 `VACUUM`。

### 手动步骤

建议在停机维护窗口做，`VACUUM` 持写锁且耗时与库体积成正比。

```bash
cd plugins/LetsLearnEnglish/

# 1. 先备份（VACUUM 中途磁盘满可能损坏文件）
sqlite3 playerdata.db "PRAGMA wal_checkpoint(TRUNCATE);"
sqlite3 playerdata.db ".backup 'playerdata.db.bak'"

# 2. 就地整理
sqlite3 playerdata.db "PRAGMA optimize; VACUUM;"

# 3. 校验（期望输出 ok）
sqlite3 playerdata.db "PRAGMA quick_check;"

# 4. 看回收效果：freelist_count 应接近 0
sqlite3 playerdata.db "PRAGMA freelist_count; PRAGMA page_count;"
```

确认无误后重启。

> MySQL 不需要这个。MySQL 没有 `VACUUM`，空间由 `innodb_file_per_table` + `OPTIMIZE TABLE` 管理。

## 安全建议

1. 管理权限只给信任的人 — `letslearnenglish.admin`。老师/家长只需要 `letslearnenglish.report`（不含 reset / reload / broadcast）
2. 配置文件权限 — 确保 `config.yml` 不能被 FTP 普通用户改
3. 数据库别用 root — 建专用低权限账户：

   ```sql
   CREATE USER 'lle_plugin'@'localhost' IDENTIFIED BY 'secure_password';
   GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX ON letslearnenglish.* TO 'lle_plugin'@'localhost';
   FLUSH PRIVILEGES;
   ```

   注意 `CREATE` / `ALTER` / `INDEX` 不能省：表、列、索引全部由插件在启动时自动创建，只给 DML 权限会导致首次启动直接失败。库本身（`CREATE DATABASE`）仍需管理员预先建好。

4. 定期导出 — `/lea export`
5. 内网服关掉更新检查 — `general.check-updates: false`
6. Web 面板必须改密码 — `statistics-server.auth.password` 默认是 `changeme`，暴露公网前一定要改，并保持 `ip-whitelist` 最小化

## 卸载

1. `/lea export` 导出数据（可选）
2. 停服
3. 删 `plugins/Let's Learn English!-*.jar`
4. 决定要不要保留 `plugins/LetsLearnEnglish/`（含数据库与配置）
5. 重启

> 删数据目录前想清楚：玩家的学习进度、成就、签到连击全在里面，删掉无法恢复，除非你有备份。
