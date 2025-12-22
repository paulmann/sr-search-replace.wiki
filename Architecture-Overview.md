# Architecture Overview

## System Design

sr-search-replace is built with a modular, safety-first architecture:

```
┌─────────────────────────────────────────┐
│      Command Line Interface (CLI)       │
├─────────────────────────────────────────┤
│      Parser & Validator Module          │
├─────────────────────────────────────────┤
│  ┌──────────────┬──────────────────┐   │
│  │ Session Mgmt │ Backup Manager   │   │
│  └──────────────┴──────────────────┘   │
├─────────────────────────────────────────┤
│  ┌──────────────┬──────────────────┐   │
│  │ Pattern Eng. │ Binary Detector   │   │
│  └──────────────┴──────────────────┘   │
├─────────────────────────────────────────┤
│    File Processing & I/O Layer          │
├─────────────────────────────────────────┤
│   Filesystem & Configuration Storage    │
└─────────────────────────────────────────┘
```

## Core Components

### 1. Session Management System
- Tracks all replacements with unique session IDs
- Maintains complete audit trail
- Enables rollback functionality
- Stores metadata and timestamps

### 2. Backup Manager
- Automatic backup creation before modifications
- Versioned backup storage
- Efficient compression and deduplication
- Configurable retention policies

### 3. Pattern Engine
- Supports literal string matching
- Regular expression processing
- Case-sensitive and case-insensitive modes
- Capture group support

### 4. Binary Detection System
- Multi-layer detection algorithm
- Prevents accidental binary file corruption
- Configurable detection thresholds
- Performance optimized

### 5. File Processing Pipeline
- Parallel file processing capability
- Memory-efficient streaming for large files
- Atomic write operations
- Permission preservation

## Data Flow

1. **Input** → Pattern validation and compilation
2. **Discovery** → Recursive file enumeration
3. **Analysis** → Binary detection and filtering
4. **Processing** → Parallel pattern matching and replacement
5. **Verification** → Output validation
6. **Storage** → Atomic file writes with backups
7. **Tracking** → Session logging and audit trail

## Safety Features

- **Preview Mode** - Safe examination before applying
- **Dry-Run** - Execute without filesystem modifications
- **Session Rollback** - Revert unwanted changes
- **Atomic Operations** - All-or-nothing file writes
- **Permission Preservation** - Maintains original file attributes

## Performance Characteristics

- Time: O(n*m) where n=file count, m=pattern complexity
- Space: O(c) constant memory for file processing
- Parallelization: Multi-core support for large datasets
- Caching: Compiled pattern reuse

## See Also
- [Session System](./Session-System)
- [Backup & Rollback](./Backup-&-Rollback)
- [Binary File Detection](./Binary-File-Detection)