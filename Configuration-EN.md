# Configuration

[简体中文](Configuration) | [English](Configuration-EN)

The main config lives at `plugins/LetsLearnEnglish/config.yml` and is densely commented (in Chinese) — most of the time you can just follow the comments.

This page covers only the **easy-to-trip-over parts** and **what to do when a change doesn't take effect**.

---

## 1. What to reload

Most settings apply after `/lea reload`, **but a subset is read once at startup and requires a restart**.

### What `/lea reload` does reload

- Most of `config.yml` (including every module `enabled` switch)
- `ai_config.yml`'s `api-key`, `ai-chat.*`, and scenario files
- `achievements-config.yml`
- `messages/zh.yml` and `messages/en.yml` (with **merge-style** upgrade when the version is behind)
- Every word bank under `words/`
- GUI layout and sound caches
- The statistics service (`statistics-server.*` — reload restarts the HTTP server)

### What requires a restart (important)

| Key | Why |
|---|---|
| `general.auto-save-interval` | The save task's period is fixed when scheduled; reload does not reschedule |
| `general.backup.enabled` / `.interval` / `.max-backups` | The backup task is only scheduled at startup |
| `general.check-updates` | Only decides at startup whether to check online |
| `daily-reminder.reminder-hours` | The hour set is frozen into a constant when scheduled |
| `tts.enabled` / `tts.cache-days` / `tts.voicerss-api-key` | `TtsManager` is constructed once at startup |
| `progress-system.leaderboard.update-interval` | Leaderboard refresh period is fixed when scheduled |
| `word-system.review.intervals` / `.mastered-review-interval-days` | The interval array is frozen in the constructor |
| `database.*` (`type` / `sqlite.*` / `mysql.*`) | The database connection is established only at startup |

### Switches that turn off but not back on

These share a trait: **if they were `false` at startup, changing back to `true` requires a restart** (the task was never scheduled).

| Switch | Behaviour |
|---|---|
| `daily-reminder.enabled` | On at startup → reload can turn it off; off at startup → restart to turn on |
| `word-system.review.enabled` | Same |
| `general.backup.enabled` | **Stricter**: read once at startup only — changing to `false` via reload will not stop an already-scheduled backup task |

---

## 2. Module switches

Use switches to turn features off, **not permissions** (permission nodes only cover the three admin nodes — see [Commands](Commands-EN)).

| Switch | When off |
|---|---|
| `server.enabled` | Master switch — everything off |
| `word-system.enabled` | Learning, review, wrong-answer notebook |
| `ai-chat.enabled` | AI conversation |
| `social.enabled` | Square feed and cheers |
| `duel.enabled` | Word duels |
| `checkin.enabled` | Check-in |
| `daily-challenges.enabled` | Daily challenges |
| `progress-system.enabled` | Leaderboards, achievements, rewards |
| `class-system.enabled` | Classes |
| `onboarding.enabled` | Onboarding |

All read live — reload applies them immediately.

> **Turning a feature off does not delete data.** Everything is intact when re-enabled.

---

## 3. Economy

### Coins are off by default

```yaml
progress-system:
  rewards:
    money:
      enabled: false      # ← disabled by default
      base-amount: 10.0
      combo-bonus: true
```

**This is deliberate**: installing Vault and actually paying money are two separate decisions, and the owner confirms before money starts moving.

With `enabled: true`, correct answers, check-ins, daily challenges, and season settlement will really transfer coins.

### Daily cap

```yaml
money:
  daily-cap: 500      # max coins per player per day; 0 = unlimited
```

Prevents farming. Past the cap, answers still work — only coins stop, and the player is told.

---

## 4. Quiz modes

```yaml
word-system:
  modes:
    spelling:
      enabled: true
      case-sensitive: false
    choice:
      enabled: true
      option-count: 4        # clamped to [2, 4]
    fill_blank:
      enabled: true
      show-first-letter: true
```

### The default mode is `choice`

Bare `/le word` prefers `choice`. That is the established design — multiple choice is friendliest to beginners.

If all three modes are disabled, `/le word` replies that no learning mode is available.

### Naming note

