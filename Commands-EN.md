# Commands

[简体中文](Commands) | [English](Commands-EN)

Two command groups: `/le` for players, `/lea` for administrators.

---

## Permissions up front

**There is no permission gate on `/le`** — every player can use it by default. To turn features off, use the **module switches** in `config.yml` (`word-system.enabled`, `duel.enabled`, etc.).

Only two rows in the entire player command table are actually permission-controlled: `/le load_scenario` and `/le duel cancel`.

Granting players `letslearnenglish.*` nodes **has no effect** — those features never check permissions.

> Early docs told people to grant `letslearnenglish.use` / `.word.*` / `.dialogue.*` / `.progress.*`. **None of those four were ever checked by code**, and they were removed in R12. If you granted them, they can be safely deleted — deleting them changes nothing.

---

## Player commands `/le`

Aliases: `/learnenglish`, `/learn`, `/english`

### Learning

| Command | Description |
|---|---|
| `/le` or `/le menu` | Open the main menu |
| `/le word` | Open the word bank selection screen |
| `/le word <tier>` | Start a quiz directly |
| `/le word <tier> <mode>` | Start a quiz with a specific mode |
| `/le review` | See due review words and start reviewing |
| `/le wrong` | Open the wrong-answer notebook (words missed 3+ times) |

**Quiz modes**:

| Argument | Mode | Gameplay |
|---|---|---|
| `spelling` | Spelling | See Chinese, type the English word |
| `choice` | Multiple choice | See Chinese, pick from 4 options (**the default**) |
| `fill_blank` | Fill in the blank | See an English sentence, fill in the missing word |

> The legacy name `fill-blank` (hyphen) is still accepted.

**Word bank tiers**: `beginner` / `intermediate` / `advanced`

```bash
/le word beginner choice        # beginner tier, multiple choice
/le word intermediate spelling  # intermediate tier, spelling
```

### AI conversation

| Command | Description |
|---|---|
| `/le dialogue` | Open scenario selection |
| `/le dialogue <scenario>` | Start that scenario (run again to exit) |
| `/le history` | View conversation history and AI feedback |
| `/le save_scenario <name>` | Export the current scenario as a share code |
| `/le load_scenario <code>` | Import a shared scenario code |

**Built-in scenarios**: `airport`, `restaurant`, `shopping`, `hotel`, `hospital`, `free_talk`

```bash
/le dialogue restaurant
```

### Stats and social

| Command | Description |
|---|---|
| `/le progress` or `/le profile` | View your own profile |
| `/le profile <player>` | View someone else's profile (refused if they are hidden) |
| `/le stats` | Same as above — opens the profile GUI |
| `/le stats <player>` | **Plain-text** stats (works from console — see below) |
| `/le leaderboard` | Leaderboards |
| `/le challenge` | Today's challenge progress |
| `/le square [mode]` | English square (`feed` / `weekly` / `monthly` / `alltime` / `all`) |
| `/le duel <player>` | Challenge someone to a word duel |
| `/le duel accept` | Accept a duel invitation |
| `/le duel quit` | Leave a duel |
| `/le checkin` | Daily check-in |
| `/le season` | Current season and your rank |
| `/le class` | Your class and class leaderboard |
| `/le guide` | Onboarding progress |
| `/le help` | Help |

---

## `/le stats <player>` (works from console)

This command is **different from the rest** — plain text output, no GUI, and **callable from the console**.

### Why it exists

Server owners wanted players to check stats from a QQ bot. Bots execute commands as the **console**, but `/le stats` opens a GUI — the console cannot open a GUI, and GUI content cannot be relayed to a QQ group.

So there is a separate plain-text path.

### Usage

```
/le stats Steve
```

Output looks like:

```
===== Steve's learning stats =====
Total score: 12480
Correct / incorrect: 1032 / 178
Accuracy: 85.3%
Sessions: 42
Achievements: 3/22
```

**No colour codes** (a `§6` would render as garbage in QQ).

### Privacy

When a player queries someone else who has turned off either "show in square" or "show results", they see:

```
===== Steve's learning stats =====
This player has hidden their results
```

**Console queries bypass both gates** — otherwise the owner could not query anyone.

### Difference from bare `/le stats`

