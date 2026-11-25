# Placeholders

[简体中文](Placeholders) | [English](Placeholders-EN)

With [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed, this plugin registers a `lle` expansion so scoreboards, tab lists, and holograms can display learning data.

**Run `/papi list` and confirm `lle` is listed** — that means it is connected.

---

## Full placeholder list

### Learning stats

| Placeholder | Returns | Example |
|---|---|---|
| `%lle_score%` | Total learning score | `12480` |
| `%lle_words%` | Words learned | `236` |
| `%lle_accuracy%` | Accuracy, with percent sign | `85.3%` |
| `%lle_accuracy_raw%` | Accuracy, **bare number** | `85.3` |
| `%lle_sessions%` | Total learning sessions | `42` |
| `%lle_correct%` | Total correct answers | `1032` |
| `%lle_incorrect%` | Total incorrect answers | `178` |

### Rank and achievements

| Placeholder | Returns | Example |
|---|---|---|
| `%lle_rank%` | Overall rank | `#7` / `Unranked` |
| `%lle_achievements%` | Achievement progress | `3/22` |
| `%lle_achievements_raw%` | Unlocked count, **bare number** | `3` |
| `%lle_achievement_<id>%` | Single achievement state | `✓` / `✗` |

For `%lle_achievement_<id>%`, `<id>` is listed in [Commands](Commands-EN) — e.g. `%lle_achievement_first_word%`. Unknown ids return `null` (letting other expansions handle them).

### Streaks and coins

| Placeholder | Returns | Example |
|---|---|---|
| `%lle_streak%` | Current daily check-in streak | `12` |
| `%lle_longest_streak%` | Longest answer combo | `25` |
| `%lle_coins_earned%` | Lifetime coins earned | `3200` |

> `streak` is the **check-in** streak; `longest_streak` is the **answer combo** streak. They are not the same thing.

### Seasons

| Placeholder | Returns | When seasons are off |
|---|---|---|
| `%lle_season%` | Current season number | empty string |
| `%lle_season_days_left%` | Days remaining | empty string |
| `%lle_season_rank%` | Season rank | empty string |

### Duels and review

| Placeholder | Returns | Notes |
|---|---|---|
| `%lle_duel_wins%` | Duel wins | Empty string on first read; filled in once loaded |
| `%lle_review_due%` | Words due for review | **Currently always empty** — see below |

---

## For third-party plugins doing numeric comparison

This section is for plugins like **AJLeaderboards / Autorank / ConditionalEvents** that need to read a number.

### Why `_raw` exists

Placeholders with symbols **cannot be compared numerically**:

| Placeholder | Returns | `parseDouble` / `parseInt` |
|---|---|---|
| `%lle_accuracy%` | `85.3%` | ✗ fails |
| `%lle_accuracy_raw%` | `85.3` | ✓ works |
| `%lle_achievements%` | `3/22` | ✗ fails |
| `%lle_achievements_raw%` | `3` | ✓ works |

So for leaderboards and conditions, **always use the `_raw` variant**.

### Why `%lle_review_due%` is empty

This is a **deliberate** blank, not unfinished work.

Counting words due for review requires querying the `word_progress` table, and PAPI's `onRequest` runs on the **main thread** — querying the database there turns scoreboard refreshes into tick stalls. No "read cache only, return unknown on miss" accessor exists yet, so this placeholder honestly stays blank.

**An empty string on a scoreboard is just an empty slot; it misleads no one.** It will return real numbers once that accessor exists.

---

## Privacy rules (important)

Players can turn off two switches in their profile. When off, placeholders are masked **for everyone except themselves**.

### Two gates

| Switch | Effect when off |
|---|---|
| **Show in square** (`showInSquare`) | **All** placeholders read by others become a privacy placeholder (`rank` is the exception — it shows "Unranked") |
| **Show results** (`showResults`) | The results family (`score` / `words` / `accuracy` / `sessions` / `correct` / `incorrect` / `achievements` / and their `_raw` aliases) becomes a privacy placeholder |

**Reading your own data is never affected.**

### Which placeholder is exempt from `showResults`

`%lle_streak%` is deliberately **not** in the results family: it measures "did you show up each day" and reveals nothing about right or wrong answers.

### Recommendation

**Resolve `%lle_*%` only for the player themselves.** If you need "view someone else", use the relational entry `%rel_lle_<params>%` — it receives the real viewer identity and applies the privacy gates correctly.

---

## Performance

### Caching

Placeholder results are cached for **30 seconds** per **(player, parameter, perspective, language)**. High-frequency scoreboard refreshes will not repeatedly hit the database.

### Special handling for rank and coins

`%lle_rank%` and `%lle_coins_earned%` sit on top of database queries (rank is an `O(players)` count query — 2.5 seconds at 50,000 players). They use **async backfill**:

1. Cache hit → return immediately (zero IO)
2. Expired but has an old value → **return the old value** while refetching in the background (stale-while-revalidate)
3. Never read before → return an **empty string** and refetch in the background

**So the rank slot is blank on first load and fills in a few seconds later.** That is by design, not a bug.

> An earlier version had a defect where rank went blank every 30 seconds like clockwork. Returning the stale value instead of an empty string fixed it.

### Connecting high-refresh plugins like TAB

**TAB refreshes placeholders every 500 ms by default.** A 20-player tab list means 40 parses per second, all on the main thread.

The plugin's caching keeps database pressure off, but refreshing learning data every 500 ms is pointless (the data changes slowly). **Raise the refresh interval for `lle` placeholders**:

```yaml
# TAB's config.yml
placeholder-refresh-intervals:
  default-refresh-interval: 500
  "%lle_score%": 5000
  "%lle_rank%": 5000
  "%lle_words%": 5000
```

See [Integrations](Integrations-EN) for details.

---

## Failure behaviour

| Situation | Returns |
|---|---|
| Unknown placeholder name | `null` (PAPI convention — lets other expansions try) |
| Player data not loaded yet | `0` |
| Background read failed | empty string (never fabricates a number); retried next round |

**It never returns a fake number.** A failed rank read returns an empty string, not `#0` — "unknown" and "rank 0" are different things.
