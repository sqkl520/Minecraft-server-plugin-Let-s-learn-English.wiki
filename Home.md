# Let's Learn English!

Minecraft 服务端英语学习插件 — 单词测验、间隔重复、AI 对话练习、家长老师报告。玩家端无需安装任何东西。

[简体中文](Home) | [English](Home-EN)

## 这是什么

一个给 Minecraft 服务器（Paper 1.21.4 – 1.21.11）用的服务端插件，把英语学习做成游戏内的玩法：答对单词得金币、连续学习有连击加成、错词自动进入复习队列、有排行榜和赛季、还有 AI 对话练习。装进服务端就跑。

> ⚠️ 这是一个高中生用 AI 辅助开发（vibe coding）的插件，处于早期开发中。有问题或建议欢迎提 [Issue](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/issues)。

## 快速开始

### 1. 选对 JAR

| 服务端版本 | 用哪个包 | Java |
|---|---|---|
| 1.21.4 – 1.21.11 | 普通包 | Java 21 |
| 26.x 及以后 | `-mc26` 包 | Java 25 |

选错包的症状分两种：Java 版本不够会报 `Unsupported class file major version`；在 26.x 上装普通包通常能启动，但 `/lea info` 的兼容性行会显示 `26.x detected` 并提示改用 `-mc26` 包。

### 2. 装并验证

把 JAR 丢进 `plugins/`，重启服务器，然后：

```text
/lea info
```

应该打印出版本号、服务端兼容性和数据库类型。

Vault（金币奖励）和 PlaceholderAPI（`%lle_*%` 占位符）都是可选的，不装也能正常玩，金币相关功能自动跳过、不报错。想接计分板、排行榜、Tab 栏，见 [插件联动](Integrations)。

## 文档导航

| 页面 | 讲什么 |
|---|---|
| [安装与依赖](Installation) | 环境要求、安装步骤、Vault / PlaceholderAPI 怎么装 |
| [配置指南](Configuration) | `config.yml` 每一段怎么配、热重载范围 |
| [命令参考](Commands) | `/le` 玩家命令、`/lea` 管理命令、权限节点 |
| [占位符](Placeholders) | 18 个固定占位符 + 成就动态位 + 隐私规则 + 性能说明 |
| [插件联动](Integrations) | 接 TAB 栏、AJLeaderboards 排行榜、ConditionalEvents |
| [Velocity 多子服](Velocity) | 代理网络下的配置、入站签名、无跨服缓存失效的限制 |
| [故障排查](Troubleshooting) | 加载失败、GUI 打不开、MySQL 连不上、数据库损坏 |
| [更新与维护](Maintenance) | 升级流程、WAL 备份的坑、卸载 |

## 常见问题

| 问题 | 简短答案 |
|---|---|
| 玩家要装客户端 mod 吗？ | 不用，纯服务端插件 |
| 词库能自己改吗？ | 能。`words/*.yml`，改完 `/lea reload` |
| 数据存哪？ | 默认 SQLite（`plugins/LetsLearnEnglish/playerdata.db`），可切 MySQL |
| 怎么备份数据库？ | 停服后再备份。开了 WAL，只拷 `.db` 会漏掉未合并的事务，见 [更新与维护](Maintenance) |
| 支持多子服吗？ | 支持，但必须用 MySQL + 所有子服时钟一致，见 [配置指南](Configuration) |
| AI 对话要花钱吗？ | 要。用 DeepSeek 的 API，按量计费。不需要 AI 功能就不用配置 |
| 为什么计分板上名次偶尔是空的？ | 名次是异步读取的，首次读到时为空串，读到后自动补上 |

## 功能一览

| 模块 | 内容 |
|---|---|
| 学习 | 三种答题模式（拼写 / 选择 / 填空）、艾宾浩斯间隔复习、错题本、词库 1357 词（beginner / intermediate / advanced 三档） |
| 激励 | 金币奖励（需 Vault）、每日签到、连续学习连击、22 个成就、每日挑战、赛季系统（30 天结算） |
| 社交 | 学习广场（动态流 + 鼓励）、单词对决（PvP 答题）、班级系统（老师建班） |
| AI | DeepSeek 驱动的对话练习，有每日轮次限制和冷却 |
| 管理 | 家长老师学习报告（导出 TXT）、CSV 数据导出、Web 统计面板 |

赛季、班级、Web 统计面板默认关闭，需在 `config.yml` 里显式开启。

## 支持的版本

明确支持：Paper 1.21.4 – 1.21.11（普通包 + Java 21）、Paper 26.x（`-mc26` 包 + Java 25），选包方式见上面的表格。

**不保证**：Spigot / Purpur / Folia / 其他分支

下限由编译用的 paper-api 版本决定，上限由目标 Java 版本决定。paper-api 1.21.4 编出的代码在 1.21.4 – 1.21.11 全线可跑，因为 Bukkit API 只做加法；Paper 26.x 起要求 Java 25（class major 69），Java 21 读不了。

## 相关链接

- [下载](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/releases)
- [问题反馈](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/issues)
- [贡献指南](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/blob/main/CONTRIBUTING.md)
- [安全政策](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/blob/main/SECURITY.md)
- [文档站](https://sqkl520.github.io/Minecraft-server-plugin-Let-s-learn-English/)

Web 统计面板在本机地址 `http://127.0.0.1:8080/` 提供（需在 `config.yml` 开启 `statistics-server.enabled`，默认关闭）。默认只监听回环地址（`statistics-server.bind-address` 出厂 `127.0.0.1`），所以只有运行服务器的这台机器能访问；把它改成内网地址或 `0.0.0.0` 就会暴露到网络上，那种情况下必须同时换掉默认口令（出厂 `changeme`，默认口令配非回环绑定会拒绝启动）并收紧 `ip-whitelist`。它不是公网站点。
