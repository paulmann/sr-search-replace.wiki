# 🔧 Troubleshooting

Solutions to common issues encountered when using **sr**.

## Issue: "No files found matching pattern"

**Symptoms**: Command completes quickly with "No files found" message. Exit code 2.

**Solutions**:

```bash
# 1. Check if pattern is quoted correctly
# Wrong (shell expands pattern):
sr *.txt "search" "replace"
# Correct (sr handles pattern):
sr "*.txt" "search" "replace"

# 2. Check current directory
pwd
ls -la

# 3. Test pattern with find
find . -name "*.txt" -type f | head -5

# 4. Use verbose mode for debugging
sr -v "*.txt" "search" "replace"

# 5. Try explicit file list
sr file1.txt file2.txt "search" "replace"
```

## Issue: "Binary file detected, use --binary flag"

**Symptoms**: Processing stops with binary file warning. Exit code 6.

**Solutions**:

```bash
# 1. Verify file type
file suspicious-file.bin

# 2. Check if file is actually text
head -c 100 suspicious-file.bin | cat -A

# 3. Use appropriate detection method
sr --binary-method=file_only "*.bin" "search" "replace"

# 4. Skip binary files
sr --exclude-patterns="*.bin,*.exe,*.dll" "*.txt" "search" "replace"

# 5. Process binary files explicitly (CAREFUL!)
sr --binary "*.bin" "search" "replace"
```

## Issue: "Permission denied" on backup creation

**Symptoms**: Operation fails with permission errors. Exit code 4 or 5.

**Solutions**:

```bash
# 1. Check current directory permissions
ls -la .

# 2. Run with appropriate privileges
sudo sr "*.txt" "search" "replace"

# 3. Disable backups (last resort)
sr -nb "*.txt" "search" "replace"
```

## Issue: Rollback not working

**Symptoms**: `--rollback` doesn't restore files. "No backup directories found" message.

**Solutions**:

```bash
# 1. List available backups
sr --rollback-list

# 2. Check backup directory exists
ls -la | grep sr.backup

# 3. Verify backup integrity
ls -la sr.backup.*/.sr_session_metadata

# 4. Specify exact backup directory
sr --rollback=sr.backup.20240115_143022_123456789
```

## Issue: Pattern matches too many files

**Solutions**:

```bash
# Limit depth
sr -md 2 "**/*.conf" "search" "replace"

# Exclude directories
sr -xd node_modules,dist "**/*.js" "search" "replace"

# Limit file size
sr -xs 5 "*.log" "search" "replace"  # Skip files > 5MB

# Use dry-run first to see what would be affected
sr --dry-run -v "*.txt" "search" "replace"
```

## Issue: Case-sensitive when case-insensitive expected

```bash
# Add -i flag for case-insensitive matching
sr -i "*.txt" "Hello" "Hi"
# Now matches: hello, Hello, HELLO, HeLLo
```

## Issue: Replacing partial words unintentionally

```bash
# Use -w for whole-word matching
sr -w "*.txt" "cat" "dog"
# Now 'catalog' and 'scat' won't be matched
```

## Issue: Slow performance on large directories

```bash
# 1. Limit search depth
sr -md 3 "*.js" "search" "replace"

# 2. Exclude large directories
sr -xd node_modules,dist,vendor,target "*.js" "search" "replace"

# 3. Set file size limits
sr -xs 10 "*.log" "search" "replace"  # Max 10MB files

# 4. Use faster binary detection
sr --binary-method=grep_only "*.txt" "search" "replace"
```

## Debug Mode

```bash
# Enable comprehensive debugging
sr -d "*.conf" "old" "new" 2>&1 | tee debug.log

# Debug specific components
SR_DEBUG=true sr "*.txt" "search" "replace"

# Debug file discovery only
sr -d --dry-run "*.js" "dummy" "dummy" 2>&1 | grep -i "found\|match"

# Debug binary detection
sr -d --dry-run "*.bin" "dummy" "dummy" 2>&1 | grep -i "binary"
```

## Diagnostic Script

```bash
# Check system compatibility
for tool in bash find sed grep file stat; do
  if command -v $tool >/dev/null; then
    version=$($tool --version 2>&1 | head -1 | cut -d' ' -f2-4)
    echo "OK $tool: $version"
  else
    echo "MISSING $tool: NOT FOUND"
  fi
done

# Test sr functionality
echo "test content old" > /tmp/sr_test.txt
sr --dry-run "/tmp/sr_test.txt" "old" "new"
rm -f /tmp/sr_test.txt
```

## Related Topics

- [Error Codes](https://github.com/paulmann/sr-search-replace/wiki/Error-Codes) - Complete exit code reference
- [FAQ](https://github.com/paulmann/sr-search-replace/wiki/FAQ) - Frequently asked questions
- [Support Channels](https://github.com/paulmann/sr-search-replace/wiki/Support-Channels) - Getting help