| | `/le stats` | `/le stats <player>` |
|---|---|---|
| Output | Opens the profile GUI | Plain text |
| Console | ✗ refused | ✓ works |
| Arguments | none | exactly one player name |

**The no-argument form is unchanged** — still opens the GUI.

---

## Admin commands `/lea`

Alias: `/learnadmin`

| Command | Description | Permission |
|---|---|---|
| `/lea reload` | Hot-reload config, AI section, word bank, messages, sounds, stats service | `admin` |
| `/lea info` | Version, compatibility, database type | `admin` |
| `/lea export` | Export online player data to CSV (into `exports/`) | `admin` |
| `/lea reset <player>` | Reset a player's data (two-step confirmation) | `admin` |
| `/lea exportwordbank <tier>` | Export a word bank to YAML | `admin` |
| `/lea importwordbank <file>` | Import a word bank YAML | `admin` |
| `/lea broadcast <message>` | Cross-server broadcast (requires Velocity / BungeeCord) | `admin` |
| `/lea duel cancel <player>` | Force-dissolve a duel (no winner) | `admin` |
| `/lea report <player\|all> [period]` | Generate a parent/teacher report (TXT) | `report` or `admin` |
| `/lea class create\|delete\|add\|remove\|list` | Class management | `admin` |
| `/lea ignore-update` | Ignore this startup's update notice | `admin` |
| `/lea help` | Admin help | `admin` |

### Resetting player data is two-step

```
/lea reset Steve           # first run: confirmation prompt only
/lea reset Steve confirm   # second run: actually executes
```

Guards against slips.

### Report command

```
/lea report Anna week      # Anna's report for this week
/lea report Anna lastweek  # last week
/lea report Anna 30d       # last 30 days
/lea report all            # whole-server comparison (capped at 50, truncation noted)
```

Reports land in `plugins/LetsLearnEnglish/exports/reports/` as plain-text files for parents or teachers.

> **`/lea report` can be granted to teachers on its own**, without reset / reload / broadcast. That is the entire reason `letslearnenglish.report` exists.

---

## Permission nodes

**Three nodes, no fourth.**

| Node | Covers | Default |
|---|---|---|
| `letslearnenglish.admin` | All `/lea` subcommands (except `report`), `/le duel cancel`, the "refresh API key" button | OP |
| `letslearnenglish.scenario.import` | `/le load_scenario`, personal scenario management | OP |
| `letslearnenglish.report` | `/lea report` | OP |

This table and the `hasPermission` calls in code map **both ways**, pinned by `PermissionContractLintTest` — declaring without checking, or checking without declaring, turns the test red.

### LuckPerms setup

```
# Administrator
/lp user Admin permission set letslearnenglish.admin true

# Teacher: reports only
/lp user Teacher permission set letslearnenglish.report true

# Content author: scenario import
/lp user Steve permission set letslearnenglish.scenario.import true

# Whole groups
/lp group admin permission set letslearnenglish.admin true
/lp group teacher permission set letslearnenglish.report true
```

**Player features need no permission at all.**

---

## Module switches

To turn a feature off, change the switch in `config.yml` — **not permissions**:

| Switch | When off |
|---|---|
| `server.enabled` | Entire plugin disabled (master switch) |
| `word-system.enabled` | Quizzes, review, wrong-answer notebook all refused |
| `ai-chat.enabled` | All AI conversation refused |
| `social.enabled` | Square feed and cheer buttons hidden |
| `duel.enabled` | Duel entry hidden, new invites not accepted |
| `checkin.enabled` | Check-in refused (streak data kept) |
| `daily-challenges.enabled` | No daily challenges assigned |
| `progress-system.enabled` | Leaderboards, achievements, rewards all off |
| `class-system.enabled` | Class features off |
| `onboarding.enabled` | Onboarding off |

All are read live — `/lea reload` applies them immediately, no restart.

> Turning a feature off **does not delete data**. Progress, achievements, and streaks are all intact when you turn it back on.

---

## Tab completion

Both `/le` and `/lea` support tab completion. Candidates are **filtered by module switches and permissions** — disabled features do not appear, and neither do subcommands you lack permission for.

Quiz mode completion order is fixed: `spelling` → `choice` → `fill_blank`.
