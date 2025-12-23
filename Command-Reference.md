# Command Reference

Complete and detailed command reference for sr-search-replace, covering all available options, flags, and their usage with practical examples.

## Table of Contents
- [Basic Syntax](#basic-syntax)
- [Core Functionality Options](#core-functionality-options)
- [Search & Replace Enhancements](#search--replace-enhancements)
- [Tool-Specific Options](#tool-specific-options)
- [Backup Control Options](#backup-control-options)
- [Safety Features](#safety-features)
- [Advanced Options](#advanced-options)
- [Information & Help](#information--help)
- [Usage Examples](#usage-examples)
- [Option Combinations](#option-combinations)

## Basic Syntax

The fundamental structure of sr-search-replace commands:

```bash
sr [OPTIONS] PATTERN [REPLACEMENT] [FILE|DIR]
```

where:
- `[OPTIONS]` - Must come before positional arguments
- `PATTERN` - Text or regex pattern to find
- `[REPLACEMENT]` - Text to replace with (optional, if not provided only finds)
- `[FILE|DIR]` - Target file or directory (optional, defaults to current directory)

## Core Functionality Options

### `-d, --debug`

Enable detailed debug output for troubleshooting.

**Usage:**
```bash
sr -d "pattern" "replacement" file.txt
sr --debug "pattern" "replacement" --recursive .
```

**Features:**
- Shows detailed operation trace
- Displays internal processing steps
- Useful for pattern matching issues
- More verbose than `--verbose`

**Example Output:**
```
[DEBUG] Scanning directory: ./src
[DEBUG] Found file: app.js
[DEBUG] Pattern matches: 5 occurrences
[DEBUG] Replacement applied to lines: 12, 24, 35, 48, 61
```

### `-nr, --no-recursive`

Process only the current directory without recursing into subdirectories.

**Usage:**
```bash
sr "pattern" "replacement" --no-recursive .
sr -nr "TODO" "DONE" ./src
```

**Behavior:**
- Files only in the specified directory are processed
- Subdirectories are completely ignored
- Useful for limiting scope of replacements

### `--binary`

Allow processing of binary files (REQUIRED for binary file handling).

**Usage:**
```bash
sr "pattern" "replacement" --binary file.bin
sr -f "text" -r "new" --binary --recursive .
```

**Important:**
- Without this flag, binary files are automatically skipped
- Binary detection uses multi-layer approach
- Can cause corruption if used incorrectly
- Use with caution on non-text files

### `-v, --verbose`

Enable verbose output with operation details (less detailed than debug).

**Usage:**
```bash
sr "pattern" "replacement" --verbose file.txt
sr -v "old" "new" --recursive src/
```

**Output includes:**
- Number of files processed
- Number of matches found
- Files with replacements
- Summary statistics

### `--rollback[=BACKUP_DIR]`

Restore from backup (latest or specified backup directory).

**Usage:**
```bash
sr --rollback                           # Restore from latest backup
sr --rollback=/path/to/backup           # Restore from specific directory
sr --rollback=~/.sr-backups/20250223    # Restore from dated backup
```

**Behavior:**
- Restores files from most recent backup
- Optional backup directory specification
- Requires previous backup creation
- Requires backup metadata files

### `--rollback-list`

List available backups with session information.

**Usage:**
```bash
sr --rollback-list
sr --rollback-list --details
```

**Output example:**
```
Available backups:
1. backup-20250223-150000 - session: api-migration - 5 files
2. backup-20250223-140000 - session: refactor - 3 files
3. backup-20250223-130000 - (no session) - 1 file
```

## Search & Replace Enhancements

### `-i, --ignore-case`

Perform case-insensitive search and replace.

**Usage:**
```bash
sr -i "error" "warning" file.txt
sr --ignore-case "TODO" "DONE" --recursive src/
```

**Behavior:**
- Matches regardless of case
- Replacement case depends on replacement text
- Works with regex patterns
- Useful for legacy code normalization

**Examples:**
```bash
# Finds: ERROR, error, Error, ErRoR, etc.
sr -i "error" "warning" *.log

# Works with regex
sr -i -E "^(todo|fixme)" "DONE" *.js
```

### `-E, --extended-regex`

Use extended regular expressions (ERE) for powerful pattern matching.

**Usage:**
```bash
sr -E "pattern\\+" "replacement" file.txt
sr --extended-regex "[a-z]{3,}" "match" --recursive .
```

**Features:**
- Full ERE syntax support
- Quantifiers: `+`, `?`, `{n,m}`
- Alternation: `|`
- Grouping: `()`
- Character classes: `[abc]`, `[^abc]`
- Anchors: `^`, `$`
- Word boundaries: `\\b`, `\\B`

**Examples:**
```bash
# Match one or more digits
sr -E "[0-9]+" "NUMBER" file.txt

# Match word at start of line
sr -E "^(function|class)" "[$1]" file.js

# Match email addresses
sr -E "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}" "EMAIL" file.txt
```

### `-w, --word-boundary`

Match whole words only using word boundaries.

**Usage:**
```bash
sr -w "word" "replacement" file.txt
sr --word-boundary "class" "TYPE" --regex code.py
```

**Behavior:**
- `\\b` applied automatically before and after pattern
- Prevents partial word matches
- Works with both literal and regex patterns

**Examples:**
```bash
# Matches 'word' but not 'sword', 'wording'
sr -w "word" "term" file.txt

# Without -w, would match in 'password', 'word wrap', etc.
sr "word" "term" file.txt  # Different behavior!
```

### `-m, --multiline`

Enable multi-line mode for regex patterns (dot matches newline).

**Usage:**
```bash
sr -m "pattern.*end" "replacement" file.txt
sr --multiline -E "<tag>.*?</tag>" "<TAG></TAG>" file.html
```

**Effect:**
- `.` metacharacter matches newlines
- `^` matches at line start
- `$` matches at line end
- Useful for multi-line pattern matching

### `-n, --line-numbers`

Show line numbers in debug/verbose output.

**Usage:**
```bash
sr -n "pattern" "replacement" file.txt
sr --line-numbers "TODO" "DONE" --dry-run --recursive .
```

**Output example:**
```
file.txt:
  Line 12: TODO: Fix authentication
  Line 45: TODO: Optimize database query
  Line 78: TODO: Add error handling
```

### `--dot-all`

Dot metacharacter matches newlines (sed 's' flag equivalent).

**Usage:**
```bash
sr --dot-all "pattern.*pattern" "replacement" file.txt
sr --dot-all -E "<div>.*</div>" "<section></section>" page.html
```

**Similar to:**
- `sed 's/.../.../ s' flag
- DOTALL in Python regex
- Perl 's' modifier

### `--no-global`

Replace only first occurrence in each line (not all occurrences).

**Usage:**
```bash
sr "pattern" "replacement" --no-global file.txt
sr --no-global "old" "new" --recursive .
```

**Behavior:**
- By default, replaces ALL occurrences per line
- With `--no-global`, replaces ONLY FIRST per line
- Similar to sed 's' without 'g' flag

**Example:**
```bash
# Line: "foo foo foo"
sr "foo" "bar" file.txt                # Result: "bar bar bar"
sr --no-global "foo" "bar" file.txt     # Result: "bar foo foo"
```

## Tool-Specific Options

These options allow passing custom flags to underlying tools.

### `--find-opts="FLAGS"`

Additional flags to pass directly to the `find` command.

**Usage:**
```bash
sr "pattern" "replacement" --find-opts="-type f -perm 644"
sr -f "text" -r "new" --find-opts="-not -path '*/.*'"
```

**Common find flags:**
- `-type f` - Files only
- `-type d` - Directories only
- `-perm PERMS` - By permissions
- `-not -path` - Exclude paths
- `-size +1M` - By size

### `--sed-opts="FLAGS"`

Additional flags to pass to the `sed` command.

**Usage:**
```bash
sr "pattern" "replacement" --sed-opts="-e 's/x/y/'"
sr --sed-opts="-n -e" "pattern" "replacement" file.txt
```

**Common sed flags:**
- `-n` - Suppress output
- `-e` - Multiple scripts
- `-i` - In-place editing

### `--grep-opts="FLAGS"`

Additional flags to pass to the `grep` command.

**Usage:**
```bash
sr "pattern" --grep-opts="-P" file.txt
sr --grep-opts="-F --color=never" "pattern" .
```

**Common grep flags:**
- `-F` - Fixed strings (no regex)
- `-P` - Perl regex
- `-l` - Files with matches only

## Backup Control Options

### `-nb, --no-backup`

Do not create backup files (skip automatic backup creation).

**Usage:**
```bash
sr "pattern" "replacement" --no-backup file.txt
sr -f "old" -r "new" -nb --recursive .
```

**Use Cases:**
- When backups are not needed
- For performance optimization
- On systems with limited disk space

### `-fb, --force-backup`

Force backup creation even if disabled globally.

**Usage:**
```bash
sr "pattern" "replacement" --force-backup file.txt
sr -f "old" -r "new" -fb --recursive .
```

**Behavior:**
- Overrides SR_AUTO_BACKUP=false
- Ensures backup is created
- Useful for critical operations

### `-nbf, --no-backup-folder`

Create backup files in same directory as original (not in ~/.sr-backups).

**Usage:**
```bash
sr "pattern" "replacement" --no-backup-folder file.txt
sr -nbf "old" "new" --recursive src/
```

**Behavior:**
- Creates `file.txt.bak` in same location
- Does not use central backup directory
- Useful for distributed backups

**Example:**
```
Original:  /project/src/app.py
Backup:    /project/src/app.py.bak  (with --no-backup-folder)
Backup:    ~/.sr-backups/backup-*.bak (without flag)
```

## Safety Features

### `--binary-method=METHOD`

Specify the binary detection method to use.

**Usage:**
```bash
sr "pattern" "replacement" --binary-method=multi_layer file.txt
sr --binary-method=file_only "text" "new" --recursive .
```

**Available methods:**
- `multi_layer` - Most accurate, checks content + file type (default)
- `file_only` - Checks only file extension
- `grep_only` - Uses grep for detection

### `--binary-check-size=N`

Number of bytes to check for binary detection.

**Usage:**
```bash
sr "pattern" "replacement" --binary-check-size=1024 file.bin
sr --binary-check-size=8192 "text" "new" --recursive .
```

**Default:** System default (typically 8192 bytes)

**Behavior:**
- Larger N = more thorough but slower
- Smaller N = faster but less accurate
- Only checks first N bytes of file

### `--no-binary-skip` (DEPRECATED)

DEPRECATED: Use `--binary` instead.

### `--max-backups=N`

Keep only the N latest backups (automatic cleanup).

**Usage:**
```bash
sr "pattern" "replacement" --max-backups=10 --backup file.txt
sr --max-backups=50 -f "old" -r "new" --recursive --backup .
```

**Default:** System default value

**Behavior:**
- Automatically deletes oldest backups
- Useful for limiting disk usage
- Triggers after each backup creation

## Advanced Options

### `-md, --max-depth NUM`

Limit recursion depth when searching directories.

**Usage:**
```bash
sr "pattern" "replacement" --max-depth=2 --recursive .
sr -md 1 "text" "new" src/
```

**Example:**
```bash
# Only current level
sr --max-depth=0 "pattern" "replacement" --recursive .

# Current + 1 level deep
sr --max-depth=1 "pattern" "replacement" --recursive .

# Current + 2 levels deep
sr --max-depth=2 "pattern" "replacement" --recursive .
```

### `--dry-run, -d`

Show what would be changed without making modifications.

**Usage:**
```bash
sr "pattern" "replacement" --dry-run file.txt
sr -d "old" "new" --recursive .
```

**Benefits:**
- Preview all changes before applying
- Validate regex patterns
- Test on large datasets safely

### `--no-preserve, --no-preserve-ownership`

Do not attempt to preserve file ownership during replacement.

**Usage:**
```bash
sr "pattern" "replacement" --no-preserve file.txt
sr --no-preserve-ownership "text" "new" --recursive .
```

**When to use:**
- Different user running replacement
- File permission issues
- On network filesystems

### `-delim, --delimiter CHAR`

Use custom delimiter for sed (instead of /).

**Usage:**
```bash
sr "path/to/file" "new/path" --delimiter=# file.txt
sr --delimiter=| "pattern|pattern" "replacement" file.txt
```

**Use cases:**
- When pattern contains /
- For file paths with slashes
- Custom formatting needs

**Example:**
```bash
# Default / delimiter - confusing with paths
sr "path/to/file" "other/path" file.txt  # Ambiguous!

# Use # delimiter instead
sr --delimiter=# "path/to/file" "other/path" file.txt  # Clear!
```

### `-e, --encoding ENC`

Specify file encoding for text processing.

**Usage:**
```bash
sr "pattern" "replacement" --encoding utf-8 file.txt
sr -e ISO-8859-1 "text" "new" legacy_file.txt
```

**Common encodings:**
- `utf-8` - Universal (default)
- `utf-16` - Windows Unicode
- `iso-8859-1` - Latin-1
- `cp1252` - Windows Western
- `ascii` - ASCII only

### `-xh, --exclude-hidden`

Exclude hidden files and directories from processing.

**Usage:**
```bash
sr "pattern" "replacement" --exclude-hidden --recursive .
sr -xh "text" "new" src/
```

**Behavior:**
- Ignores files starting with .
- Ignores ./ directories
- Common for version control exclusion

### `-xb, --exclude-binary` (DEPRECATED)

DEPRECATED: Binary files are always excluded unless `--binary` is used.

### `-xs, --max-size MB`

Maximum file size in megabytes for processing.

**Usage:**
```bash
sr "pattern" "replacement" --max-size=100 --recursive .
sr -xs 50 "text" "new" large_dir/
```

**Example:**
```bash
# Skip files larger than 500MB
sr --max-size=500 "pattern" "replacement" --recursive .

# Process only files under 10MB
sr --max-size=10 "old" "new" --recursive .
```

### `-xp, --exclude-patterns PATTERNS`

Exclude files matching space-separated patterns.

**Usage:**
```bash
sr "pattern" "replacement" --exclude-patterns="*.min.js *.bak" --recursive .
sr -xp "*.log *.tmp" "text" "new" .
```

**Glob pattern support:**
- `*` - Any characters
- `?` - Single character
- `[abc]` - Character class
- `**` - Recursive wildcards

### `-xd, --exclude-dirs DIRS`

Exclude directory names from processing.

**Usage:**
```bash
sr "pattern" "replacement" --exclude-dirs=".git node_modules" --recursive .
sr -xd ".git .svn dist build" "text" "new" --recursive .
```

**Common exclusions:**
- `.git` - Version control
- `node_modules` - npm packages
- `.venv` - Python virtual env
- `__pycache__` - Python cache
- `build` - Build artifacts

### `-sd, --search-dir DIR`

Directory to search in (base directory for recursion).

**Usage:**
```bash
sr "pattern" "replacement" --search-dir=./src
sr -sd /var/log "text" "new" --recursive
```

### `-od, --output-dir DIR`

Directory to save modified files instead of in-place replacement.

**Usage:**
```bash
sr "pattern" "replacement" --output-dir=./output file.txt
sr -od ./backups/modified "text" "new" --recursive src/
```

**Behavior:**
- Original files are not modified
- Modified copies saved to output dir
- Directory structure is preserved

### `-mode, --replace-mode MODE`

Specify replacement mode for operation.

**Usage:**
```bash
sr "pattern" "replacement" --replace-mode=inplace file.txt
sr --replace-mode=copy --output-dir=backup "text" "new" .
```

**Available modes:**
- `inplace` - Modify files in-place (default)
- `copy` - Copy to output directory
- `backup_only` - Create backups only

## Information & Help

### `-h, --help`

Display comprehensive help information.

**Usage:**
```bash
sr --help
sr -h
sr --help --regex          # Context-specific help
```

### `-V, --version`

Show version information.

**Usage:**
```bash
sr --version
sr -V
```

**Output example:**
```
sr-search-replace version 6.1.0
Build: 2025-02-23
License: MIT
```

## Usage Examples

### Example 1: Safe Refactoring

```bash
# 1. Preview changes
sr --dry-run "OldClass" "NewClass" --recursive src/

# 2. Check with context
sr --dry-run "OldClass" "NewClass" --recursive src/ -c 3

# 3. Apply with backup
sr "OldClass" "NewClass" --backup --recursive src/
```

### Example 2: Complex Pattern Replacement

```bash
# Replace function calls with extended regex
sr -E "([a-zA-Z_][a-zA-Z0-9_]*)\\(" "$1_new(" \\
  --dry-run file.js
```

### Example 3: Config File Updates

```bash
# Find and replace with custom delimiter
sr --delimiter=| "old_path/to/config" "new_path/to/config" \\
  --exclude-patterns="*.bak *.tmp" \\
  --backup --recursive .
```

### Example 4: Binary-Safe Processing

```bash
sr "pattern" "replacement" \\
  --skip-binary \\
  --exclude-dirs=".git node_modules" \\
  --max-size=100 \\
  --recursive .
```

### Example 5: Encoding-Aware Replacement

```bash
sr "text" "replacement" \\
  --encoding=iso-8859-1 \\
  --backup \\
  legacy_files/
```

## Option Combinations

### Safe Production Replacement

```bash
sr "OLD" "NEW" \\
  --dry-run               # Preview first
  --force-backup          # Ensure backup
  --verbose              # Detailed output
  --recursive             # All files
  --exclude-dirs=".git"   # Skip version control
  --max-depth=3           # Limit depth
```

### Performance-Optimized

```bash
sr "pattern" "replacement" \\
  --skip-binary           # Skip binary files
  --max-size=50           # Size limit
  --exclude-hidden        # Skip hidden
  --no-recursive          # Current dir only
  --no-backup            # No backup overhead
```

### Debugging Complex Patterns

```bash
sr "pattern" "replacement" \\
  --debug                 # Full debug output
  --line-numbers          # Show line numbers
  --context=5             # Context lines
  --dry-run               # Don't modify
  --extended-regex        # ERE support
```

## See Also

- [Basic Examples](./Basic-Examples) - Practical usage examples
- [Backup & Rollback](./Backup-&-Rollback) - Backup management guide
- [Pattern Matching Guide](./Pattern-Matching-Guide) - Regex patterns
- [Installation Guide](./Installation-Guide) - Setup instructions