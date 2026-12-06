# Let's Learn English!

A server-side English learning plugin for Minecraft — vocabulary quizzes, spaced repetition, AI conversation practice, and parent/teacher reports. Players install nothing.

[简体中文](Home) | [English](Home-EN)

## What this is

A plugin for Minecraft servers (Paper 1.21.4 – 1.21.11) that turns English learning into in-game gameplay: answer words correctly to earn coins, chain correct answers for combo multipliers, wrong words automatically enter a spaced-repetition queue, plus leaderboards, seasons, and AI conversation practice. Drop it in the server and it runs.

> ⚠️ This is a plugin built by a high-school student with AI assistance (vibe coding), still in early development. Issues and suggestions are welcome via [Issues](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/issues).

## Quick start

### 1. Pick the right JAR

| Server version | Use this build | Java |
|---|---|---|
| 1.21.4 – 1.21.11 | standard build | Java 21 |
| 26.x and later | the `-mc26` build | Java 25 |

Picking wrong shows up in one of two ways: an insufficient Java version reports `Unsupported class file major version`; installing the standard build on 26.x usually still starts, but the compatibility line in `/lea info` says `26.x detected` and tells you to switch to the `-mc26` build.

### 2. Install and verify

Drop the JAR into `plugins/`, restart the server, then run:

```text
/lea info
```

It should print the version, server compatibility, and database type.

Vault (coin rewards) and PlaceholderAPI (`%lle_*%` placeholders) are both optional — the plugin works fine without them; coin features are skipped automatically and no errors are raised. To hook up scoreboards, leaderboards, or tab lists, see [Integrations](Integrations-EN).

## Documentation

| Page | Covers |
|---|---|
| [Installation](Installation-EN) | Requirements, install steps, how to add Vault / PlaceholderAPI |
| [Configuration](Configuration-EN) | Every section of `config.yml`, what `/lea reload` actually reloads |
| [Commands](Commands-EN) | `/le` player commands, `/lea` admin commands, permission nodes |
| [Placeholders](Placeholders-EN) | 18 fixed placeholders plus dynamic achievement slots, privacy rules, performance notes |
| [Integrations](Integrations-EN) | TAB lists, AJLeaderboards, ConditionalEvents |
| [Velocity Networks](Velocity-EN) | Proxy setup, inbound signing, the no-cache-invalidation limitation |
| [Troubleshooting](Troubleshooting-EN) | Load failures, broken GUIs, MySQL errors, corrupted databases |
| [Maintenance](Maintenance-EN) | Upgrade flow, the WAL backup trap, uninstalling |

## FAQ

| Question | Short answer |
|---|---|
| Do players need a client mod? | No. Pure server-side plugin |
| Can I edit the word bank? | Yes — `words/*.yml`, then `/lea reload` |
| Where is data stored? | SQLite by default (`plugins/LetsLearnEnglish/playerdata.db`), MySQL optional |
| How do I back up the database? | Stop the server first. WAL is enabled; copying only the `.db` file misses unmerged transactions — see [Maintenance](Maintenance-EN) |
| Does it support multiple servers? | Yes, but you must use MySQL and keep all servers' clocks in sync — see [Configuration](Configuration-EN) |
| Does the AI chat cost money? | Yes. It calls the DeepSeek API, billed per use. If you don't need AI, don't configure it |
| Why is my rank sometimes blank on the scoreboard? | Ranks are read asynchronously; the first read returns an empty string and fills in once loaded |

## Features

| Module | Contents |
|---|---|
| Learning | Three quiz modes (spelling / multiple choice / fill-in-the-blank), Ebbinghaus spaced repetition, wrong-answer notebook, a 1357-word bank in three tiers (beginner / intermediate / advanced) |
| Motivation | Coin rewards (via Vault), daily check-in, learning streaks, 22 achievements, daily challenges, a season system with 30-day settlement |
| Social | Learning square (activity feed with cheers), word duels (PvP quizzing), a class system for teachers |
| AI | DeepSeek-powered conversation practice with daily round limits and cooldowns |
| Administration | Parent/teacher learning reports (TXT export), CSV data export, a web statistics panel |

Seasons, classes, and the web statistics panel are off by default and must be explicitly enabled in `config.yml`.

## Supported versions

Explicitly supported: Paper 1.21.4 – 1.21.11 (standard build + Java 21); Paper 26.x (`-mc26` build + Java 25). See the table above for choosing a build.

**Not guaranteed:** Spigot / Purpur / Folia / other forks

The lower bound comes from the paper-api version the plugin compiles against; the upper bound comes from the target Java version. Code compiled against paper-api 1.21.4 runs across 1.21.4 – 1.21.11 because the Bukkit API is additive only; Paper 26.x and later require Java 25 (class major 69), which Java 21 cannot read.

## Links

- [Downloads](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/releases)
- [Report an issue](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/issues)
- [Contributing](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/blob/main/CONTRIBUTING-EN.md)
- [Security policy](https://github.com/sqkl520/Minecraft-server-plugin-Let-s-learn-English/blob/main/SECURITY-EN.md)
- [Documentation site](https://sqkl520.github.io/Minecraft-server-plugin-Let-s-learn-English/)

The web statistics panel is served at the local address `http://127.0.0.1:8080/` (requires `statistics-server.enabled` in `config.yml`; off by default). It listens on the loopback address only by default (`statistics-server.bind-address` ships as `127.0.0.1`), so only the machine running the server can reach it; changing that value to a LAN address or `0.0.0.0` exposes it to the network, in which case you must also replace the default password (shipped as `changeme` — a default password combined with a non-loopback bind refuses to start) and narrow `ip-whitelist`. It is not a public site.
