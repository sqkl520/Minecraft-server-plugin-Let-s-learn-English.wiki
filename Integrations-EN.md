# Integrations

[简体中文](Integrations) | [English](Integrations-EN)

This plugin exposes its data through PlaceholderAPI and Vault, so anything that reads PAPI can connect to it.

> Maintenance status must be checked yourself, using the method at the end of the page. The plugin ecosystem moves fast — before relying on this page, confirm the other side is still maintained. How to check, and the blind spots of that check, are at the end of the page; this page makes no claim about how current any plugin's status is.

## Tab lists / scoreboards

Recommended: [TAB](https://github.com/NEZNAMY/TAB). Open source, supports 1.21; check that it is still maintained (see the end of the page) before adopting it.

### How to connect

TAB supports PAPI — just write `%lle_*%` in the tablist, header/footer, or sidebar.

```yaml
# TAB's config.yml
header-footer:
  enabled: true
  designs:
    default:
      header:
        - "&6My English Learning"
      footer:
        - "&7Score: &e%lle_score%"
        - "&7Rank: &e%lle_rank%"
        - "&7Combo: &e%lle_longest_streak%"
```

`header` / `footer` must live under `designs.<design-name>`. The current `header-footer` section only accepts `enabled` and `designs`; the old flat `header:` / `footer:` form is reported as an unknown key, `designs` stays empty, and nothing is displayed. The flat-to-designs migration is driven by `config-version`, which is upgraded one step at a time to the latest. A config exported from the current version never triggers it; only a config coming from a much older version walks through the conversion — that is what it is for, not an error.

### You must raise the refresh interval

TAB defaults to `default-refresh-interval: 500` (milliseconds) — twice per second. A 20-player tab list means 40 PAPI parses per second. Those parses run on TAB's own placeholder refreshing thread (`TAB Placeholder Refreshing Thread`), not on the server main thread, but they still consume that thread and CPU. Learning data changes slowly, so 500 ms refreshes burn CPU for nothing. Always raise it per placeholder:

```yaml
placeholder-refresh-intervals:
  default-refresh-interval: 500
  "%lle_score%": 5000
  "%lle_rank%": 5000
  "%lle_words%": 5000
  "%lle_accuracy%": 5000
```

The plugin's cache keeps database pressure off; raising the interval saves parse overhead and CPU on TAB's refreshing thread.

### First load will be briefly blank

`%lle_rank%` and `%lle_coins_earned%` use async backfill. Those two slots are empty on first load and fill in a few seconds later. A rank query takes 2.5 seconds at 50,000 players, and running that on the main thread would stall ticks, so it can only be asynchronous. See [Placeholders](Placeholders-EN).

## Leaderboards

Recommended: [AJLeaderboards](https://github.com/ajgeiss0702/ajLeaderboards). Open source, and it does exactly one thing: build leaderboards from PAPI numbers. Check that it is still maintained (see the end of the page) before adopting it.

### Why use it instead of building your own

Its README says:

> "Can be used to make leaderboards from basically any plugin, it just needs to have a PAPI placeholder that returns a number."

It builds boards by adding players as they log in, so an existing server is not covered automatically: players who are online when you set it up, and anyone who logs in afterwards, get on the board (online players are refreshed on its timer), but players who were already offline and never log in again will not appear on their own — backfill them with `/ajlb updatealloffline <board> start` (check progress with `/ajlb updatealloffline <board> progress`). Its config also has `offline-update-boards` (empty by default, which disables the feature) for periodically scanning offline players, but you still have to list the boards yourself. We do not need to implement top-N placeholders ourselves — that would be reinventing a wheel, and a worse one.

### How to connect

1. Install AJLeaderboards (requires PlaceholderAPI)
2. Add the placeholders to track:
```text
   /ajlb add %lle_score%
   /ajlb add %lle_words%
   /ajlb add %lle_accuracy_raw%
   ```
3. Backfill existing offline players (without this, anyone who was already offline before setup and never logs in again gets no position):
```text
   /ajlb updatealloffline <board> start
   ```
4. Display with its placeholders:
```text
   %ajlb_lb_<board>_1_alltime_name%     → who is #1
   %ajlb_lb_<board>_1_alltime_value%    → #1's score
   %ajlb_position_<board>_alltime%      → my own position
   ```

`<type>` can be `alltime` / `hourly` / `daily` / `weekly` / `monthly`.

### Pitfall: you must use `_raw`

It only accepts pure numbers, so always use `%lle_accuracy_raw%` / `%lle_achievements_raw%` for leaderboards: `%lle_accuracy%` returns `85.3%` (percent sign) and `%lle_achievements%` returns `3/22` (slash) — it cannot parse either and fails silently.

### Display options

It supports holograms, NPCs, signs, and armor stands. A common setup pairs it with [DecentHolograms](https://modrinth.com/plugin/decentholograms) for floating leaderboards.

## Conditional triggers / quests

Recommended: [ConditionalEvents](https://github.com/ajneb97/ConditionalEvents). Free; implements conditional triggers by reading placeholders on a timer.

### What problem it solves

This plugin has three custom Bukkit events — `PlayerWordLearnedEvent` / `PlayerQuizCompleteEvent` / `PlayerAchievementUnlockEvent` — so a plugin that can write listeners can connect directly. ConditionalEvents itself only reads PAPI and cannot consume events, so its `repetitive` event reads placeholders on a tick interval and compares them, effectively simulating events with polling:

```yaml
# 7-day check-in streak → reward
# Three things that must be right: the top-level Events:, the default: action group, and console_command
Events:
  streak_reward:
    type: repetitive
    repetitive_time: 1200        # check every 60 seconds
    conditions:
      - '%lle_streak% >= 7'
    actions:
      default:
        - 'console_command: give %player% diamond 3'
        - 'message: &a7-day streak! Here are 3 diamonds.'
```

### The cost

- Latency: seconds at best, not instant
- Main-thread overhead: every check is a PAPI parse, so keep `repetitive_time` at ≥ 600 ticks
- Empty strings: async placeholders like `%lle_rank%` return an empty string on first read, so the comparison fails — do not use them in conditions

## RPG levels / skills

Recommended: [AuraSkills](https://modrinth.com/plugin/auraskills). GPL-3.0, free, publishes a Maven artifact.

### What it enables

Turn "learning English" into server combat power: award RPG skill XP for correct answers.

### Calling the API in code

It publishes a Maven Central artifact `dev.aurelium:auraskills-api-bukkit:2.3.3`, so a small plugin can call:

```java
AuraSkillsApi.get().getUser(uuid).addSkillXp(Skills.FARMING, 100);
```

This requires writing code — it cannot be done through configuration alone. If you don't want to write a plugin, use the option below.

### Config-only approach

```yaml
# ConditionalEvents: once total correct answers reach 100, award skill XP on every check
Events:
  skill_xp:
    type: repetitive
    repetitive_time: 1200
    conditions:
      - '%lle_correct% >= 100'
    actions:
      default:
        - 'console_command: skills xp add %player% farming 50'
```

The command is `skills`, not `auraskills`: AuraSkills' skill command is `/skills` with `/sk` and `/skill` as default aliases (set in its own `config.yml` under `commands.skills.aliases` and freely changeable), and `xp add` hangs off it. Also note that `repetitive` fires every cycle while the condition holds — it does not mean "once per 100 answers". Add `one_time: true` for once per player, or `cooldown: <seconds>` to rate-limit.

## Permissions / titles

Recommended: [LuckPerms](https://modrinth.com/plugin/luckperms). MIT, free, the de facto standard for permissions.

### What it enables

Achievements → permission groups, creating a "learning rank":

```yaml
# Driven by ConditionalEvents
Events:
  promote_learner:
    type: repetitive
    repetitive_time: 2400
    # anyone who already holds this node skips the whole event
    ignore_with_permission: lle.rank.learner_lv2
    conditions:
      - '%lle_achievements_raw% >= 10'
    actions:
      default:
        - 'console_command: lp user %player% permission set lle.rank.learner_lv2 true'
```

`ignore_with_permission` goes through Bukkit's `player.hasPermission(...)`, so it understands **permission nodes only, never LuckPerms group names**. That is why the example uses a node like `lle.rank.learner_lv2` and grants it with `permission set`; `lp user ... parent add learner_lv2` grants a group, and `hasPermission("learner_lv2")` is permanently false for it, so the dedupe silently stops working and the event fires again every cycle.

ConditionalEvents supports only text/number comparisons (`==`, `!=`, `contains`, `startsWith`, `>=` and so on) — there is no `!hasPermission:` condition, and copying that line makes the whole condition line permanently false so the event never fires. To dedupe by group rather than by node you have to compare a group placeholder as text (for example LuckPerms' `%luckperms_primary_group_name%`).

### Why it is worth doing

The 22 achievements are otherwise just numbers. Wired to permission groups, they unlock titles, colours, flight, teleport and other real privileges — learning suddenly pays off.

## Economy

Vault is already integrated — no extra configuration needed.

`progress-system.rewards.types.money.enabled` in `config.yml` defaults to `false`; set it to `true` to pay coins.

### Coins only flow out, never in

The current design gives coins for answers, check-ins, challenges, and season settlement, with no sink at all. Long-running servers will inflate. Add a shop plugin as a coin sink:

| Plugin | Notes | Status |
|---|---|---|
| [EconomyShopGUI](https://www.spigotmc.org/resources/economyshopgui.69927/) | NPC shop selling items | maintenance status: verify yourself using the method at the end of this page |
| [QuickShop-Hikari](https://modrinth.com/plugin/quickshop-hikari) | Player-run shops, more social | maintenance status: verify yourself using the method at the end of this page |

## Multiple servers / proxies

Full deployment instructions for Velocity and BungeeCord are on their own page: [Velocity Networks](Velocity-EN).

The short version: you must use MySQL (SQLite is a single-machine file; multiple servers overwrite each other), all backends' clocks must agree, and `proxy.server-name` plus `proxy.inbound-secret` must be configured. The secret matters because Bukkit dispatches proxied plugin messages and payloads sent by player clients to the same callback, so without it any player with a modified client can forge announcements, achievement unlocks, and season settlements — see [Velocity Networks](Velocity-EN) for the details.

## Not recommended

These look appealing but do not work in practice:

| Plugin | Why not |
|---|---|
| go-cqhttp | Its last release was 2023-10-09 — three years stale (verified on the Releases page). The repo still gets occasional commits, but the community reports (not tested in this check) that it can no longer log in due to Tencent's mandatory login signature checks |
| NapCat / Lagrange | They work, but both are third-party protocol implementations against Tencent's ToS, with ban risk. For a QQ bot, use the official route (below) |

### About QQ bots

If you want players to check their stats from a QQ group, **do not use third-party protocol clients**. Use Tencent's official path:

1. Apply for a bot at [q.qq.com](https://q.qq.com/), get the AppID and Secret
2. Install [HuHoBot Penguin](https://github.com/HuHoBot/PenguinAgent) (Spigot/Paper adapter)

It connects directly to Tencent's official bot gateway — not a reverse-engineered protocol — so there is no ban risk.

> Note: `HuHoBot/KotlinMergeAdapter` and `SpigotAdapter` are the previous generation and are archived. The active line is Penguin — don't follow old tutorials.

#### What we provide on our side

This plugin provides a pure-text stats command, `/le stats <player>`, that works from the console:

```text
/le stats Steve
```

The output is plain text (no colour codes, so it renders correctly in QQ). HuHoBot's `Bird.registerBotCommand` can map a QQ group command to this server command.

> Not verified: whether `Bird.runCommand`'s output can be captured and relayed back to QQ has not been tested (that requires a live QQ bot environment). If it isn't captured, you'll need another way to read the output on the HuHoBot side. Treat this as untested.

## Checking for yourself

This page deliberately avoids listing dates and star counts — they change daily and would be wrong within months. To judge whether a plugin is still alive, look at two things:

| What to look at | Where | Why it matters |
|---|---|---|
| Latest release | The repository's Releases page | No release in three years usually means abandoned |
| Whether issues get answered | Open the issue list and read the recent few | Someone maintains it only if someone answers |

**Do not rely on commit dates alone.** Some repositories still get occasional commits while their releases stopped long ago — those look alive but are no longer usable.
