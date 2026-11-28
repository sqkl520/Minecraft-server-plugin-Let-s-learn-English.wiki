# Integrations

[简体中文](Integrations) | [English](Integrations-EN)

This plugin exposes its data through PlaceholderAPI and Vault, so anything that reads PAPI can connect to it.

Maintenance status for each option below was verified against the GitHub API.

> Verified November 2026. The plugin ecosystem moves fast — confirm the other side is still maintained before relying on it.

## 1. Tab lists / scoreboards

Recommended: [TAB](https://github.com/NEZNAMY/TAB). Open source, actively maintained, supports 1.21.

### How to connect

TAB supports PAPI — just write `%lle_*%` in the tablist, header/footer, or sidebar.

```yaml
# TAB's config.yml
header-footer:
  enabled: true
  header:
    - "&6My English Learning"
  footer:
    - "&7Score: &e%lle_score%"
    - "&7Rank: &e%lle_rank%"
    - "&7Combo: &e%lle_longest_streak%"
```

### You must raise the refresh interval (important)

TAB defaults to `default-refresh-interval: 500` (milliseconds) — twice per second. A 20-player tab list means 40 PAPI parses per second, all on the main thread.

Learning data changes slowly, so 500 ms refreshes are pointless and burn CPU. Always raise it for `lle`:

```yaml
placeholder-refresh-intervals:
  default-refresh-interval: 500
  "%lle_score%": 5000
  "%lle_rank%": 5000
  "%lle_words%": 5000
  "%lle_accuracy%": 5000
```

The plugin's cache keeps database pressure off, but raising the interval saves main-thread parse overhead.

### First load will be briefly blank

`%lle_rank%` and `%lle_coins_earned%` use async backfill. Those two slots are empty on first load and fill in a few seconds later.

That is by design — a rank query takes 2.5 seconds at 50,000 players, and running that on the main thread would stall ticks. See [Placeholders](Placeholders-EN).

## 2. Leaderboards

Recommended: [AJLeaderboards](https://github.com/ajgeiss0702/ajLeaderboards). Open source, actively maintained, and does exactly one thing: build leaderboards from PAPI numbers.

### Why use it instead of building your own

Its README says:

> "Can be used to make leaderboards from basically any plugin, it just needs to have a PAPI placeholder that returns a number."

It scans all players itself and periodically pulls our placeholders to build boards. We do not need to implement top-N placeholders ourselves — that would be reinventing a wheel, and a worse one.

### How to connect

1. Install AJLeaderboards (requires PlaceholderAPI)
2. Add the placeholders to track:
```text
   /ajlb add %lle_score%
   /ajlb add %lle_words%
   /ajlb add %lle_accuracy_raw%
   ```
3. Display with its placeholders:
```
   %ajlb_lb_<board>_1_alltime_name%     → who is #1
   %ajlb_lb_<board>_1_alltime_value%    → #1's score
   %ajlb_position_<board>_alltime%      → my own position
   ```

`<type>` can be `alltime` / `hourly` / `daily` / `weekly` / `monthly`.

### Pitfall: you must use `_raw`

It only accepts pure numbers. `%lle_accuracy%` returns `85.3%` (percent sign) and `%lle_achievements%` returns `3/22` (slash) — it cannot parse either, and fails silently.

Always use `%lle_accuracy_raw%` / `%lle_achievements_raw%` for leaderboards.

### Display options

It supports holograms, NPCs, signs, and armor stands. A common setup pairs it with [DecentHolograms](https://modrinth.com/plugin/decentholograms) for floating leaderboards.

## 3. Conditional triggers / quests

Recommended: [ConditionalEvents](https://github.com/ajneb97/ConditionalEvents). Free; triggers on placeholders read on a timer.

### What problem it solves

This plugin has no rich custom event set (to be precise: 1.0.7 added three events, but they remain limited). So there is no direct way to tell another plugin "this player just learned a word."

ConditionalEvents' `repetitive` event reads PAPI placeholders on a tick interval and compares them — effectively simulating events with polling:

```yaml
# 7-day check-in streak → reward
streak_reward:
  type: repetitive
  repetitive_time: 1200        # check every 60 seconds
  conditions:
    - '%lle_streak% >= 7'
  actions:
    - 'console: give %player% diamond 3'
    - 'message: &a7-day streak! Here are 3 diamonds.'
```

### The cost

- Latency: seconds at best, not instant
- Main-thread overhead: every check is a PAPI parse
- Empty-string problem: async placeholders like `%lle_rank%` return an empty string on first read, so comparisons fail

So keep `repetitive_time` reasonably large (≥ 600 ticks recommended), and do not use async placeholders in conditions.

## 4. RPG levels / skills

Recommended: [AuraSkills](https://modrinth.com/plugin/auraskills). GPL-3.0, free, publishes a Maven artifact.

### What it enables

Turn "learning English" into combat power: award RPG skill XP for correct answers.

It publishes a Maven Central artifact `dev.aurelium:auraskills-api-bukkit:2.3.3`, so a small plugin can call:

```java
AuraSkillsApi.get().getUser(uuid).addSkillXp(Skills.FARMING, 100);
```

This requires writing code — not achievable through configuration alone. If you don't want to write a plugin, use the ConditionalEvents approach below.

### Config-only approach (no code)

```yaml
# ConditionalEvents: award skill XP every 100 correct answers
skill_xp:
  type: repetitive
  repetitive_time: 1200
  conditions:
    - '%lle_correct% >= 100'
  actions:
    - 'console: auraskills xp add %player% farming 50'
```

## 5. Permissions / titles

Recommended: [LuckPerms](https://modrinth.com/plugin/luckperms). MIT, free, the de facto standard for permissions.

### What it enables

Achievements → permission groups, creating a "learning rank":

```yaml
# Driven by ConditionalEvents
promote_learner:
  type: repetitive
  repetitive_time: 2400
  conditions:
    - '%lle_achievements_raw% >= 10'
    - '!hasPermission: learner_lv2'
  actions:
    - 'console: lp user %player% parent add learner_lv2'
```

### Why it is worth doing

The 22 achievements are otherwise just numbers. Wired to permission groups, they unlock titles, colours, flight, teleport and other real privileges — learning suddenly pays off.

## 6. Economy

Vault is already integrated — no extra configuration needed.

`progress-system.rewards.types.money.enabled` in `config.yml` defaults to `false`; set it to `true` to pay coins.

### Coins only flow out, never in

The current design gives coins for answers, check-ins, challenges, and season settlement, with no sink at all. Long-running servers will inflate.

Add a shop plugin as a coin sink:

| Plugin | Notes | Status |
|---|---|---|
| [EconomyShopGUI](https://www.spigotmc.org/resources/economyshopgui.69927/) | NPC shop selling items | Active |
| [QuickShop-Hikari](https://modrinth.com/plugin/quickshop-hikari) | Player-run shops, more social | Active |

## 7. Multiple servers / proxies

The plugin supports Velocity / BungeeCord cross-server broadcast (`/lea broadcast`).

Hard requirements:

1. You must use MySQL (SQLite is a single-machine file; multiple servers will overwrite each other)
2. All backend servers' system clocks must agree (same timezone + NTP sync)

Clock drift causes misaligned season settlement (worst case: one server pays out twice, another gets an empty season) and wrong review due dates.

See the "multi-server timezone consistency" section in [Configuration](Configuration-EN).

## Not recommended

These look appealing but do not work in practice:

| Plugin | Why not |
|---|---|
| go-cqhttp | Its last release was 2023-10-09 — three years stale. The repo still gets occasional commits, but the community reports it can no longer log in due to Tencent's mandatory login signature checks |
| NapCat / Lagrange | They work, but both are third-party protocol implementations against Tencent's ToS, with ban risk. For a QQ bot, use the official route (below) |

### About QQ bots

If you want players to check their stats from a QQ group, do not use third-party protocol clients. Use Tencent's official path:

1. Apply for a bot at [q.qq.com](https://q.qq.com/), get the AppID and Secret
2. Install [HuHoBot Penguin](https://github.com/HuHoBot/PenguinAgent) (Spigot/Paper adapter)

It connects directly to Tencent's official bot gateway — not reverse-engineered — so there is no ban risk.

> Note: `HuHoBot/KotlinMergeAdapter` and `SpigotAdapter` are the previous generation and are archived. The active line is Penguin — don't follow old tutorials.

#### What this plugin provides

Since 1.0.7 there is a pure-text stats command that works from the console:

```text
/le stats Steve
```

Output is plain text (no colour codes, so it renders correctly in QQ). HuHoBot's `Bird.registerBotCommand` can map a QQ group command to this server command.

> Not verified: whether `Bird.runCommand`'s output is captured and relayed back to QQ has not been tested (that requires a live QQ bot environment). If it isn't captured, you'll need another way to read the output on the HuHoBot side. Treat this as untested.

## Checking for yourself

This page deliberately avoids listing dates and star counts — they change daily and would be wrong within months. To judge whether a plugin is still alive, look at two things:

| What to look at | Where | Why it matters |
|---|---|---|
| Latest release | The repository's Releases page | No release in three years usually means abandoned |
| Whether issues get answered | Open the issue list | Maintainers answer issues |

**Do not rely on commit dates alone.** Some repositories still get occasional commits while their releases stopped long ago — those look alive but are no longer usable.
