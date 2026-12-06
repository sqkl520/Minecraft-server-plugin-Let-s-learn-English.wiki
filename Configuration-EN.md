# Configuration

[简体中文](Configuration) | [English](Configuration-EN)

The main config lives at `plugins/LetsLearnEnglish/config.yml` and is densely commented (in Chinese) — most of the time you can just follow the comments.

## What to reload

`/lea reload` covers most settings, but a subset of keys is read once at startup and requires a restart.

### What `/lea reload` does reload

- Most of `config.yml` (including every module `enabled` switch)
- `ai_config.yml`'s `api-key`, `ai-chat.*`, and scenario files
- `achievements-config.yml`
- `messages/zh.yml` and `messages/en.yml` (with merge-style upgrade when the version is behind)
- Every word bank under `words/`
- GUI layout and sound caches
- The statistics service (`statistics-server.*` — reload restarts the HTTP server)

### What requires a restart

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

All three of these schedule their recurring task only at startup, so "`false` at startup" means the task was never scheduled at all — flipping it back to `true` only takes effect on the next start.

| Switch | Behaviour |
|---|---|
| `daily-reminder.enabled` | On at startup → reload can turn it off; off at startup → restart to turn on |
| `word-system.review.enabled` | Same |
| `general.backup.enabled` | Stricter: read once at startup only — changing to `false` via reload will not stop an already-scheduled backup task |

## Module switches

Use switches to turn features off, not permissions (permission nodes only cover a few admin/content entry points — see [Commands](Commands-EN)). Every key in the table below is read live, so reload applies immediately; turning a feature off does not delete data, and player progress is intact when you turn it back on.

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

## Economy

### Coins are off by default

```yaml
progress-system:
  rewards:
    types:
      money:
        enabled: false      # disabled by default
        base-amount: 10.0
        combo-bonus: true
```

Installing Vault and actually paying money are two separate decisions. Coins require three gates to be true at once — `progress-system.enabled`, `progress-system.rewards.enabled`, and `progress-system.rewards.types.money.enabled` (the first two are on by default) — plus Vault being online. Correct answers, check-ins, daily challenges, and season settlement all go through this gate.

### Daily cap

```yaml
money:
  daily-cap: 500      # max coins per player per day; 0 = unlimited
```

Prevents farming. Past the cap, answers still work — only coins stop, and the player is told.

## Quiz modes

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

Bare `/le word` uses `choice`. When `choice` is disabled it falls back to `spelling` → `fill_blank`; if all three are off, the plugin replies with `word.no-modes-enabled` (which tells the player to contact the admin).

### Naming note

The canonical key for fill-in-the-blank is `fill_blank` (underscore). The legacy `fill-blank` (hyphen) is still read, with the new name taking precedence.

## Spaced repetition

```yaml
word-system:
  review:
    enabled: true
    intervals: [1, 6, 24, 72, 168]    # hours: 1h / 6h / 1d / 3d / 7d
    mastery-threshold: 0.85            # marks "mastered" at 85%: excludes from new words only, not review
    mastered-review-interval-days: 30  # low-frequency cycle after every interval step is spent — unrelated to mastery
```

`intervals` and `mastered-review-interval-days` both require a restart (frozen at construction).

What `mastery-threshold` means: a word whose mastery reaches this value is marked "mastered" and **is no longer drawn into new learning sessions' word pool**; the same threshold is what `PlayerWordLearnedEvent` uses to detect a crossing. It does **not** affect the review queue — due dates are derived entirely from the `intervals` steps plus `reviewCount`: after a correct answer, review in 1 hour; then 6 hours; then 24 hours… A wrong answer resets to the first interval; once every interval has been completed the word enters the `mastered-review-interval-days` low-frequency pool (that is `reviewCount` running out, and has nothing to do with mastery).

## AI conversation

```yaml
ai-chat:
  enabled: true
  api-url: "https://api.deepseek.com/v1/chat/completions"
  max-tokens: 128
  daily-round-limit: 30    # rounds per player per day; 0 or negative = unlimited
```

