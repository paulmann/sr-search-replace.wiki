# Basic Examples

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

Practical examples for common sr-search-replace tasks. Focus on the simplified syntax: `sr "*.[EXT]" "[FIND]" "[REPLACETO]"` and the typical workflow of **search** and **restore if needed**.

## Table of Contents

- [The Simplified Syntax](#the-simplified-syntax)
- [Basic Commands](#basic-commands)
- [Single File Replacements](#single-file-replacements)
- [Multiple File Replacements](#multiple-file-replacements)
- [Common Use Cases](#common-use-cases)
- [Text Manipulation Examples](#text-manipulation-examples)
- [Advanced Pattern Examples](#advanced-pattern-examples)
- [Troubleshooting](#troubleshooting)
- [Best Practices](#best-practices)

## The Simplified Syntax

### Core Principle

sr-search-replace is designed to reduce complexity by using a simplified syntax:

```bash
sr "*.[EXT]" "[FIND]" "[REPLACETO]"
```

where:
- `*.[EXT]` = File pattern (all files of specific type)
- `[FIND]` = Text to search for
- `[REPLACETO]` = Text to replace it with

### Standard Workflow

The typical workflow for safe replacements:

```bash
# Step 1: Execute replacement
sr "*.txt" "old" "new"

# Step 2: If needed, restore from backup
sr --restore
```

### Real-World Examples

```bash
# Replace in Python files
sr "*.py" "import old_module" "import new_module"

# Update HTML tags
sr "*.html" "<div>" "<section>"

# Fix JavaScript variable names
sr "*.js" "const oldName" "const newName"

# Update CSS classes
sr "*.css" ".old-class" ".new-class"
```

## Basic Commands

### Replace Text

Simple replacement in a single file:

```bash
sr "hello" "hi" greeting.txt
```

### Replace in All Files of Type

Replace across all files with specific extension:

```bash
sr "*.md" "README" "Documentation"
```

### Restore from Backup

If replacement wasn't correct, restore the original:

```bash
sr --restore greeting.txt
```

This reverts the file to its state before the last replacement.

### Restore All Files

Restore multiple files from backups:

```bash
sr --restore *.txt
sr --restore *.md
```

### Show Help

View all available options:

```bash
sr --help
```

## Single File Replacements

### Replace Specific String

Replace exact text in one file:

```bash
sr "2023" "2024" document.txt
```

Works with the file directly without wildcards.

### Replace with Special Characters

When text contains special chars, use quotes:

```bash
sr "<old>" "<new>" file.xml
sr "$price" "$amount" config.ini
sr "path/to/old" "path/to/new" settings.json
```

### Replace Full Paths

Replace file paths in configuration:

```bash
sr "/old/path/to/file" "/new/path/to/file" config.conf
```

## Multiple File Replacements

### Replace Across All Files of Type

Update all Python files:

```bash
sr "*.py" "old_function" "new_function"
```

Updates all .py files in current directory.

### Replace in Nested Directories

Search entire project recursively:

```bash
sr "*.js" "deprecated" "current" --recursive src/
```

Processes all .js files in src/ and all subdirectories.

### Multiple File Extensions

Replace in different file types:

```bash
sr "*.{py,pyx,pxd}" "old_name" "new_name"
sr "*.{html,htm}" "<strong>" "<b>"
sr "*.{js,ts,jsx,tsx}" "const " "let "
```

### Exclude Specific Directories

Skip certain folders during replacement:

```bash
sr "*.py" "old" "new" --exclude ".git" --exclude "__pycache__" --recursive .
```

## Common Use Cases

### Update Variable Names

**Example: Refactor Python variable**

```bash
# Before
sr "*.py" "user_name" "username" --recursive src/
sr --restore  # if needed

# This changes: user_name → username in all Python files
```

### Update API Endpoints

**Example: Change API version**

```bash
sr "*.py" "/api/v1/" "/api/v2/" --recursive .
```

### Fix Import Statements

**Example: Update module imports**

```bash
sr "*.js" "require('./old-module')" "require('./new-module')" --recursive src/
```

### Update Configuration Files

**Example: Change settings**

```bash
sr "*.ini" "port=8080" "port=3000"
sr "*.conf" "debug=false" "debug=true"
sr "*.env" "DATABASE_URL=old" "DATABASE_URL=new"
```

### Refactor Class Names

**Example: Rename class**

```bash
sr "*.java" "class OldClassName" "class NewClassName"
sr "*.cs" "public class OldName" "public class NewName"
```

### Update URL References

**Example: Change domain**

```bash
sr "*.html" "https://old-domain.com" "https://new-domain.com" --recursive .
```

## Text Manipulation Examples

### Fix Whitespace

**Example: Remove extra spaces**

```bash
sr "*.txt" "  " " " --recursive .  # Double spaces to single
```

### Add Prefix to Lines

**Example: Comment out imports**

```bash
sr "*.py" "import " "# import "  # Comments all imports
```

### Update Documentation

**Example: Fix typos**

```bash
sr "*.md" "occured" "occurred" --recursive docs/
sr "*.md" "recieve" "receive" --recursive docs/
```

### Replace HTML Entities

**Example: Update entity references**

```bash
sr "*.html" "&nbsp;" "&#160;" --recursive pages/
```

## Advanced Pattern Examples

### Case-Insensitive Replacement

**Example: Normalize terminology**

```bash
sr "*.md" "api" "API" --ignore-case --recursive docs/
# Matches: API, Api, api → all become API
```

### Regular Expression Patterns

**Example: Update function declarations**

```bash
sr --regex "function\\s+(\\w+)" "const $1 =" *.js
# Converts: function getName() → const getName =
```

**Example: Extract values**

```bash
sr --regex "user_id=\\d+" "uid=12345" data.txt
```

### Preview Before Applying

**Example: Verify changes first**

```bash
# Check what will change
sr "*.py" "old" "new" --dry-run --recursive src/

# If correct, apply it
sr "*.py" "old" "new" --recursive src/
```

### Count Matches

**Example: Audit usage**

```bash
# Count occurrences
sr --count-only "TODO" *.js

# Output: file1.js: 3 matches, file2.js: 1 match, Total: 4
```

## Troubleshooting

### Pattern Not Matching

**Problem**: Text exists but doesn't match

**Solution 1**: Check for whitespace

```bash
# Try with regex to match any whitespace
sr --regex "old\\s+text" "new text" file.txt
```

**Solution 2**: Try case-insensitive

```bash
sr "Old" "New" --ignore-case file.txt
```

**Solution 3**: Check file encoding

```bash
sr "pattern" "replacement" --encoding utf-8 file.txt
```

### Unintended Replacements

**Problem**: Replaced text you didn't want to

**Solution**: Use restore command

```bash
sr --restore affected_file.txt
```

### Performance Issues

**Problem**: Replacement is slow on large directories

**Solution 1**: Target specific directories

```bash
# Instead of: sr "*.txt" "old" "new" --recursive .
# Use: sr "*.txt" "old" "new" --recursive data/
```

**Solution 2**: Skip binary files

```bash
sr "*.py" "old" "new" --skip-binary --recursive .
```

## Best Practices

### 1. Always Preview First

```bash
# Preview
sr "*.js" "old" "new" --dry-run --recursive src/

# Apply
sr "*.js" "old" "new" --recursive src/
```

### 2. Create Backups

Automatically backup files before changes:

```bash
sr "*.py" "old" "new" --backup --recursive .
```

### 3. Use Dry-Run for Critical Files

```bash
# For production files, always preview
sr "*.conf" "old_value" "new_value" --dry-run /etc/
```

### 4. Use Sessions for Related Changes

```bash
sr "*.py" "oldAPI" "newAPI" --session "migration" --backup
sr "*.md" "oldAPI" "newAPI" --session "migration" --backup
# Track all related changes
```

### 5. Restore When Needed

```bash
# If something went wrong
sr --restore *.py
```

## Next Steps

Now you have practical examples to work with. For more information:

- See [Quick Start Tutorial](Quick-Start-Tutorial) for step-by-step guide
- Read [Command Reference](Command-Reference) for all available options
- Check [Pattern Matching Guide](Pattern-Matching-Guide) for complex searches
- Learn about [Regular Expressions](Regular-Expressions) for advanced patterns