# Velocity 多子服

[简体中文](Velocity) | [English](Velocity-EN)

多个 Paper 子服挂在一个 Velocity 代理后面，共享一份 MySQL 数据。插件支持这种部署，但有几处必须提前知道的行为。

---

## 能做什么

通过 BungeeCord 插件消息通道（Velocity 向下兼容该协议）实现三件事：

| 功能 | 子通道 | 触发时机 |
|---|---|---|
| 全服公告 | `GlobalMessage` | `/lea broadcast <消息>` |
| 成就解锁播报 | `AchievementUnlock` | 玩家解锁成就时自动发 |
| 赛季事件 | `SeasonSettled` / `SeasonStarted` | 赛季结算与开季 |

通道名固定为 `BungeeCord`。插件启动时会注册进出两个方向，日志打印 `Proxy messaging channel registered (Velocity/BungeeCord compatible)`。

---

## 必须做的配置

### 1. 用 MySQL，不能用 SQLite

SQLite 是单机文件，多个子服各写各的会互相覆盖。`database.type` 必须是 `mysql`，并且所有子服指向同一个库。

### 2. 所有子服时钟一致

赛季窗口是「锚点日期 + 固定时长」按本地日推导的。时区不一致会让边界错位，最坏情况是一服多发一次奖励、另一服空季。

```bash
timedatectl
#   Time zone: Asia/Shanghai (CST, +0800)
#   System clock synchronized: yes
```

每个子服 `config.yml` 的 `season.anchor-date` 必须完全相同。

### 3. 每个子服配自己的 `proxy.server-name`

```yaml
proxy:
  server-name: "survival"   # 与 Velocity 配置里的服务器名一致
```

这个值用于**回环去重**：赛季结算广播会带上发送方名字，接收端发现名字是自己就跳过。留空的话去重退化成「可能重复播报一次」，奖励发放仍受台账幂等保护，不会重复发钱。

### 4. 强烈建议设置 `proxy.inbound-secret`

```yaml
proxy:
  inbound-secret: "换成一串随机字符串，所有子服相同"
```

**这是最容易被忽略的一处。** Bukkit 把「代理转发来的插件消息」和「任何玩家客户端自己发的自定义 payload」派发到**同一个回调**，回调里拿不到来源信息。所以一个改了客户端的玩家可以伪造以下任一帧，效果与真子服发送完全相同：

| 伪造的子通道 | 后果 |
|---|---|
| `GlobalMessage` | 向全服广播任意文本，伪装成服主公告 |
| `AchievementUnlock` | 给任意玩家名挂上任意成就并广播 |
| `SeasonSettled` | 触发赛季奖励发放与「赛季结束」播报 |

设置密钥后，发送方会在整帧前追加 HMAC 签名，接收方验签通过才解析。不带签名的伪造帧在解析前就被丢弃。

留空（默认）= 不校验，行为与本键加入前完全一致，单服开箱可用。**但多服网络里不设等于把广播权交给任何改过客户端的玩家。**

---

## 各子服要不要都开功能

`server.enabled` 是**整服级**开关，不是功能开关。

```yaml
server:
  enabled: false   # 这个子服不提供英语学习功能
```

关掉时插件会：不构造任何 Manager、不注册监听器、不排程任务、不注册代理通道。只保留配置、语言、数据库连接与命令注册（命令会按该值拒绝，`/lea reload` 例外放行）。

适用场景：一个代理下挂多个子服，只有其中一两个要做英语学习，其余子服装上只为共享配置或避免报错。

注意它和 `word-system.enabled` 这类模块门的区别——那些是功能级（入口隐藏、事件静默、数据保留），`server.enabled` 是连监听器和任务都不装。单服部署也可以用它一键静默。

**改了执行 `/lea reload` 即可生效**：reload 会按「运行时是否已装配 × 配置是否开启」决定装配还是拆解（`RuntimeModules.classify` 的真值表），不需要重启服务器。

装配失败（比如统计端口被占）会自动回滚到关闭态，修好后再次 reload 即可。

---

## 一个必须知道的限制：没有跨服缓存失效

插件**没有**跨服缓存失效机制。A 服改了数据，B 服内存里的缓存不会知道。

具体影响：

| 数据 | 表现 |
|---|---|
| 排行榜缓存 | 每 5 分钟各自刷新一次，两个子服可能显示不同名次，最长差 5 分钟 |
| `%lle_rank%` | 30 秒 TTL，过期时先返回旧名次再后台刷新（stale-while-revalidate），不跨服同步 |
| `%lle_coins_earned%` | 自己不缓存 30 秒——它走独立的 60 秒缓存，刻意不进外层 30 秒缓存；过期或读失败直接返回空串，不跨服同步 |
| 玩家数据 | 换服时本地缓存随退服清理、重新加载读库，所以**读到的是库里的最新行**；但**写回不是**——退服走的是全量落盘，会把本服内存里的旧值（`uuid` / `word` 之外的 5 个值列：`last_review_time`、`mastery`、`correct_count` 等）UPSERT 回库，覆盖掉别的子服刚写进去的新值。多服下这些列都存在跨服回写冲突，其中 `last_review_time` 与 `mastery` 最明显。 |

**多服部署时不要假设两个子服的排行榜实时一致。** 如果展示场景要求严格一致，把排行榜做成只在一个子服展示，或者接受最长 5 分钟的滞后。

---

## 广播的实际行为

`/lea broadcast` 有几个限制：

1. **需要至少一个在线玩家当信使**。Bukkit 的插件消息必须由玩家连接发出，空服时无法发送。此时命令会明确报「广播未发送喵~ 当前没有在线玩家可作代理信使，或代理通道未就绪。消息没有排队」，不会假装成功。而「代理消息不可用。服务器必须运行在 Velocity 或 BungeeCord 之后」是另一条文案，只在通道没注册成功（`register()` 抛异常）或代理模块根本没装配时出现。
2. **载荷上限 30000 字节**（`writeUTF` 口径计长）。超长会被截断并在日志打 WARNING。
3. **通道注册与是否接代理无关**。`register()` 不检查有无代理、有无在线玩家，一律向 Bukkit 注册进出两个方向，成功就打印 `Proxy messaging channel registered`，所以单服也会打这行日志；只有注册调用抛异常时 `registered` 才保持 false。届时执行广播会报「代理消息不可用」而不是「广播未发送」。

---

## 排错

| 现象 | 排查 |
|---|---|
| 日志没有 `Proxy messaging channel registered` | 通道注册抛异常了（同段日志会有 `Failed to register proxy messaging channel`）。这条**不能**用来判断有没有接代理——单服也会注册成功并打印该行 |
| 广播报 `proxy-unavailable` | 通道没注册成功，或代理模块根本没装配。看有没有 `Failed to register` 那条 WARNING。空服报的不是这条，是下一条 |
| 广播报 `broadcast-failed`（广播未发送） | 空服没有在线玩家可当信使，消息未排队。通道本身是好的 |
| 成就播报在其他服重复出现 | `proxy.server-name` 没配或配错，回环去重失效 |
| 赛季奖励在某服发不出 | 检查该服时钟与 `season.anchor-date` |
| 有人伪造公告 | 检查 `proxy.inbound-secret` 是否所有子服都设了且相同 |

---

## 相关

- 数据库配置见 [配置指南](Configuration)
- 赛季与时钟一致性的完整说明见 [配置指南](Configuration) 的多子服一节
- 卸载与备份见 [更新与维护](Maintenance)
