# Сессии, бэкапы и откат

Backups & sessions
==================

Backups and sessions
--------------------
Every mutating run creates a *session*:

  <target>/.sr/sessions/<id>/
    manifest.json    who, what, when; per-file hashes, sizes, mode, uid/gid
    journal.jsonl    append-only op log (survives a crash mid-run)
    files/<xx>/<sha256>.dat   the original bytes, content addressed
    diffs/<path>.diff         the unified diff of the change
    .lock                     advisory lock, held for the duration of the run

Content addressing means identical originals are stored once, so a run that
touches 10 000 files sharing the same header costs one blob.  Every blob is
verified on read: a corrupt or truncated backup is reported instead of
silently restoring garbage.

Where sessions live
-------------------
Default: <target>/.sr.  Add `.sr/` to .gitignore.
Elsewhere: --backup-dir ~/sr-backups/myproject (also useful when the target is
read-only or when you do not want to touch the repository at all).

Retention
---------
  --keep N           keep the newest N sessions (default 20, 0 = never prune)
  --keep-age AGE     also drop sessions older than AGE (e.g. 30d)
  sr sessions size     how much disk the store uses
  sr sessions prune --keep 10 --keep-age 30d

Pruning runs automatically at the end of a mutating run, so the store cannot
grow without bound.

Disable backups
---------------
  --no-backup   faster and no .sr/ directory, but `rollback` will not work.
                The right choice inside a clean git working tree, where
                `git checkout -- .` is your rollback.

What is *not* in a session
--------------------------
Renames are journalled (as from/to pairs) but the file content is not copied
again — the content is unchanged.  --write=dir and --write=stdout runs create
no session because no original is modified.

---

*Страница сгенерирована из встроенной справки sr 7.0.0 (`sr help <topic>`).
Первоисточник — `sr/help_system.py`; он же питает `man sr` и `sr help --all`.
Если страница и вывод `sr help` расходятся, верить нужно `sr help`: он всегда
соответствует установленной версии.*
