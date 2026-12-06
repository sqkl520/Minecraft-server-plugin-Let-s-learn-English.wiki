# 故障排查

[简体中文](Troubleshooting) | [English](Troubleshooting-EN)

按症状查。重启会破坏错误现场，先看日志再动手。

## 1. 插件加载不上

症状：启动后控制台没有 `[LetsLearnEnglish]` 日志，或者一片红色报错。

按顺序查：

### 1.1 Java 版本

```bash
java -version
```

看到 `1.8.0` 或 `17.x` 就是这个问题。需要 Java 21（26.x 服务端需要 Java 25）。从 [Adoptium](https://adoptium.net/) 下载。

### 1.2 服务端不是 Paper

```text
version
```

必须是 Paper 1.21.4+。Spigot 会直接 `NoSuchMethodError`——代码用了 Paper 专属的 Adventure API。

### 1.3 JAR 选错了

看 [安装与依赖](Installation) 的选包表。1.21.x 装 `-mc26` 包会被服务端直接拒绝（`api-version` 高于服务端版本）。

### 1.4 JAR 不完整

正常的 JAR 约 3.4 MB（含 shade 进去的 MySQL 驱动）。如果只有 1 MB 左右，说明下载不完整或构建时 shade 没跑。

```bash
unzip -l "Let's Learn English!-1.0.7.jar" | grep -c "com/mysql/"
```

大于 0 就说明驱动在里面。

### 1.5 看完整日志

```bash
grep -i "letslearnenglish" logs/latest.log | tail -50
```

## 2. GUI 打不开 / 点击没反应

| 可能原因 | 怎么办 |
|---|---|
| 服务端不是 Paper 1.21.4+ | 升级服务端 |
| 有其他 GUI 插件冲突（DeluxeMenus 等） | 临时禁用排查 |
| 玩家正在答题会话里 | 主菜单照样能开（`/le`、`/le menu` 没有会话守卫）；只有答题界面内的「返回」按钮会被拒绝（`word-learning-gui.cannot-return`）。注意开主菜单会替换掉答题界面，这本身就等于关界面——该题若还没在作答，会立刻弹聊天作答提示并起倒计时。想干净退出请先用「停止」按钮或答完本题 |
| 被反作弊/物品保护插件拦了 | 检查这类插件是否拦截 GUI 交互 |

## 3. 答题功能异常

症状：倒计时重复、答对没反馈、关掉 GUI 后没法在聊天栏答题。

### 检查模块开关

`word-system.enabled: false` 时所有入口被拒绝，提示 `module.disabled`。

### 检查上限

| 上限 | 默认 | 到达后 |
|---|---|---|
| `word-system.daily-limit` | 50 | 超过 `daily-limit` 后不再发金币（默认上限 50 时，第 50 题仍发币，第 51 题起停发），答题本身不受影响 |
| `money.daily-cap` | 500 | 同样只停金币，学习不受影响 |

### 检查聊天过滤插件

ChatControl 这类插件会拦答题输入，把答题频道加进白名单。

### 开调试

答题段没有单独的调试开关。判分异常、词库加载、配置审计这些走的是固定 `WARNING`，不随配置开关。`ai-chat.debug` 只管 AI 对话那条链路：

```yaml
ai-chat:
  debug: true
```

改完 `/lea reload`，观察控制台。

> `general.debug` 已废弃，改了没效果。

## 4. 成就解不开

1. 看 `achievements-config.yml` 里该成就是不是 `enabled: true`
2. 如果 `time-limit.enabled: true`，确认当前时间在区间内
3. 看控制台有没有 `WARNING` / `SEVERE`
4. `/lea reload` 清空成就缓存后重试

## 5. MySQL 连不上

症状：`CommunicationsException` / `Access denied for user` / `ClassNotFoundException: com.mysql.cj.jdbc.Driver`，然后插件被禁用。

> 注意：`DatabaseManager.initialize()` 遇到 `SQLException` 会 `throw new RuntimeException`，`onEnable` 中断，Paper 把插件标记为启用失败。
>
> 改完配置**必须重启服务器**——`database.*` 不在 `/lea reload` 范围内。

### 逐项检查

```yaml
database:
  type: "mysql"
  mysql:
    host: "localhost"
    port: 3306
    database: "letslearnenglish"   # 必须手动创建，插件不会自动建库
    username: "root"
    password: "correct_password"
```

1. MySQL 在跑吗
2. 用户名密码对吗
3. `letslearnenglish` 库建了吗
4. 防火墙放行 3306 了吗
5. `ClassNotFoundException: com.mysql.cj.jdbc.Driver` → 确认用的是官方发布的 JAR；自己构建的话检查 `maven-shade-plugin` 的 `shade-mysql-driver` 有没有执行

## 6. 数据库文件损坏

症状：`database disk image is malformed`

### 恢复步骤

1. 停服
2. 进 `plugins/LetsLearnEnglish/backups/` 找最新备份
3. 先删掉 `-wal` / `-shm` 副文件，再覆盖主库：

```bash
rm -f playerdata.db-wal playerdata.db-shm
cp backups/playerdata.db.20260601-143022.bak playerdata.db
```

4. 启动

### 为什么第 3 步是硬性的

插件启动时会把 SQLite 切成 `journal_mode=WAL`。WAL 模式下数据库不止 `.db` 一个文件——还没合并回主库的事务躺在 `playerdata.db-wal` 里。

如果只覆盖 `.db` 而留下旧 `-wal`，重启时 SQLite 会把那份旧的 WAL 重放进你刚恢复的库。于是「恢复到备份点」这件事静默失败：你想回滚掉的数据会重新出现，而且没有任何报错。

更稳的做法（SQLite 自己处理 WAL）：

```bash
sqlite3 playerdata.db ".backup 'playerdata.db.restored'"
```

### 插件自己的备份是安全的

插件生成的备份用 `VACUUM INTO`（WAL 安全，产出的是自洽快照），之后跑 `PRAGMA quick_check` 校验。校验**明确报告损坏**（`malformed` / `not a database` / `corrupt`）时会删除该备份并告警；如果校验本身跑不起来（`SQLITE_BUSY`、磁盘 IO 错误等），只记 SEVERE 并**保留**文件。所以备份目录里可能留下未经确认的文件，恢复前最好自己再跑一次 `PRAGMA quick_check`。

## 7. 内存溢出

症状：`OutOfMemoryError`

插件自身只占 15–30 MB，遇到 OOM 通常不是它导致的。但如果要排除：

1. 把 `general.auto-save-interval` 从 5 分钟调到 10–15 分钟
2. 关掉自动备份：`general.backup.enabled: false`
3. 本插件的 `%lle_*%` 解析结果带 30 秒缓存（由 `LLEPapiExpansion` 自身实现，不是 PlaceholderAPI 的框架行为），不用调整

> `database.mysql.pool-size` 是死键——插件用单连接，没有连接池，改它没效果。

## 8. 计分板上名次是空的

这是设计如此，不是 bug。`%lle_rank%` 和 `%lle_coins_earned%` 走异步补读：首次读到时返回空串，后台查完再填充——名次查询在 5 万玩家时要 2.5 秒，放主线程会卡 tick。几秒后自动补上。

一直空着的话，看 [占位符](Placeholders) 页的缓存与异步补读一节。

## 9. 提交 Bug 时要带什么

1. 开 `ai-chat.debug: true`，`/lea reload`
2. 复现问题
3. 收集日志：

```bash
# 服务器控制台
pastebin upload logs/latest.log
```

4. 附上 `/lea info` 的输出

**不要**贴完整的 `latest.log`（几千行），贴相关的那几段就行。
