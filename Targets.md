# Выбор файлов

Target selection
================

Choosing target files
---------------------
The positional GLOB matches the file *name*:

     sr replace "a" "b" '*.py'          # every .py below the target
     sr replace "a" "b"                 # every text file (GLOB defaults to '*')

A GLOB containing `/` matches the path relative to the target and supports `**`:

     sr replace "a" "b" --include 'src/**/*.py'

Selection flags:

  -p, --pattern GLOB     repeatable; several patterns are OR-ed
  --file PATH            explicit file, bypasses pattern matching (repeatable)
  --files-from FILE      read the file list from FILE ('-' for stdin)
  --include GLOB         additional include filter (repeatable)
  --exclude GLOB         exclusion; wins over --include and -p (repeatable)
  --exclude-dir NAME     prune a directory by name (repeatable)
  -C, --target DIR       the root to operate on (default: cwd)
  --no-recursive         only the target directory itself
  --max-depth N          descend at most N levels
  --hidden               include dotfiles and dot-directories
  --symlinks             follow symlinked files (skipped by default)
  --gitignore            honour .gitignore and core.excludesFile
  --max-size SIZE        skip files larger than SIZE (default 100MB)
  --min-size SIZE        skip files smaller than SIZE
  --newer-than AGE       only files modified within AGE (24h, 7d, 30m)
  --older-than AGE       only files not modified within AGE
  --binary               process files that look binary
  --no-default-excludes  do not apply the built-in noise lists

Defaults, and why
-----------------
Excluded directories: .git .hg .svn node_modules vendor dist build target
  __pycache__ .venv .cache .gradle .terraform .idea .vscode …
Excluded file names: .DS_Store Thumbs.db *.orig *.rej *.bak *.backup *.swp *~
Hidden files: excluded (pass --hidden).
Symlinks: skipped (pass --symlinks) so a link cannot cause the same file to be
  edited twice or escape the target tree.
Binary files: skipped by content sniffing (NUL byte or >30% non-text bytes in
  the first 8 KiB), not by extension alone.
.sr/ (the session store) is always pruned, which keeps `rollback` idempotent.

Feed the file list from another tool
------------------------------------
     git ls-files '*.py' | sr replace "old" "new" --files-from -
     sr find "TODO" --porcelain | cut -d: -f1 | sort -u > files
     sr replace "old" "new" --files-from files

Why `--files-from -` is safer than a glob: the list is exactly what git tracks,
so generated files, vendored copies and ignored paths cannot slip in.

---

*Страница сгенерирована из встроенной справки sr 7.0.0 (`sr help <topic>`).
Первоисточник — `sr/help_system.py`; он же питает `man sr` и `sr help --all`.
Если страница и вывод `sr help` расходятся, верить нужно `sr help`: он всегда
соответствует установленной версии.*
