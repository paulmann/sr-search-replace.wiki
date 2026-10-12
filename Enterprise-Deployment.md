# 🏢 Enterprise Deployment

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

Guide for deploying **sr** in enterprise and production environments.

## Overview

**sr** is designed with enterprise deployments in mind, offering:

- Centralized configuration management
- Audit logging and compliance
- High availability and disaster recovery
- Container and orchestration support
- CI/CD pipeline integration

## Installation for Enterprise

### Centralized Package Distribution

```bash
# Create a standardized package
mkdir -p sr-package/usr/local/bin
cp sr.sh sr-package/usr/local/bin/sr
chmod 755 sr-package/usr/local/bin/sr

# Debian/Ubuntu package
dpkg-deb --build sr-package sr_6.1.0_all.deb

# RHEL/CentOS package (using RPM)
rpmbuild -ba sr.spec
```

### npm for Node.js Teams

```bash
# Pin as devDependency for consistent versions across team
npm install --save-dev sr-search-replace

# Use via npx in scripts and CI
npx sr "*.js" "oldFunction" "newFunction"
```

## Docker/Container Deployment

```dockerfile
FROM alpine:3.14

RUN apk add --no-cache \\
    bash \\
    findutils \\
    sed \\
    grep \\
    file \\
    coreutils

COPY sr.sh /usr/local/bin/sr
RUN chmod +x /usr/local/bin/sr

ENTRYPOINT ["/usr/local/bin/sr"]
```

```bash
# Run with Docker
docker run -it --rm -v "$(pwd):/work" -w /work sr-image \
  "*.conf" "old-value" "new-value"
```

## CI/CD Integration

### GitHub Actions

```yaml
- name: Bulk replace config values
  run: npx sr-search-replace "*.env.example" "APP_ENV=local" "APP_ENV=production"
```

### Jenkins Pipeline

```groovy
stage('Update Configuration') {
  steps {
    sh 'sr --dry-run "*.conf" "staging-db" "prod-db"'
    sh 'sr "*.conf" "staging-db" "prod-db"'
  }
}
```

### GitLab CI

```yaml
update-config:
  script:
    - sr --dry-run "*.yml" "PLACEHOLDER" "$ACTUAL_VALUE"
    - sr "*.yml" "PLACEHOLDER" "$ACTUAL_VALUE"
```

## Centralized Logging Integration

```bash
#!/bin/bash
# File: sr-logger.sh
LOG_FILE="/var/log/sr-operations.log"

log_operation() {
  local user=$(whoami)
  local timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
  echo "$timestamp | $user | $*" >> "$LOG_FILE"
}

log_operation "START: $0 $*"
/usr/local/bin/sr "$@"
export exit_code=$?
log_operation "END: exit=$exit_code"
exit $exit_code
```

## High Availability Configuration

```bash
#!/bin/bash
# High availability wrapper with remote backup
PRIMARY_BACKUP_DIR="./backups"
SECONDARY_BACKUP_DIR="/mnt/backup-fs/sr-backups"

/usr/local/bin/sr "$@"
EXIT_CODE=$?

if [[ $EXIT_CODE -eq 0 ]]; then
  # Sync to secondary location
  LATEST_BACKUP=$(ls -td sr.backup.* 2>/dev/null | head -1)
  if [[ -n "$LATEST_BACKUP" ]]; then
    cp -r "$LATEST_BACKUP" "$SECONDARY_BACKUP_DIR/"
    echo "Backup replicated to secondary storage"
  fi
fi

exit $EXIT_CODE
```

## Kubernetes Deployment

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: sr-config
data:
  sr-config.sh: |
    #!/bin/bash
    export SR_MAX_DEPTH=20
    export SR_MAX_FILE_SIZE_MB=50
    export SR_NO_BACKUP=false
    export SR_VERBOSE=true
    export SR_EXCLUDE_DIRS=".git,node_modules"
    exec /usr/local/bin/sr "$@"
```

## Multi-Environment Configuration

```bash
#!/bin/bash
# Synchronize configuration across environments
ENVIRONMENTS="dev staging prod"

for env in $ENVIRONMENTS; do
  echo "=== Processing $env environment ==="
  cd "/opt/app/$env" || continue
  
  # Perform environment-specific replacements
  sr --verbose "*.json" \
    "api.endpoint=http://localhost" \
    "api.endpoint=https://$env-api.example.com"
    
  echo "Completed $env"
done
```

## Performance at Scale

| Scenario | Files | Total Size | Time | Rate |
|----------|-------|------------|------|------|
| Small text files | 1,000 | 10 MB | 2.1s | 476 files/s |
| Mixed file types | 500 | 100 MB | 3.8s | 132 files/s |
| Large files | 10 | 1 GB | 12.4s | 0.8 files/s |
| Binary detection | 5,000 | 50 MB | 4.2s | 1,190 files/s |
| Session rollback | 100 | 10 MB | 0.8s | 125 files/s |

## Related Topics

- [Security Hardening](https://github.com/paulmann/sr-search-replace/wiki/Security-Hardening) - Security best practices
- [Performance Tuning](https://github.com/paulmann/sr-search-replace/wiki/Performance-Tuning) - Performance optimization
- [Environment Variables](https://github.com/paulmann/sr-search-replace/wiki/Environment-Variables) - Configuration reference