The canonical key for fill-in-the-blank is `fill_blank` (**underscore**). The legacy `fill-blank` (hyphen) is still read, with the new name taking precedence.

---

## 5. Spaced repetition

```yaml
word-system:
  review:
    enabled: true
    intervals: [1, 6, 24, 72, 168]    # hours: 1h / 6h / 1d / 3d / 7d
    mastery-threshold: 0.85            # leave the review pool at 85% mastery
    mastered-review-interval-days: 30  # mastered words reviewed every 30 days
```

**`intervals` requires a restart** (frozen in the constructor).

Meaning: after a correct answer, review in 1 hour; then 6 hours; then 24 hours… A wrong answer resets to the first interval.

---

## 6. AI conversation

```yaml
ai-chat:
  enabled: true
  api-url: "https://api.deepseek.com/v1/chat/completions"
  max-tokens: 128
  daily-limit: 20          # turns per player per day
```

The API key lives in a **separate** `ai_config.yml` (never committed):

```yaml
api-key: "sk-your-key-here"
```

### Turn it off if you don't want AI

```yaml
ai-chat:
  enabled: false
```

`/le dialogue` is then refused; nothing else is affected. **You do not need to delete the key file.**

### About cost

AI conversation is billed per use (DeepSeek's API). There are daily turn limits and cooldowns, but if you configure it, it costs money.

---

## 7. Multi-server timezone consistency (hard requirement)

When running several backend servers sharing data via MySQL:

1. **You must use MySQL** (SQLite is a single-machine file; multiple servers overwrite each other)
2. **All servers' system clocks must agree**

### Why

Season windows are derived as a pure function of "anchor date + fixed duration" at local-day granularity. All servers must share a timezone, otherwise:

- Season boundaries misalign: server A thinks today is day 30, server B thinks day 31
- Worst case: one server pays out twice, another gets an empty season
- Review due dates compute incorrectly

### How to verify

```bash
timedatectl

# You should see the same timezone with NTP sync on:
#   Time zone: Asia/Shanghai (CST, +0800)
#   System clock synchronized: yes
```

`season.anchor-date` must be **identical** across all servers' `config.yml`.

---

## 8. Database

### SQLite (default)

Zero configuration. The file is `plugins/LetsLearnEnglish/playerdata.db`.

**Stop the server before backing up** — in WAL mode, copying only the `.db` file misses unmerged transactions. See [Maintenance](Maintenance-EN).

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

The JDBC driver is shaded into the plugin JAR; nothing extra to install.

**Changing `database.*` requires a restart** (the connection is established only at startup).

---

## 9. Statistics panel

```yaml
statistics-server:
  enabled: false            # off by default
  bind-address: "127.0.0.1" # localhost only
  port: 8080
  ip-whitelist:
    - "127.0.0.1"
  auth:
    username: "admin"
    password: "changeme"    # ← change this!
  cache-seconds: 120
```

### Before exposing this to the internet

1. **Change the default password** (`changeme` is plaintext)
2. Make sure `ip-whitelist` contains only networks you trust
3. Preferably put it behind a reverse proxy with HTTPS

### Why the cache is 120 seconds

Each panel refresh runs several full-table aggregates; "distinct words answered" alone takes about 4.8 seconds on a 50,000-player database. Those queries hold the database connection lock the whole time — without caching, every 60 seconds the whole server's database operations would queue for 5 seconds.

---

## 10. Language files

`messages/zh.yml` and `messages/en.yml`.

### Your edits survive upgrades

Upgrades use a **merge-style** process: your custom values are kept, new keys are added, obsolete keys are retained, and a `.bak` snapshot is made before upgrading.

So you can safely edit messages — upgrades will not overwrite them.

### Don't touch the version number

`config-version` at the top of both files is the merge gate's reference. **Editing text does not require changing it**; only adding new keys does (and that is the plugin author's job).

---

## Full default config

The default config is 740+ lines, fully commented in Chinese. Read `plugins/LetsLearnEnglish/config.yml` directly — this page does not duplicate it, to avoid the two drifting apart.

The comments usually explain **why** something is designed that way; read them before changing something.
