# Backup & Rollback

Protect data with automatic backups and easy recovery.

## Automatic Backups

```bash
sr --find "old" --replace "new" --backup file.txt
```

## Backup Location

Backups stored in `~/.sr-backups/` by default.

## List Backups

```bash
sr --backup list
sr --backup list --detailed
```

## Restore from Backup

```bash
sr --backup restore "backup-id" /path/to/file
```

## Rollback Changes

```bash
sr --session rollback "session-id"
```

## Configuration

- **Backup Directory**: `SR_BACKUP_DIR` env var
- **Retention**: Configurable cleanup policies
- **Compression**: Auto-compression of old backups
- **Versioning**: Complete version history

## See Also
- [Session System](./Session-System)