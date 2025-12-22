## Options

### Core Parameters

| Option | Short | Description |
|--------|-------|-------------|
| [--find](#find--f) | -f | [Pattern to search](#find--f) |
| [--replace](#replace--r) | -r | [Replacement text](#replace--r) |
| [--help](#help--h) | -h | [Display help information](#help--h) |
| [--version](#version) | | [Show version](#version) |

### Search & Matching Options

| Option | Short | Description |
|--------|-------|-------------|
| [--recursive](#recursive--r) | -R | [Process directories recursively](#recursive--r) |
| [--regex](#regex--x) | -x | [Enable regex support](#regex--x) |
| [--ignore-case](#ignore-case--i) | -i | [Case-insensitive matching](#ignore-case--i) |
| [--context](#context--c) | -c | [Show context around matches](#context--c) |

### Output & Preview Options

| Option | Short | Description |
|--------|-------|-------------|
| [--preview](#preview) | | [Show changes without applying](#preview) |
| [--dry-run](#dry-run--d) | -d | [Execute without file changes](#dry-run--d) |
| [--count-only](#count-only) | | [Count matches only](#count-only) |

### File Operations Options

| Option | Short | Description |
|--------|-------|-------------|
| [--backup](#backup--b) | -b | [Create backup before modifying](#backup--b) |
| [--skip-binary](#skip-binary--b) | -B | [Skip binary files](#skip-binary--b) |
| [--exclude](#exclude--e) | -e | [Exclude file patterns](#exclude--e) |

### Session & Tracking Options

| Option | Short | Description |
|--------|-------|-------------|
| [--session](#session--s) | -s | [Named session for tracking](#session--s) |

### Find/Grep Pattern Options

| Option | Short | Description |
|--------|-------|-------------|
| [--find-type](#find-type) | -type | File type filter (f=file, d=directory) |
| [--find-name](#find-name) | -name | Pattern for file names |
| [--find-path](#find-path) | -path | Full path pattern matching |
| [--find-size](#find-size) | -size | Filter by file size |
| [--find-mtime](#find-mtime) | -mtime | Filter by modification time |

### Sed-Compatible Options

| Option | Short | Description |
|--------|-------|-------------|
| [--line-range](#line-range) | -line | Restrict replacements to line range |
| [--word-boundary](#word-boundary) | -word | Match whole words only (\\b support) |
| [--preserve-case](#preserve-case) | -preserve | Preserve original text case |

### Grep-Compatible Options

| Option | Short | Description |
|--------|-------|-------------|
| [--invert-match](#invert-match) | -v | Invert match (show non-matching lines) |
| [--only-matching](#only-matching) | -o | Show only matched parts |
| [--line-number](#line-number) | -n | Show line numbers |



# Command Reference

Complete command reference for sr-search-replace, including all available options, flags, and usage examples.

## Table of Contents

- [Core Syntax](#core-syntax)
- [Global Options](#global-options)
- [Search Options](#search-options)
- [Output Options](#output-options)
- [Execution Options](#execution-options)
- [Session Options](#session-options)
- [File Handling Options](#file-handling-options)
- [Matching Options](#matching-options)
- [Performance Options](#performance-options)
- [Compatibility Options](#compatibility-options)

## Core Syntax

The fundamental structure of sr-search-replace commands:

```bash
sr [COMMAND] [OPTIONS] <pattern> [replacement] [path]
```

where:
- `pattern`: The search pattern (regex or literal string)
- `replacement`: The replacement text (supports backreferences)
- `path`: Target file or directory path

## Global Options

### `--find` / `-f`
Specify the search pattern. Essential for all find operations.

```bash
sr --find "pattern" --replace "replacement" file.txt
sr -f "\b[a-z]+\b" "replacement" *.txt
```

**Use Cases:**
- Pattern-based text matching
- Regex pattern discovery
- Literal string searches

### `--replace` / `-r`
Define the replacement text for matched patterns.

```bash
sr --find "old" --replace "new" file.txt
sr -f "foo" -r "bar" document.txt
```

**Features:**
- Backreference support (`$1`, `$2`, etc.)
- Capture group replacement
- Literal string replacement

### `--version`
Display the current version of sr-search-replace.

```bash
sr --version
sr -v
```

### `--help` / `-h`
Display comprehensive help information.

```bash
sr --help
sr -h
sr --help --find  # Context-specific help
```

## Search Options

### `--recursive` / `-R`
Process directories recursively, searching all subdirectories.

```bash
sr --find "pattern" --replace "replacement" --recursive ./src
sr -f "TODO" -r "FIXME" -R .
```

**Behavior:**
- Traverses all subdirectories
- Respects .gitignore patterns
- Processes nested folder structures

### `--regex` / `-x`
Enable full regex pattern support with advanced matching capabilities.

```bash
sr -f "^\s*(.*?):\s*$" -r "$1 = " --regex file.txt
sr --find "[0-9]{3}-[0-9]{3}-[0-9]{4}" --replace "***-***-****" --regex data.txt
```

**Regex Capabilities:**
- Character classes (`[a-z]`, `\d`, `\w`, `\s`)
- Quantifiers (`*`, `+`, `?`, `{n,m}`)
- Anchors (`^`, `$`, `\b`)
- Lookahead/Lookbehind assertions
- Named capture groups

### `--ignore-case` / `-i`
Perform case-insensitive pattern matching.

```bash
sr --find "ERROR" --replace "Warning" --ignore-case file.log
sr -f "todo" -r "done" -i *.md
```

**Applications:**
- Case-insensitive replacements
- Finding variations of terms
- Legacy code normalization

### `--context` / `-c`
Display matched text with surrounding context lines.

```bash
sr --find "pattern" --context 3 file.txt
sr -f "ERROR" -c 5 --dry-run *.log
```

**Context Display:**
- Shows N lines before match
- Shows N lines after match
- Highlights matched content

## Output Options

### `--preview`
Show all changes that would be applied without modifying files.

```bash
sr --find "old" --replace "new" --preview file.txt
sr -f "pattern" -r "replacement" --preview .
```

**Dry-Run Equivalent:**
Identical to `--dry-run`; shows exact modifications without applying them.

### `--dry-run` / `-d`
Execute without making actual file modifications; preview all changes.

```bash
sr --find "pattern" --replace "replacement" --dry-run file.txt
sr -f "config" -r "settings" -d *.xml
```

**Use Case Scenarios:**
- Validating regex patterns
- Previewing large-scale changes
- Testing before bulk operations

### `--count-only`
Display only the number of matches without performing replacements.

```bash
sr --find "TODO" --count-only *.js
sr -f "deprecated" --count-only --recursive src/
```

**Output Format:**
```
file1.js: 5 matches
file2.js: 3 matches
file3.js: 2 matches
Total: 10 matches
```

## Execution Options

### `--backup` / `-b`
Create backup copies of modified files before applying changes.

```bash
sr --find "pattern" --replace "replacement" --backup file.txt
sr -f "old" -r "new" -b --recursive .
```

**Backup Creation:**
- Original files preserved with `.bak` extension
- Automatic backup versioning
- Easy rollback capability

### `--session` / `-s`
Implement named session tracking for batch operations.

```bash
sr --find "pattern" --replace "replacement" --session "migration_v2" *.php
sr -f "config" -r "settings" -s "refactor_2024" --recursive src/
```

**Session Features:**
- Track multiple related replacements
- Organize bulk operations
- Maintain operation history

## File Handling Options

### `--skip-binary` / `-B`
Automatically exclude binary files from processing.

```bash
sr --find "pattern" --replace "replacement" --skip-binary --recursive .
sr -f "text" -r "replacement" -B *.zip *.bin
```

**Binary Detection:**
- Automatic file type detection
- Prevents data corruption
- Improves processing speed

### `--exclude` / `-e`
Exclude specific file patterns from replacement.

```bash
sr --find "pattern" --replace "replacement" --exclude "*.min.js" --recursive .
sr -f "old" -r "new" -e "*.backup" -e "*/node_modules/*" src/
```

**Pattern Syntax:**
- Glob patterns supported
- Wildcard matching
- Multiple exclusion rules

## Matching Options

### `--dry-run` (Extended Options)
Combined with additional flags for advanced preview:

```bash
sr --find "pattern" --replace "replacement" --dry-run --context 3
sr -f "config" -r "settings" --dry-run --count-only --regex
```

### Context-Specific Behavior

**With Regex Patterns:**
```bash
sr --find "(\w+)\s*=\s*(\d+)" --replace "$1: $2" --regex --dry-run
```

**With Case Insensitivity:**
```bash
sr --find "ERROR" --replace "WARNING" --ignore-case --dry-run
```

## Performance Options

### `--count-only` (Performance Considerations)
Use for quick validation without replacement overhead:

```bash
# Fast validation
sr --find "pattern" --count-only --recursive .

# With regex for complex patterns
sr --find "complex_pattern" --regex --count-only --recursive src/
```

### Batch Processing

Optimize large-scale operations:

```bash
# Process in session batches
sr --find "pattern1" --replace "replacement1" --session "batch1" files/
sr --find "pattern2" --replace "replacement2" --session "batch2" files/
```

## Compatibility Options

### Cross-Platform Support

**Windows:**
```bash
sr.exe --find "pattern" --replace "replacement" file.txt
sr --find "C:\\path\\file.txt" --replace "replacement"
```

**Linux/macOS:**
```bash
sr --find "pattern" --replace "replacement" /path/file.txt
sr -f "pattern" -r "replacement" ~/documents/file.txt
```

**Path Separators:**
- Automatic path normalization
- Cross-platform compatibility
- Network path support

## Advanced Usage Examples

### Example 1: Refactor Class Names

```bash
# Dry-run preview
sr --find "OldClass" --replace "NewClass" --dry-run --recursive src/

# With backup
sr --find "OldClass" --replace "NewClass" --backup --recursive src/
```

### Example 2: Pattern with Regex Capture Groups

```bash
# Convert function definitions
sr --find "function\s+(\w+)\s*\(" --replace "const $1 = (" --regex file.js

# Preview first
sr --find "function\s+(\w+)\s*\(" --replace "const $1 = (" --regex --dry-run file.js
```

### Example 3: Bulk Configuration Update

```bash
# Count matches first
sr --find "old_value" --count-only --recursive config/

# Show preview
sr --find "old_value" --replace "new_value" --preview --recursive config/

# Apply with session tracking
sr --find "old_value" --replace "new_value" --session "config_update" --backup --recursive config/
```

### Example 4: Case-Insensitive Multi-Format Replacement

```bash
# Find all variations
sr --find "api" --ignore-case --count-only --recursive src/

# Replace with context
sr --find "api" --replace "API" --ignore-case --context 2 --dry-run src/

# Apply changes
sr --find "api" --replace "API" --ignore-case --backup --recursive src/
```

### Example 5: Binary File Handling

```bash
# Exclude binaries and compiled files
sr --find "pattern" --replace "replacement" --skip-binary --exclude "*.o" --exclude "*.so" --recursive .
```

## Command Chaining Examples

### Sequential Operations

```bash
# Phase 1: Validation
sr --find "pattern1" --count-only --recursive src/

# Phase 2: Preview
sr --find "pattern1" --replace "replacement1" --dry-run --recursive src/

# Phase 3: Execution with backup
sr --find "pattern1" --replace "replacement1" --backup --session "phase1" --recursive src/
```

### Combining Multiple Options

```bash
# Complex operation
sr --find "(deprecated)\s+(function)" \
   --replace "$2" \
   --regex \
   --ignore-case \
   --exclude "*.test.js" \
   --backup \
   --session "cleanup_2024" \
   --recursive src/
```

## Error Handling

### Common Issues and Solutions

**Issue: Pattern not matching**
```bash
# Debug with context
sr --find "pattern" --context 5 --dry-run file.txt

# Try case-insensitive
sr --find "pattern" --replace "replacement" --ignore-case --dry-run

# Enable regex
sr --find "pattern" --replace "replacement" --regex --dry-run
```

**Issue: Unintended matches**
```bash
# Preview with context
sr --find "pattern" --context 3 --dry-run --recursive .

# Use word boundaries
sr --find "\\bword\\b" --replace "replacement" --regex --dry-run

# Exclude files
sr --find "pattern" --replace "replacement" --exclude "*.test.*" --dry-run
```

## Performance Tips

1. **Use `--count-only` First**: Validate matches before replacement
2. **Test with `--dry-run`**: Preview all changes without modification
3. **Enable `--skip-binary`**: Improve performance on large directories
4. **Use Session Tracking**: Organize bulk operations
5. **Create Backups**: Always use `--backup` for critical changes

## See Also

- [Basic Examples](Basic-Examples)
- [Pattern Matching Guide](Pattern-Matching-Guide)
- [Regular Expressions](Regular-Expressions)
- [Tool Configuration](Tool-Configuration)