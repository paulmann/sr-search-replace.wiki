# Backup & Rollback
Protect your data with comprehensive backup strategies and easy rollback options. sr-search-replace automatically creates backups before changes, allowing you to recover if something goes wrong.

## Table of Contents
- [Understanding Backups](#understanding-backups)
- [Automatic Backup Creation](#automatic-backup-creation)
- [Backup Location and Storage](#backup-location-and-storage)
- [Listing and Viewing Backups](#listing-and-viewing-backups)
- [Restoring from Backups](#restoring-from-backups)
- [Rollback Changes](#rollback-changes)
- [Session-Based Rollback](#session-based-rollback)
- [Backup Management](#backup-management)
- [Configuration](#configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Understanding Backups

### What are Backups?

Backups are automatically created copies of your original files before any replacement is made. They allow you to revert changes if needed.

### When are Backups Created?

Backups are created automatically when you use the `--backup` flag:

```bash
sr "*.txt" "old" "new" --backup
```

Without this flag, no automatic backup is created. However, the restore functionality still works with session data.

### Backup Safety

Every modification can be undone:
- Original file version is always recoverable
- No data loss unless explicitly deleted
- Backups stored separately from working files

## Automatic Backup Creation

### Enable Backup During Replacement

Create a backup automatically before replacing text:

```bash
# Simple backup
sr "*.py" "old_name" "new_name" --backup

# With recursion
sr "*.py" "old_name" "new_name" --recursive --backup

# Specific file with backup
sr "old" "new" config.ini --backup
```

### Backup Before Large Operations

For critical operations, always use backup:

```bash
# Replace across entire project
sr "*.java" "deprecated" "current" --recursive --backup

# Production configuration
sr "production-db" "staging-db" settings.conf --backup

# All documentation
sr "v1.0" "v2.0" --recursive docs/ --backup
```

## Backup Location and Storage

### Default Backup Location

Backups are stored in the user's home directory by default:

```bash
~/.sr-backups/
```

This location contains:
- Individual file backups
- Backup metadata
- Session information

### Custom Backup Directory

Set a custom backup location using environment variable:

```bash
# Linux/macOS
export SR_BACKUP_DIR=/path/to/custom/backups
sr "*.txt" "old" "new" --backup

# Windows (PowerShell)
$env:SR_BACKUP_DIR="C:\Backups\sr-backups"
sr "*.txt" "old" "new" --backup
```

## Listing and Viewing Backups

### List All Backups

View all available backups:

```bash
sr --backup list
```

### Detailed Backup Information

View detailed backup information:

```bash
sr --backup list --detailed
```

Output includes:
- Backup ID
- Original file path
- File size
- Modification date

### Filter Backups by File

List backups for a specific file:

```bash
sr --backup list --file="config.ini"
sr --backup list --file="*.txt"
```

## Restoring from Backups

### Restore Single File

Restore a file from its most recent backup:

```bash
sr --restore "file.txt"
```

### Restore with Backup ID

Restore a specific backup by ID:

```bash
sr --backup restore "backup-20250223-153045-file.txt"
```

### Restore to Different Location

Restore backup to a new location:

```bash
sr --backup restore "backup-id" --output="/path/to/restored/file.txt"
```

### Restore Multiple Files

Restore all backups from a pattern:

```bash
# Restore all .txt file backups
sr --restore "*.txt"

# Restore all backups from a session
sr --restore --session="migration-session"
```

## Rollback Changes

### Immediate Rollback

Undo the last replacement operation:

```bash
sr --undo
```

This reverts the most recent change using session data.

### Rollback Multiple Operations

Undo the last N operations:

```bash
sr --undo 3
```

Reverts the last 3 replacement operations.

## Session-Based Rollback

### Using Sessions for Grouped Changes

Group related changes in a session:

```bash
sr "*.py" "oldAPI" "newAPI" --session="api-migration"
sr "*.py" "old_method" "new_method" --session="api-migration"
sr "*.py" "deprecated" "current" --session="api-migration"
```

### Rollback Entire Session

Undo all changes from a session:

```bash
sr --session rollback "api-migration"
```

## Backup Management

### Check Backup Storage Size

View total backup storage usage:

```bash
sr --backup info
```

### Delete Old Backups

Remove backups older than a specified date:

```bash
sr --backup cleanup --older-than="2025-01-01"
```

### Backup Retention Policy

Automatically manage backups:

```bash
# Keep only recent 30 days
sr --backup cleanup --keep="30days"

# Keep only last 100 backups
sr --backup cleanup --keep="100backups"
```

## Configuration

### Environment Variables

```bash
# Backup directory
SR_BACKUP_DIR="~/.sr-backups"

# Auto-backup on all operations
SR_AUTO_BACKUP="true"

# Backup compression
SR_BACKUP_COMPRESS="true"

# Retention days
SR_BACKUP_RETENTION="90"
```

### Configuration File

Create `~/.sr-config.yml`:

```yaml
backup:
  enabled: true
  directory: ~/.sr-backups
  auto_backup: false
  compression: true
  retention_days: 90
```

## Best Practices

### 1. Always Use Backup for Important Changes

```bash
# Development
sr "*.py" "old" "new" --backup

# Production
sr "*.conf" "old_value" "new_value" --backup
```

### 2. Create Backups Before Large Operations

```bash
# Before refactoring
sr "*.java" "OldClass" "NewClass" --recursive --backup

# Before migration
sr "*.sql" "old_schema" "new_schema" --backup
```

### 3. Use Sessions for Related Changes

```bash
sr "*.py" "oldAPI" "newAPI" --session="v2-migration" --backup
sr "*.py" "old_method" "new_method" --session="v2-migration" --backup
sr "*.md" "v1" "v2" --session="v2-migration" --backup
```

### 4. Regular Backup Cleanup

```bash
# Monthly cleanup
sr --backup cleanup --older-than="2025-01-01"

# Keep disk usage manageable
sr --backup cleanup --keep="30days"
```

### 5. Test Before Production

```bash
# Test in development
sr "*.conf" "old" "new" --dry-run

# If correct, apply with backup
sr "*.conf" "old" "new" --backup

# Monitor changes
sr --backup list --recent 5
```

## Troubleshooting

### Backup Not Found

**Problem**: Cannot find backup for a file

**Solutions**:

```bash
# Check if backup directory exists
ls -la ~/.sr-backups/

# List all available backups
sr --backup list

# Check custom backup directory
echo $SR_BACKUP_DIR

# Verify file was backed up
sr --backup list --file="myfile.txt"
```

### Restore Failed

**Problem**: Restore operation returns error

**Solutions**:

```bash
# Verify backup exists and is valid
sr --backup list --detailed

# Try restore with specific backup ID
sr --backup restore "exact-backup-id"

# Check disk space
df -h

# Restore to temporary location first
sr --backup restore "backup-id" --output="/tmp/restored.txt"
```

### Backup Disk Space Issues

**Problem**: Backups consuming too much disk space

**Solutions**:

```bash
# Check backup size
sr --backup info

# Remove old backups
sr --backup cleanup --older-than="2025-01-01"

# Limit backup retention
sr --backup cleanup --keep="30days"

# Compress existing backups
sr --backup compress
```

### Session Rollback Not Working

**Problem**: Cannot rollback session changes

**Solutions**:

```bash
# Verify session exists
sr --session list

# Check session details
sr --session info "session-name"

# Try direct file restore
sr --restore "affected-file.txt"

# Use backup restore as fallback
sr --backup restore "backup-id"
```

## See Also

- [Session System](./Session-System) - Learn about session management
- [Basic Examples](./Basic-Examples) - Common usage patterns
- [Command Reference](./Command-Reference) - All available commands
- [Quick Start Tutorial](./Quick-Start-Tutorial) - Getting started guide