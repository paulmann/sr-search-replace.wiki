# Устранение неполадок

Troubleshooting
===============

Troubleshooting
---------------
Start here: `sr doctor` checks the interpreter, the installation type, the
config files, the session store, filesystem capabilities (atomic rename, inode
preservation, symlinks, permissions, unicode names), locking, disk space and
the network.  Then `sr selftest` proves the whole pipeline works end to end.

"no files matched the target selection"
  * Is the glob quoted?  `sr replace a b *.py` lets the *shell* expand
    `*.py`; quote it: `'*.py'`.
  * Are the files hidden or inside an excluded directory?  Add -v to see every
    skipped candidate and the reason.
  * Is --gitignore hiding them?  Check with `sr find x --gitignore -v`.
  * Wrong root?  `-C <dir>` instead of relying on the cwd.

"skipped: binary content"
  sr sniffs the first 8 KiB: a NUL byte or >30% non-text bytes means binary.
  UTF-16 files without a BOM look binary.  Fix with --encoding utf-16 (then the
  file is decoded, not sniffed) or --binary (forces processing).

"cannot decode as utf-8"
  The file is not UTF-8.  Use --encoding cp1251 (or whatever it really is), or
  --encoding-error replace to force a lossy decode.  sr never guesses silently:
  a wrong guess would corrupt the file.

Line endings changed
  They are preserved by default (per file, LF/CRLF/CR).  --line-endings lf
  normalises on purpose.  Mixed endings inside one file keep the dominant one.

Rollback says "file changed after the session"
  Correct behaviour: the file was edited after the session was recorded, so
  restoring would throw those edits away.  Review with
  `sr diff --session <id>`, then either accept the loss with --force or
  restore the single file with --file <path> --force.

"another sr process is using <session>"
  A lock file is held.  If no sr is running, the previous run was killed;
  sr breaks locks whose owner process is gone, otherwise delete
  `.sr/sessions/<id>/.lock`.

Everything is slower than expected
  * -v shows the discovery statistics (candidates, filtered, directories, time)
  * check that node_modules/dist/vendor are being pruned
  * `--no-backup` removes the blob writes if you have git as a safety net

sr crashed
  Re-run with SR_DEBUG=1 for a traceback and open an issue with the output of
  `sr doctor --json` attached.

Getting help
  sr help topics        the manual's index
  sr help --<option>    one option in depth, with an example
  sr <command> --help   one command in full

---

*Страница сгенерирована из встроенной справки sr 7.0.1 (`sr help <topic>`).
Первоисточник — `sr/help_system.py`; он же питает `man sr` и `sr help --all`.
Если страница и вывод `sr help` расходятся, верить нужно `sr help`: он всегда
соответствует установленной версии.*
