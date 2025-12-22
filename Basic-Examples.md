# Basic Examples

## Text Replacement Examples

### Simple String Replacement
```bash
sr --find "hello" --replace "hi" document.txt
```

### Replace in Multiple Files
```bash
sr --find "old_name" --replace "new_name" file1.txt file2.txt file3.txt
```

### Recursive Replacement
```bash
sr --find "TODO" --replace "DONE" --recursive ./src/
```

## Common Use Cases

### Update URLs
```bash
sr --find "http://example.com" --replace "https://example.com" --recursive ./website/
```

### Rename Variables
```bash
sr --find "\$oldVar" --replace "\$newVar" --regex --recursive ./code/
```

### Remove Whitespace
```bash
sr --find "  " --replace " " --recursive .
```

## Preview Before Applying

```bash
# Always preview changes first
sr --find "pattern" --replace "replacement" --preview /path/to/file
```

## Using Backups

```bash
# Create automatic backups
sr --find "old" --replace "new" --backup myfile.txt

# View backup location
ls ~/.sr-backups/
```

## Pattern Matching

### Case-Insensitive
```bash
sr --find "ERROR" --replace "WARNING" --ignore-case --recursive ./logs/
```

### Regular Expressions
```bash
sr --find "v\\d+\\.\\d+" --replace "v2.0" --regex app.json
```

## Session Management

```bash
# Create a named session
sr --session "batch-update" --find "old" --replace "new" --recursive ./data/

# List sessions
sr --session list

# Show session details
sr --session show "batch-update"

# Rollback if needed
sr --session rollback "batch-update"
```

## Binary File Safety

```bash
# Skip binary files automatically
sr --find "pattern" --replace "text" --skip-binary --recursive .
```

## Output and Reporting

```bash
# Count matches without replacing
sr --find "pattern" --recursive . --count-only

# Generate detailed report
sr --find "pattern" --replace "new" --report json > changes.json
```

## Next Steps
- [Quick Start Tutorial](./Quick-Start-Tutorial) for guided walkthrough
- [Command Reference](./Command-Reference) for all options
- [Pattern Matching Guide](./Pattern-Matching-Guide) for advanced patterns