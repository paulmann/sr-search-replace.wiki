# Tool Configuration

Comprehensive guide to configuring sr-search-replace through configuration files and direct code modification. All default parameters are defined in the Bash/Shell implementation.

## Table of Contents

- [Configuration via Config File](#configuration-via-config-file)
- [Configuration via Direct Code Modification](#configuration-via-direct-code-modification)
  - [Default Behavior Settings](#default-behavior-settings)
  - [Search/Replace Parameters](#searchreplace-parameters)
  - [Tool Configuration](#tool-configuration)
  - [Color Scheme Customization](#color-scheme-customization)
  - [Exclusion Patterns](#exclusion-patterns)
  - [Binary Detection Settings](#binary-detection-settings)
  - [Rollback Settings](#rollback-settings)

---

## Configuration via Config File

sr-search-replace supports JSON-based configuration files for easy customization without modifying the script code. Configuration files allow you to set default values for all common options.

### Config File Location

The script looks for configuration files in the following locations (in order):

1. `~/.sr-search-replace/config.json` (User config)
2. `/etc/sr-search-replace/config.json` (System-wide config)
3. `./.sr-config.json` (Project-specific config)

### Config File Format

**Example `~/.sr-search-replace/config.json`:**

```json
{
  "enableBackup": true,
  "backupDir": "~/.sr-backups",
  "skipBinary": true,
  "logLevel": "INFO",
  "timeout": 300,
  "maxRetries": 3,
  "excludePatterns": [".git", "node_modules", "*.bak"],
  "debugMode": false
}
```

### Supported Config Parameters

The following JSON parameters can be set in the config file:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enableBackup` | boolean | `true` | Create backups before replacements |
| `backupDir` | string | `~/.sr-backups` | Backup directory location |
| `skipBinary` | boolean | `true` | Skip binary files during processing |
| `logLevel` | string | `"INFO"` | Log level (DEBUG, INFO, WARNING, ERROR) |
| `timeout` | number | `300` | Operation timeout in seconds |
| `maxRetries` | number | `3` | Maximum number of retry attempts |
| `excludePatterns` | array | `[".git"]` | File patterns to exclude |
| `excludeDirs` | array | `["node_modules"]` | Directories to exclude |
| `debugMode` | boolean | `false` | Enable debug output |
| `recursiveMode` | boolean | `true` | Enable recursive directory processing |
| `preserveOwnership` | boolean | `true` | Preserve file ownership/permissions |
| `maxDepth` | number | `100` | Maximum recursion depth |
| `maxFileSizeMB` | number | `100` | Maximum file size in MB to process |
| `timestampFormat` | string | `"%Y%m%d_%H%M%S"` | Backup timestamp format |
| `sedDelimiter` | string | `"|"` | Delimiter for sed operations |

### How Config File Values are Applied

When the script starts:

1. Script loads built-in defaults from code (see below)
2. If config file exists, values from JSON override built-in defaults
3. Command-line arguments override both config file and built-in defaults

**Priority Order (highest to lowest):**
```
Command-line args > Config file > Built-in defaults
```

---

## Configuration via Direct Code Modification

For advanced users who need tight control over defaults, you can edit the sr.sh script directly. Configuration constants are defined in a dedicated section at the top of the script.

### Default Behavior Settings

These readonly variables define fundamental behavior defaults:

```bash
readonly SESSION_VERSION="6.1.0"               # Script version
readonly DEFAULT_DEBUG_MODE=false               # Enable detailed debug output
readonly DEFAULT_RECURSIVE_MODE=true            # Process directories recursively
readonly DEFAULT_DRY_RUN=false                  # Preview mode (no actual changes)
readonly DEFAULT_CREATE_BACKUPS=true            # Automatically create backups
readonly DEFAULT_BACKUP_IN_FOLDER=true          # Organize backups in folders
readonly DEFAULT_FORCE_BACKUP=false             # Always backup, even if skipped
readonly DEFAULT_PRESERVE_OWNERSHIP=true        # Keep file owner/permissions
readonly DEFAULT_MAX_DEPTH=100                  # Max directory recursion depth
readonly DEFAULT_TIMESTAMP_FORMAT="%Y%m%d_%H%M%S"  # Backup timestamp format
readonly DEFAULT_BACKUP_PREFIX="sr.backup"     # Backup file/folder prefix
readonly DEFAULT_TEMP_DIR="/tmp"              # Temporary directory location
readonly DEFAULT_SED_DELIMITER="|"             # Separator for sed s command
readonly DEFAULT_SKIP_HIDDEN_FILES=false        # Skip files starting with dot
readonly DEFAULT_SKIP_BINARY_FILES=true         # Skip binary files
readonly DEFAULT_MAX_FILE_SIZE_MB=100           # Max file size to process (MB)
readonly DEFAULT_ENCODING="UTF-8"              # Default file encoding
readonly DEFAULT_SEARCH_DIR="."                # Default search directory
readonly DEFAULT_REPLACE_MODE="inplace"        # inplace, copy, or backup_only
```

**Key Defaults Explained:**

- **DEBUG_MODE**: When `false`, minimal output shown. Set to `true` for troubleshooting
- **RECURSIVE_MODE**: When `true`, processes all subdirectories. Set to `false` to limit to current dir only
- **DRY_RUN**: Essential for safety - preview changes before actual modification
- **CREATE_BACKUPS**: Highly recommended to keep as `true` for safety
- **MAX_DEPTH**: Controls recursion limit (100 = no practical limit for most systems)
- **SKIP_BINARY_FILES**: Prevents accidental corruption of binary files
- **MAX_FILE_SIZE_MB**: Prevents memory issues with huge files

**Example Modification:**

```bash
# To increase max file size from 100MB to 500MB
readonly DEFAULT_MAX_FILE_SIZE_MB=500

# To disable backups by default (NOT RECOMMENDED)
readonly DEFAULT_CREATE_BACKUPS=false

# To enable debug mode by default
readonly DEFAULT_DEBUG_MODE=true
```

### Search/Replace Parameters

These control how pattern matching and replacement behaves:

```bash
readonly DEFAULT_IGNORE_CASE=false              # -i: Case-insensitive search
readonly DEFAULT_MULTILINE_MATCH=false          # -m: Multiline regex mode
readonly DEFAULT_EXTENDED_REGEX=false           # -e: Extended regex syntax
readonly DEFAULT_WORD_BOUNDARY=false            # -w: Match whole words only
readonly DEFAULT_LINE_NUMBERS=false             # -l: Show line numbers
readonly DEFAULT_DOT_ALL=false                  # Dot matches newlines
readonly DEFAULT_GLOBAL_REPLACE=true            # Replace all occurrences
```

**Example Modifications:**

```bash
# For case-insensitive by default
readonly DEFAULT_IGNORE_CASE=true

# For word boundary matching
readonly DEFAULT_WORD_BOUNDARY=true

# To disable global replace (only replace first match)
readonly DEFAULT_GLOBAL_REPLACE=false
```

### Tool Configuration

Specifies which external tools to use and their default flags:

```bash
readonly FIND_TOOL="find"                      # File search utility
readonly SED_TOOL="sed"                         # Stream editor
readonly GREP_TOOL="grep"                       # Pattern search utility

readonly DEFAULT_FIND_FLAGS=""                 # Additional find flags
readonly DEFAULT_SED_FLAGS=""                  # Additional sed flags
readonly DEFAULT_GREP_FLAGS="-F"               # Default: Fixed string matching
```

**Example Modifications:**

```bash
# To use gsed (GNU sed) on macOS instead of BSD sed
readonly SED_TOOL="gsed"

# To add default find flags
readonly DEFAULT_FIND_FLAGS="-not -path '*/\\.*'"

# To enable perl regex in grep
readonly DEFAULT_GREP_FLAGS="-P"
```

### Color Scheme Customization

Control output colors for different message types:

```bash
readonly COLOR_INFO='\033[0;34m'        # Blue - informational messages
readonly COLOR_SUCCESS='\033[0;32m'     # Green - successful operations
readonly COLOR_WARNING='\033[0;33m'     # Yellow - warnings
readonly COLOR_ERROR='\033[0;31m'       # Red - errors
readonly COLOR_DEBUG='\033[0;36m'       # Cyan - debug output
readonly COLOR_HEADER='\033[0;35m'      # Magenta - section headers
readonly COLOR_RESET='\033[0m'          # Reset to default
```

**ANSI Color Codes Reference:**
- `\033[0;30m` - Black
- `\033[0;31m` - Red
- `\033[0;32m` - Green
- `\033[0;33m` - Yellow
- `\033[0;34m` - Blue
- `\033[0;35m` - Magenta
- `\033[0;36m` - Cyan
- `\033[0;37m` - White

**Example Modification:**

```bash
# Disable colors (for CI/CD environments)
readonly COLOR_INFO=''
readonly COLOR_SUCCESS=''
readonly COLOR_WARNING=''
readonly COLOR_ERROR=''
readonly COLOR_DEBUG=''
readonly COLOR_HEADER=''
```

### Exclusion Patterns

Define files and directories to automatically exclude from processing:

```bash
readonly DEFAULT_EXCLUDE_PATTERNS=".git .svn .hg .DS_Store *.bak *.backup"
readonly DEFAULT_EXCLUDE_DIRS="node_modules __pycache__ .cache .idea .vscode"
```

**Explanation:**

- **EXCLUDE_PATTERNS**: Space-separated file patterns (glob-style wildcards)
- **EXCLUDE_DIRS**: Space-separated directory names to skip entirely

**Example Modifications:**

```bash
# Add Terraform and Docker files
readonly DEFAULT_EXCLUDE_PATTERNS=".git .svn *.bak *.tfstate Dockerfile"

# Add build directories
readonly DEFAULT_EXCLUDE_DIRS="node_modules __pycache__ .cache dist build target"

# Minimal exclusions
readonly DEFAULT_EXCLUDE_PATTERNS=".git"
readonly DEFAULT_EXCLUDE_DIRS="node_modules"
```

### Binary Detection Settings

Controls how the script detects and handles binary files:

```bash
readonly DEFAULT_BINARY_DETECTION_METHOD="multi_layer"  # multi_layer, file_only, grep_only
readonly DEFAULT_BINARY_CHECK_SIZE=1024                  # Bytes to check
readonly DEFAULT_ALLOW_BINARY=false                      # Require -b flag
```

**Detection Methods:**

- **multi_layer**: Uses multiple techniques (grep, file command, byte checking)
- **file_only**: Relies only on `file` command MIME type checking
- **grep_only**: Uses only grep heuristics for detection

**Example Modification:**

```bash
# For faster processing (less accurate binary detection)
readonly DEFAULT_BINARY_DETECTION_METHOD="grep_only"

# Check more bytes for binary detection
readonly DEFAULT_BINARY_CHECK_SIZE=8192

# Allow binary processing without explicit flag (RISKY)
readonly DEFAULT_ALLOW_BINARY=true
```

### Rollback Settings

Control backup retention and rollback functionality:

```bash
readonly DEFAULT_ROLLBACK_ENABLED=true          # Enable rollback feature
readonly DEFAULT_MAX_BACKUPS=10                 # Keep last N backup sets
```

**Example Modifications:**

```bash
# Disable automatic rollback
readonly DEFAULT_ROLLBACK_ENABLED=false

# Keep 30 backup versions
readonly DEFAULT_MAX_BACKUPS=30
```

---

## Recommendations by Use Case

### Production Environment

```bash
readonly DEFAULT_DEBUG_MODE=false               # No debug noise
readonly DEFAULT_DRY_RUN=false                  # Actual changes OK
readonly DEFAULT_CREATE_BACKUPS=true            # ALWAYS backup
readonly DEFAULT_FORCE_BACKUP=true              # Force backups
readonly DEFAULT_PRESERVE_OWNERSHIP=true        # Keep permissions
readonly DEFAULT_SKIP_BINARY_FILES=true         # Safety first
readonly DEFAULT_MAX_FILE_SIZE_MB=100           # Reasonable limit
```

### Development Environment

```bash
readonly DEFAULT_DEBUG_MODE=true                # Debug info helpful
readonly DEFAULT_DRY_RUN=true                   # Preview by default
readonly DEFAULT_CREATE_BACKUPS=true            # Still backup
readonly DEFAULT_SKIP_HIDDEN_FILES=false        # Process dotfiles
readonly DEFAULT_SKIP_BINARY_FILES=true         # Still skip binary
```

### High-Volume Processing

```bash
readonly DEFAULT_SKIP_BINARY_FILES=true         # Safety
readonly DEFAULT_BINARY_DETECTION_METHOD="grep_only"  # Faster
readonly DEFAULT_MAX_FILE_SIZE_MB=500           # Allow larger files
readonly DEFAULT_SKIP_HIDDEN_FILES=true         # Skip hidden
readonly DEFAULT_EXCLUDE_DIRS=".git .cache .idea" # Skip common dirs
```