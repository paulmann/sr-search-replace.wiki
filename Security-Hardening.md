# 🔐 Security Hardening

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

Security best practices and hardening guide for **sr** in production environments.

## Risk Assessment

| Risk Level | Scenario | Mitigation |
|------------|----------|------------|
| **Critical** | Processing binary files accidentally | Multi-layer detection, explicit `--binary` flag required |
| **High** | Permission escalation via backup files | Preserve ownership, validate file paths |
| **Medium** | Resource exhaustion with large files | File size limits, depth limits |
| **Low** | Information disclosure in metadata | Session metadata contains only command info |

## Security Best Practices

### 1. Access Control

```bash
# Run with least privileges
sudo -u appuser sr "*.conf" "search" "replace"

# Use dedicated service account
useradd -r -s /bin/false sr-user
sudo -u sr-user sr "*.conf" "search" "replace"

# Restrict backup directory access
mkdir -p /var/backups/sr
chmod 700 /var/backups/sr
chown root:root /var/backups/sr
```

### 2. Input Validation

```bash
# Validate patterns before processing
validate_pattern() {
  local pattern="$1"
  # Reject patterns with directory traversal
  if [[ "$pattern" == *".."* ]] || [[ "$pattern" == *"/"* ]]; then
    echo "Error: Pattern may contain directory traversal"
    return 1
  fi
  return 0
}

# Safe wrapper
sr_safe() {
  validate_pattern "$1" || return 1
  sr "$@"
}
```

### 3. Enterprise Security Wrapper

```bash
#!/bin/bash
# File: sr-secure-wrapper.sh

# Set secure defaults
export SR_MAX_DEPTH=10
export SR_MAX_FILE_SIZE_MB=10
export SR_NO_BACKUP=false
export SR_FORCE_BACKUP=true
export SR_MAX_BACKUPS=30
export SR_BINARY_CHECK_SIZE=4096

# Exclude sensitive directories
export SR_EXCLUDE_DIRS=".git,node_modules,dist,build,.cache,.env,secrets"

# Disable binary file processing
export SR_ALLOW_BINARY=false
export SR_BINARY_DETECTION_METHOD="multi_layer"

# Enable comprehensive logging
export SR_VERBOSE=true

# Execute original sr
/usr/local/bin/sr "$@"
```

### 4. Audit Logging

```bash
#!/bin/bash
# Comprehensive audit logging wrapper
AUDIT_LOG="/var/log/sr-audit.log"

log_invocation() {
  local user=$(whoami)
  local timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
  echo "$timestamp | INVOKE | user=$user | args=$*" >> "$AUDIT_LOG"
}

log_invocation "$@"
/usr/local/bin/sr "$@"
echo "$(date -u +"%Y-%m-%dT%H:%M:%SZ") | EXIT | code=$?" >> "$AUDIT_LOG"
```

### 5. File Path Security

**sr** implements built-in path validation:

- Rejects paths containing `..` (directory traversal)
- Skips `/proc`, `/sys`, `/dev` virtual filesystems  
- Validates backup directory structure
- Preserves original file permissions and ownership

## Compliance Considerations

### GDPR Compliance

```bash
# PII detection and redaction
sr --dry-run -E "*.log" \
  "([0-9]{3}-[0-9]{2}-[0-9]{4})" \
  "[SSN REDACTED]"

# Email address redaction
sr --dry-run -E "*.txt" \
  "([a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})" \
  "[EMAIL REDACTED]"
```

### HIPAA Compliance

```bash
# PHI detection patterns
PHI_PATTERNS=("patient name" "medical record" "diagnosis code")
for pattern in "${PHI_PATTERNS[@]}"; do
  sr --dry-run -i "*.doc" "$pattern" "[PHI REDACTED]"
done
```

## Security Checklist

- [ ] Run with least-privilege user account
- [ ] Enable backup creation (default)
- [ ] Set appropriate file size limits (`SR_MAX_FILE_SIZE_MB`)
- [ ] Set recursion depth limits (`SR_MAX_DEPTH`)
- [ ] Exclude sensitive directories (`SR_EXCLUDE_DIRS`)
- [ ] Enable comprehensive audit logging
- [ ] Always use `--dry-run` first on production systems
- [ ] Test rollback procedures before production use
- [ ] Restrict backup directory permissions
- [ ] Review session metadata after operations

## Related Topics

- [Environment Variables](https://github.com/paulmann/sr-search-replace/wiki/Environment-Variables) - Security-related environment variables
- [Enterprise Deployment](https://github.com/paulmann/sr-search-replace/wiki/Enterprise-Deployment) - Enterprise deployment guide
- [Backup & Rollback](https://github.com/paulmann/sr-search-replace/wiki/Backup-&-Rollback) - Backup and recovery