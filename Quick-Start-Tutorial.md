# Quick Start Tutorial

Get up and running with sr-search-replace in minutes with this quick-start guide.

## Your First Replacement (5 Minutes)

### Step 1: Basic Text Replacement

The simplest use case - replace one string with another:

```bash
# Replace 'old' with 'new' in a single file
sr --find "old" --replace "new" /path/to/file.txt
```

**What this does:**
- Finds all occurrences of "old"
- Replaces them with "new"
- Saves changes directly to the file

### Step 2: Preview Changes Before Committing

Always verify changes before applying them:

```bash
# Preview changes without modifying files
sr --find "old" --replace "new" --preview /path/to/file.txt
```

**Example output:**
```
File: /path/to/file.txt
[MATCH 1] Line 5: This is old text
  -> This is new text
[MATCH 2] Line 12: old variable name
  -> new variable name
Total matches: 2
```

### Step 3: Recursive Replacement

Replace across multiple files:

```bash
# Replace in all .txt files in a directory
sr --find "old" --replace "new" --recursive /path/to/directory/
```

### Step 4: Enable Backup Protection

Always use backups for critical operations:

```bash
# Perform replacement with automatic backup
sr --find "old" --replace "new" --backup /path/to/file.txt

# View backups
ls -la ~/.sr-backups/
```

## Common Patterns (15 Minutes)

### Replace File Extensions

```bash
# Change all .old files to .new
sr --find "\.old$" --replace ".new" --regex --recursive /data/
```

### Update Configuration Values

```bash
# Change API endpoint in config files
sr --find 'api_url = ".*"' --replace 'api_url = "https://new-api.example.com"' --regex config.ini
```

### Remove Deprecated Code

```bash
# Remove all import statements for a deprecated module
sr --find '^import deprecated_module' --replace "" --regex --recursive src/
```

### Case-Insensitive Replacement

```bash
# Replace regardless of case
sr --find "TODO" --replace "COMPLETED" --ignore-case --recursive .
```

## Safe Search & Replace Workflow

Recommended workflow for production environments:

### 1. **Preview Phase**
```bash
sr --find "pattern" --replace "replacement" --preview /path/to/files/
```

### 2. **Dry Run with Session**
```bash
sr --find "pattern" --replace "replacement" --session "test-run-001" /path/to/files/
```

### 3. **Review Session Changes**
```bash
sr --session list
sr --session show "test-run-001"
```

### 4. **Rollback if Needed**
```bash
sr --session rollback "test-run-001"
```

### 5. **Commit Changes**
```bash
sr --session commit "test-run-001" --message "Replace deprecated API calls"
```

## Advanced Patterns in 20 Minutes

### Regular Expression Replacement

```bash
# Capture groups - rename function parameters
sr --find 'function oldName\((.*?)\)' --replace 'function newName($1)' --regex file.js
```

### Multi-line Replacements

```bash
# Replace code blocks
sr --find 'try {\n.*?\n} catch.*?}' --replace 'try-catch-block' --regex --dotall file.java
```

### Conditional Replacements

```bash
# Only replace in specific directories
sr --find "old" --replace "new" --path "src/modules/" --recursive .
```

### Binary File Detection

```bash
# Automatically skip binary files
sr --find "pattern" --replace "replacement" --skip-binary --recursive .
```

## Real-World Examples

### Example 1: Update URLs Across Project

```bash
# Update all URLs from http to https
sr --find 'http://old-domain\.com' --replace 'https://new-domain.com' --regex --recursive ./website/
```

### Example 2: Refactor Variable Names

```bash
# Rename database variable throughout application
sr --find '\$oldDbConnection' --replace '\$newDbConnection' --regex --recursive ./app/

# Verify changes
sr --find '\$oldDbConnection' --regex --recursive ./app/ --count
```

### Example 3: Code Migration

```bash
# Migrate from deprecated library
sr --find 'from old_lib import \*' --replace 'from new_lib import *' --regex --recursive ./src/
```

### Example 4: Configuration Update

```bash
# Update all environment variable references
sr --find 'CONFIG_OLD_KEY' --replace 'CONFIG_NEW_KEY' --recursive ./config/

# Backup before production
sr --session "prod-update-001" --backup /etc/app-config/
```

## Tips & Tricks

### 1. Count Matches Before Replacing
```bash
sr --find "pattern" --recursive /path/ --count-only
```

### 2. Exclude Specific Files
```bash
sr --find "pattern" --replace "new" --exclude "*.min.js" --recursive .
```

### 3. Show Context Around Matches
```bash
sr --find "pattern" --context 2 --recursive /path/
```

### 4. Generate Detailed Report
```bash
sr --find "pattern" --replace "new" --report json --output report.json /path/
```

### 5. Dry Run Everything
```bash
sr --find "pattern" --replace "new" --dry-run --recursive /path/
```

## Next Steps

- Read [Command Reference](./Command-Reference) for all available options
- Learn about [Pattern Matching](./Pattern-Matching-Guide)
- Explore [Regular Expressions](./Regular-Expressions) for advanced patterns
- Check [Session System](./Session-System) for managing multiple replacements

## Quick Reference

| Task | Command |
|------|----------|
| Simple replacement | `sr --find "old" --replace "new" file.txt` |
| Preview changes | `sr --find "old" --replace "new" --preview file.txt` |
| Recursive | `sr --find "old" --replace "new" --recursive /path/` |
| With backup | `sr --find "old" --replace "new" --backup file.txt` |
| Regex | `sr --find "pattern" --replace "new" --regex file.txt` |
| Case-insensitive | `sr --find "old" --replace "new" --ignore-case file.txt` |
| Count matches | `sr --find "pattern" --recursive /path/ --count-only` |
| Create session | `sr --session "name" --find "old" --replace "new" file.txt` |