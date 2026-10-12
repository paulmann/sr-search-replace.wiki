# Backup & Rollback

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

Protect your data with comprehensive backup strategies and easy rollback options. sr-search-replace automatically creates backups before changes by default, allowing you to recover if something goes wrong.

## Important: Backup Behavior

**By default, sr-search-replace CREATES BACKUPS automatically** unless you explicitly disable them with the `-nb` flag.

### Backup Control Flags

| Flag | Long Form | Behavior |
|------|-----------|----------|
| `-nb` | `--no-backup` | **Disable** automatic backup creation |
| `-fb` | `--force-backup` | **Force** backup creation (overrides config) |
| `-nbf` | `--no-backup-folder` | Create backups in same directory instead of folder |

To disable backups (not recommended):
```bash
sr "*.txt" "old" "new" --no-backup
```

To force backups even if configured to disable:
```bash
sr "*.txt" "old" "new" --force-backup
```

## Table of Contents
- [Understanding Backups](#understanding-backups)
- [Automatic Backup Creation](#automatic-backup-creation)
- [Backup Location and Storage](#backup-location-and-storage)
- [Listing and Viewing Backups](#listing-and-viewing-backups)
- [Restoring from Backups](#restoring-from-backups)
- [Rollback Changes](#rollback-changes)
- [Session-Based Rollback](#session-based-rollback)
- [Backup Management](#backup-management)
- [Backup & Recovery Workflow](#backup--recovery-workflow)
- [Configuration](#configuration)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Understanding Backups

### What are Backups?

Backups are automatically created copies of your original files before any replacement is made. They allow you to revert changes if needed.

### When are Backups Created?

Backups are created automatically when you use sr-search-replace, **UNLESS you use the `-nb` (--no-backup) flag**:

```bash
# Backups are created by default
sr "*.txt" "old" "new"

# Explicitly disable backups
sr "*.txt" "old" "new" --no-backup

# Force backups even if disabled in config
sr "*.txt" "old" "new" --force-backup
```

### Backup Safety

Every modification can be undone:
- Original file version is always recoverable
- No data loss unless explicitly deleted
- Backups stored separately from working files

## Automatic Backup Creation

### Enable Backup During Replacement

Create a backup automatically before replacing text:

```bash
# Simple backup (enabled by default)
sr "*.py" "old_name" "new_name"

# With recursion
sr "*.py" "old_name" "new_name" --recursive

# Specific file with backup
sr "old" "new" config.ini
```

### Backup Before Large Operations

For critical operations, backups are already enabled by default:

```bash
# Replace across entire project (backups enabled by default)
sr "*.java" "deprecated" "current" --recursive

# Production configuration
sr "production-db" "staging-db" settings.conf

# All documentation
sr "v1.0" "v2.0" --recursive docs/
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
sr "*.txt" "old" "new"

# Windows (PowerShell)
$env:SR_BACKUP_DIR="C:\\Backups\\sr-backups"
sr "*.txt" "old" "new"
```

### Backup Naming Convention

Backups are named with timestamps and file information:

```
sr.backup.20250223_153045/
  config.ini
  data.json
  file.txt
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

## Restoring from Backups

### Restore Single File

Restore a file from its most recent backup:

```bash
sr --restore "file.txt"
```

### Restore with Backup ID

Restore a specific backup by ID:

```bash
sr --backup restore "sr.backup.20250223_153045"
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

### Rollback Multiple Operations

Undo the last N operations:

```bash
sr --undo 3
```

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

## Backup & Recovery Workflow

The following diagram illustrates how sr-search-replace handles backup creation and recovery:

```mermaid
graph TD
    A["Start: sr Command"] --> B{"Check Backup<br/>Settings"}
    B -->|No -nb flag| C["Backup Enabled<br/>(Default)"]
    B -->|With -nb flag| D["Backup Disabled"]
    C --> E["Create Session ID"]
    E --> F["Find Matching Files"]
    F --> G["Create Backups in<br/>~/.sr-backups/"]
    G --> H["Process Files<br/>Search & Replace"]
    H --> I{"Success?"}
    I -->|Yes| J["Save Session<br/>Metadata"]
    I -->|No| K["Keep Backups<br/>Available for Restore"]
    D --> F
    J --> L{"User Action"}
    K --> L
    L -->|Restore Original| M["sr --rollback"]
    L -->|View Backups| N["sr --backup list"]
    L -->|Cleanup Old| O["sr --backup cleanup"]
    M --> P["Search ~/.sr-backups/<br/>for Backup Files"]
    N --> P
    O --> P
    P --> Q["Load Session<br/>Metadata"]
    Q --> R["Read Modified<br/>Files List"]
    R --> S{"Files Found?"}
    S -->|Yes| T["Restore Files from<br/>Backup Directory"]
    S -->|No| U["Check Legacy<br/>Structure"]
    U --> T
    T --> V["Preserve Ownership<br/>& Permissions"]
    V --> W["Update Session<br/>Metadata"]
    W --> X["Cleanup Old<br/>Backups if Configured"]
    X --> Y["Complete: Files<br/>Restored"]
    style C fill:#90EE90
    style D fill:#FFB6C6
    style G fill:#87CEEB
    style M fill:#FFD700
    style T fill:#FFD700
    style Y fill:#90EE90
```

### Workflow Explanation

1. **Backup Creation Phase** (Left side)
   - Backup is enabled by default (unless `-nb` flag is used)
   - Session ID is generated and metadata is created
   - Files are discovered based on pattern
   - Backups are created in `~/.sr-backups/`
   - Files are processed with search & replace
   - Session metadata is saved with file list

2. **Recovery Phase** (Right side, initiated when needed)
   - User runs restore command: `sr --rollback`
   - System searches for backup directories
   - Session metadata is loaded (contains original command and file list)
   - Modified files list is read from metadata
   - If list not found, falls back to filesystem scan
   - Backup files are restored to original locations
   - File ownership and permissions are preserved
   - Old backups are cleaned up if configured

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
  compression: true
  retention_days: 90
```

## Best Practices

### 1. Understand Default Behavior

Backups are created by default. To disable them, use `-nb`:

```bash
# Backups enabled (default)
sr "*.py" "old" "new"

# Backups disabled
sr "*.py" "old" "new" --no-backup
```

### 2. Create Backups Before Large Operations

```bash
# Before refactoring (backups enabled by default)
sr "*.java" "OldClass" "NewClass" --recursive

# Before migration
sr "*.sql" "old_schema" "new_schema"
```

### 3. Use Sessions for Related Changes

```bash
sr "*.py" "oldAPI" "newAPI" --session="v2-migration"
sr "*.py" "old_method" "new_method" --session="v2-migration"
sr "*.md" "v1" "v2" --session="v2-migration"

# If needed, rollback entire session
sr --session rollback "v2-migration"
```

### 4. Regular Backup Cleanup

```bash
# Monthly cleanup
sr --backup cleanup --older-than="2025-01-01"

# Keep disk usage manageable
sr --backup cleanup --keep="30days"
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

# Verify file was backed up
sr --backup list --file="myfile.txt"
```

### Restore Failed

**Problem**: Restore operation returns error

**Solutions**:

```bash
# Verify backup exists and is valid
sr --backup list --detailed

# Check disk space
df -h

# Restore to temporary location first
sr --backup restore "backup-id" --output="/tmp/restored.txt"
```

## See Also

- [Session System](./Session-System) - Learn about session management
- [Basic Examples](./Basic-Examples) - Common usage patterns
- [Command Reference](./Command-Reference) - All available commands
- [Quick Start Tutorial](./Quick-Start-Tutorial) - Getting started guide