The API key lives in a separate `ai_config.yml` (not in version control; the plugin does not generate it, you must create it yourself):

```yaml
api-key: "YOUR_API_KEY_HERE"    # replace with the real sk-... key
```

Only an **empty value, a missing key, or the literal `YOUR_API_KEY_HERE`** is treated as "not configured": the plugin logs a WARNING and disables AI. A placeholder-looking string such as `sk-your-key-here` is taken as a **real key** and sent to DeepSeek, and only a 401 response then opens the auth circuit breaker — so always replace the sample with a real key, never leave it as-is.

### Turn it off if you don't want AI

Setting `ai-chat.enabled` to `false` makes `/le dialogue` refuse; nothing else is affected, and you do not need to delete the key file.

### About cost

AI conversation is billed per use (DeepSeek's API). The daily round limit and cooldown are only rate limits — if you configure it, it costs money.

## Multi-server timezone consistency

When running several backend servers sharing data:

1. You must use MySQL (SQLite is a single-machine file; multiple servers overwrite each other)
2. All servers' system clocks must agree

### Why

Season windows are derived as a pure function of "anchor date + fixed duration" at local-day granularity. A timezone mismatch shifts the season boundaries — server A thinks today is day 30, server B thinks day 31; worst case one server pays out twice while another gets an empty season. Review due dates compute incorrectly too.

### How to verify

```bash
# check the timezone
timedatectl

# You should see the same timezone with NTP sync on:
#   Time zone: Asia/Shanghai (CST, +0800)
#   System clock synchronized: yes
```

`season.anchor-date` must be identical in every backend's `config.yml`; changing `duration-days` or `anchor-date` requires changing all servers and reloading them together.

The full proxy deployment (inbound signing, `proxy.server-name`, loop suppression, cross-server cache limits) is on the [Velocity Networks](Velocity-EN) page.

## Database

### SQLite (default)

Zero configuration. The file is `plugins/LetsLearnEnglish/playerdata.db`.

**Manual backups must be taken with the server stopped** — in WAL mode, copying only the `.db` file misses unmerged transactions. See [Maintenance](Maintenance-EN).

### MySQL

```yaml
database:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: letslearnenglish
    username: youruser
    password: yourpassword
    table-prefix: "lle_"
```

The JDBC driver is shaded into the plugin JAR; nothing extra to install.

**Changing `database.*` requires a restart** (the connection is established only at startup).

## Statistics panel

```yaml
statistics-server:
  enabled: false            # off by default
  bind-address: "127.0.0.1" # localhost only
  port: 8080
  ip-whitelist:               # CIDR supported
    - "127.0.0.1"
    - "192.168.1.0/24"        # private-network example from the defaults
  auth:
    username: "admin"
    password: "changeme"    # ← change this!
  cache-seconds: 120
```

### Before exposing this to the internet

1. Change the default password (`changeme` is plaintext)
2. Make sure `ip-whitelist` contains only networks you trust
3. Preferably put it behind a reverse proxy with HTTPS

### Why the cache is 120 seconds

Each panel refresh runs 6 aggregate reads (5 counts plus one 7-day curve whose implementation issues 2 separate SQL statements — 7 statements in total). One of them — "distinct words answered by players" — takes about 4.8 seconds on a 50,000-player database, and the 5 counts together take about 5.5 seconds (the 7-day curve is extra). Those queries hold the single database connection lock the entire time — without caching, every 60 seconds the whole server's database operations would queue for 5+ seconds.

## Language files

`messages/zh.yml` and `messages/en.yml`.

### Your edits survive upgrades

Upgrades merge language files: your edited values are kept, new keys are added, obsolete keys are retained, and a `.bak` snapshot is taken before upgrading. Upgrades do not overwrite your text.

### Don't touch the version number

`config-version` at the top of both files is the merge gate's reference. Editing text does not require changing it; only adding new keys does (and that is the plugin author's job).

## Full default config

The default config is 850+ lines, fully commented in Chinese. `plugins/LetsLearnEnglish/config.yml` is the source of truth.

The comments on key sections usually explain why something is designed that way; read them before changing something.
