# Tool Configuration

## Config File

```json
{
  "enableBackup": true,
  "backupDir": "~/.sr-backups",
  "skipBinary": true,
  "logLevel": "INFO",
  "timeout": 300,
  "maxRetries": 3
}
```

## Settings

- Backup enabled/disabled
- Binary file detection  
- Logging level
- Operation timeout
- Retry attempts

[Environment Variables](./Environment-Variables)

## Direct Code Configuration

Alternatively, you can configure sr-search-replace by directly modifying the constants and variables defined at the beginning of the source code. This approach is useful when you want to compile the tool with specific default settings baked into the binary, or when working in development environments where configuration files might not be available.

### Configuration Constants in Source Code

#### Python Implementation

If you're working with the Python version of sr-search-replace, locate the configuration constants section at the top of the main module:

```python
# Configuration Constants
DEFAULT_TIMEOUT = 300                    # Operation timeout in seconds
MAX_RETRY_ATTEMPTS = 3                   # Maximum number of retries on failure
BACKUP_ENABLED = True                    # Enable/disable automatic backups
BACKUP_DIRECTORY = "~/.sr-search-replace/backups"  # Backup storage location
LOG_LEVEL = "INFO"                       # Logging level: DEBUG, INFO, WARNING, ERROR
LOG_FILE = "~/.sr-search-replace/sr-search-replace.log"  # Log file path
BINARY_DETECTION_ENABLED = True          # Detect and skip binary files
BINARY_EXTENSIONS = ['.bin', '.exe', '.dll', '.so', '.o']  # Binary file extensions
SESSION_DB_PATH = "~/.sr-search-replace/sessions.db"  # Session database location
BUFFER_SIZE = 8192                       # I/O buffer size for file operations
CHARSET = 'utf-8'                        # Default character encoding
RECURSIVE_BY_DEFAULT = False             # Enable recursive search by default
RESPECT_GITIGNORE = True                 # Respect .gitignore patterns
```

To modify default behavior, edit these constants before compilation or runtime initialization:

```python
# Example: Increase timeout and change log level
DEFAULT_TIMEOUT = 600                    # Increased from 300 seconds
LOG_LEVEL = "DEBUG"                      # Changed to DEBUG for troubleshooting
BACKUP_DIRECTORY = "/custom/backup/path" # Custom backup location
```

#### Bash/Shell Implementation

For Bash-based implementations, edit the configuration variables at the top of the script:

```bash
#!/bin/bash

# ============================================
# SR-SEARCH-REPLACE CONFIGURATION VARIABLES
# ============================================

# Timeout settings
OPERATION_TIMEOUT=300                    # seconds
CONNECTION_TIMEOUT=30                    # seconds

# Retry settings
MAX_RETRIES=3
RETRY_DELAY=2                            # seconds between retries

# Backup configuration
BACKUP_ENABLED=true
BACKUP_DIR="${HOME}/.sr-search-replace/backups"
BACKUP_RETENTION_DAYS=30                 # Keep backups for 30 days

# Logging
LOG_ENABLED=true
LOG_LEVEL="INFO"                         # DEBUG, INFO, WARNING, ERROR
LOG_FILE="${HOME}/.sr-search-replace/logs/sr-replace.log"
LOG_ROTATION_SIZE=10485760               # 10 MB

# File processing
BINARY_DETECTION=true
SKIP_HIDDEN_FILES=false
RESPECT_GITIGNORE=true

# Performance
PARALLEL_PROCESSING=true
MAX_PARALLEL_JOBS=$(nproc)               # Use all available cores
BUFFER_SIZE=8192
```

#### C/C++ Implementation

For compiled C/C++ versions, configuration constants are typically in a header file:

```c
// config.h
#ifndef SR_SEARCH_REPLACE_CONFIG_H
#define SR_SEARCH_REPLACE_CONFIG_H

// Timeout configuration
#define DEFAULT_TIMEOUT_SECONDS 300
#define CONNECTION_TIMEOUT_SECONDS 30

// Retry settings
#define MAX_RETRY_ATTEMPTS 3
#define RETRY_DELAY_MS 2000

// Backup settings
#define BACKUP_ENABLED 1
#define BACKUP_DIRECTORY "~/.sr-search-replace/backups"
#define BACKUP_RETENTION_DAYS 30

// Buffer configuration
#define IO_BUFFER_SIZE 8192
#define MAX_BUFFER_SIZE 67108864          // 64 MB

// String encoding
#define DEFAULT_CHARSET "UTF-8"
#define SUPPORT_UTF16 1
#define SUPPORT_UNICODE 1

// File processing
#define BINARY_DETECTION_ENABLED 1
#define DETECT_BY_CONTENT 1
#define DETECT_BY_EXTENSION 1

// Logging
#define LOG_LEVEL LOG_INFO
#define LOG_TO_FILE 1
#define LOG_FILE "/tmp/sr-search-replace.log"
#define LOG_ROTATION_ENABLED 1
#define LOG_MAX_SIZE 10485760              // 10 MB

// Performance
#define PARALLEL_PROCESSING 1
#define USE_MMAP 1
#define CACHE_ENABLED 1

#endif // SR_SEARCH_REPLACE_CONFIG_H
```

### Advantages of Direct Code Configuration

- **Compile-time Optimization**: Settings baked into binary for maximum performance
- **No Runtime Overhead**: No file I/O needed to read configuration
- **Guaranteed Defaults**: Consistent behavior across deployments
- **Development Flexibility**: Easy to test different configurations
- **Cross-platform**: Works the same on all systems

### Disadvantages of Direct Code Configuration

- **Requires Recompilation**: Changes need recompilation/reinstall
- **Less Portable**: Different binaries for different configurations  
- **Version Control**: Configuration changes tracked in source code
- **Deployment Complexity**: Need different builds for different environments
- **Team Coordination**: Changes require code review and merge

### Common Configuration Modifications

**Disable Backup for Performance:**

```python
BACKUP_ENABLED = False
```

**Increase Buffer Size for Large Files:**

```python
BUFFER_SIZE = 65536  # 64 KB instead of default 8 KB
```

**Enable Debug Logging:**

```python
LOG_LEVEL = "DEBUG"
```

**Customize Binary File Detection:**

```python
BINARY_EXTENSIONS = [
    '.bin', '.exe', '.dll', '.so', '.o',
    '.pdf', '.zip', '.tar', '.gz',
    '.jpg', '.png', '.gif', '.mp3', '.mp4'
]
```

### Comparison: Config File vs Direct Code

| Aspect | Config File | Direct Code |
|--------|-------------|-------------|
| Flexibility | High | Low |
| Performance | Good | Excellent |
| Ease of Change | Easy | Hard |
| Runtime Overhead | Small | None |
| Portability | High | Low |
| Version Control | Optional | Automatic |
| Team Workflow | Better | More Complex |