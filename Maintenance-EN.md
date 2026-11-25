# Maintenance & Upgrades

[简体中文](Maintenance) | [English](Maintenance-EN)

---

## Upgrading

### Step 1: Back up

```bash
# stop the server, then back up the whole data directory
cp -r plugins/LetsLearnEnglish/ ~/lle_backup_$(date +%Y%m%d)/
```

You can also run `/lea export` in-game to dump online player data to CSV.

### Step 2: Swap the JAR

```bash
rm "plugins/Let's Learn English!"-*.jar
cp ~/downloads/"Let's Learn English!"-1.0.7.jar plugins/
```

### Step 3: Restart

`stop`, then start again. **Do not use `/reload`** — the database connection and some periodic tasks won't rebuild correctly.

---

## The three config assets upgrade differently

This is the easiest thing to get wrong — **do not conflate them**:

| Asset | What happens on upgrade | Your edits |
|---|---|---|
| `config.yml` / `ai_config.yml` | No migration. Missing keys fall back to defaults on read | Fully preserved |
| `messages/*.yml` | **Merge-style upgrade** when the version is behind, with a `.bak` snapshot first | Fully preserved (but comments and key order are lost) |
| `words/*.yml` | **Overwritten wholesale** | **Wiped out** — but there is a rollback point |

### Why word banks get overwritten

`saveResourceIfNotExists` only writes the bundled word bank when the file is **missing**, so an existing server would forever keep its old word bank — players notice "the new words I was promised are gone" while the log says nothing.

So the plugin performs a "back up then replace" pass keyed on `words-version.txt`: when the on-disk version is below the bundled version, it copies the three existing word banks into `words-backup-v<old>-<timestamp>/` and writes the new ones wholesale. The new version stamp is only applied when all three succeed; if any fails, the old version number stays and the next startup retries.

**It does not merge row by row** — "should a word the owner deleted come back?" and "whose definition wins?" have no correct answers; back-up-plus-replace is at least explainable and reversible.

### If you edited the bundled word banks

Three options:

1. **Restore from `words-backup-v*/` after upgrading and merge manually**
2. **Skip this overwrite**: write the current version number into `words-version.txt` before starting
   > The check early-exits when "on-disk version >= bundled version", so writing a high enough number is enough.
   > **Deleting the file has the opposite effect** — unreadable content is treated as 0, which *triggers* the upgrade.
3. **Save your edits under a new filename** (recommended): any `*.yml` under `words/` is auto-discovered; **only the fixed names `beginner` / `intermediate` / `advanced` get overwritten**.

### If backup fails, the plugin does not replace

It prefers an upgrade that doesn't take effect over losing your edits with no rollback point. The console logs SEVERE, telling you to back up manually and then delete `words-version.txt` and restart (deleting treats the on-disk version as 0, forcing the upgrade path to run again).

---

## Routine maintenance

| Task | Frequency | How |
|---|---|---|
| Database backup | Daily | Automatic every 1440 minutes by default; a manual copy is still recommended |
| Log check | Weekly | `grep -i letslearnenglish logs/latest.log` |
| Prune old backups | Monthly | Delete entries in `backups/` older than a month, or lower `max-backups` |
| Word bank updates | As needed | Edit `words/*.yml`, then `/lea reload` |
| Report cleanup | Automatic | Reports in `exports/reports/` older than `report.keep-days` (default 30 days) are lazily pruned on the next generation |
| Feed cleanup | Automatic | Posts older than `social.feed.retention-days` (default 7 days) are removed along with their cheers |

---

## Backing up the database (important)

### You must stop the server

The plugin enables **WAL mode**, so `playerdata.db` is **not a complete database** — unmerged transactions live in `playerdata.db-wal`.

**Copying only the `.db` file silently loses data**, with no error at all. You'll think the backup succeeded and only discover the loss when you restore.

### The correct way

```bash
# 1. after stopping the server, enter the data directory
cd plugins/LetsLearnEnglish/

# 2. merge the WAL back into the main file
sqlite3 playerdata.db "PRAGMA wal_checkpoint(TRUNCATE);"

# 3. use SQLite's own backup command (handles WAL correctly)
sqlite3 playerdata.db ".backup 'playerdata.db.bak'"
```

### The plugin's automatic backups are safe

They use `VACUUM INTO` (WAL-safe, producing a self-consistent snapshot), followed by `PRAGMA quick_check`. **A failing check deletes that backup and logs a warning** — so no broken files accumulate in the backup directory.

---

## SQLite maintenance (VACUUM)

### When you need it

SQLite's `DELETE` / `UPDATE` only mark pages reusable; **the space is never returned to the OS**. Tables that grow and shrink — `ai_chat_history`, `social_feed`, `word_progress` — leave `playerdata.db` growing forever over months of operation.

**Do not confuse this with automatic backups**: those are `VACUUM INTO`, which creates a copy and leaves the main file byte-for-byte unchanged, so it **cannot reclaim holes**. Reclaiming requires an in-place `VACUUM`.

### Manual steps (run in a maintenance window)

```bash
cd plugins/LetsLearnEnglish/

# 1. back up first (a VACUUM interrupted by a full disk can corrupt the file)
sqlite3 playerdata.db "PRAGMA wal_checkpoint(TRUNCATE);"
sqlite3 playerdata.db ".backup 'playerdata.db.bak'"

# 2. compact in place
sqlite3 playerdata.db "PRAGMA optimize; VACUUM;"

# 3. verify (expect "ok")
sqlite3 playerdata.db "PRAGMA quick_check;"

# 4. check the reclaim: freelist_count should be near 0
sqlite3 playerdata.db "PRAGMA freelist_count; PRAGMA page_count;"
```

Restart once everything checks out.

> **MySQL does not need this.** MySQL has no `VACUUM`; space is managed via `innodb_file_per_table` and `OPTIMIZE TABLE`.

---

## Security recommendations

1. **Grant admin only to people you trust** — `letslearnenglish.admin`. Teachers and parents only need `letslearnenglish.report` (no reset / reload / broadcast)
2. **Config file permissions** — make sure `config.yml` can't be edited by ordinary FTP users
3. **Don't use root for the database** — create a dedicated low-privilege account:

```sql
CREATE USER 'lle_plugin'@'localhost' IDENTIFIED BY 'secure_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON letslearnenglish.* TO 'lle_plugin'@'localhost';
FLUSH PRIVILEGES;
```

4. **Export regularly** — `/lea export`
5. **Disable update checks on internal servers** — `general.check-updates: false`
6. **Change the web panel password** — `statistics-server.auth.password` defaults to `changeme`; change it before exposing anything to the internet, and keep `ip-whitelist` as narrow as possible

---

## Uninstalling

1. `/lea export` to dump data (optional)
2. Stop the server
3. Delete `plugins/Let's Learn English!-*.jar`
4. Decide whether to keep `plugins/LetsLearnEnglish/` (database and config)
5. Restart

> **Think before deleting the data directory**: player progress, achievements, and check-in streaks all live there. Once deleted they are unrecoverable without a backup.
