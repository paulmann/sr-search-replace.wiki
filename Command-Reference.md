# Command Reference

## Options

| Option | Description |
|--------|-------------|
| --find | Pattern to search |
| --replace | Replacement text |
| --recursive | Process directories recursively |
| --preview | Show changes without applying |
| --backup | Create backup before modifying |
| --session | Named session for tracking |
| --skip-binary | Skip binary files |
| --regex | Enable regex support |
| --ignore-case | Case-insensitive matching |
| --dry-run | Execute without filesystem changes |
| --count-only | Count matches only |
| --context | Show context around matches |
| --exclude | Exclude file patterns |
| --help | Display help information |
| --version | Show version |

## Examples

```bash
sr --find "old" --replace "new" file.txt
sr --find "pattern" --replace "new" --regex --recursive .
sr --find "text" --replace "new" --backup --session "task-1" /data/
```

## See Also
- [Basic Examples](./Basic-Examples)
- [Pattern Matching Guide](./Pattern-Matching-Guide)