# Architecture Overview

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

## Introduction

sr-search-replace is a professional-grade, modular, safety-first text replacement utility built with enterprise-level reliability. The architecture is designed around three core principles: **modularity**, **safety**, and **predictability**.

## Table of Contents

- [System Architecture Diagram](#system-architecture-diagram)
- [Core Components](#core-components)
- [Processing Pipeline](#processing-pipeline)
- [Function Hierarchy & Workflows](#function-hierarchy--workflows)
- [Data Flow](#data-flow)
- [Safety Features](#safety-features)
- [Performance Characteristics](#performance-characteristics)

## System Architecture Diagram

sr-search-replace operates as a layered system with clear separation of concerns:

```mermaid
graph TB
    subgraph "Entry Point"
        Main["main()"] 
    end
    
    Main --> Validate
    Main --> Parse
    
    subgraph "Initialization & Validation"
        Validate["validate_environment()"]
        Parse["parse_arguments()"]
        Init["init_session()"]
        Validate --> Init
        Parse --> FindFiles
    end
    
    subgraph "File Discovery"
        FindFiles["find_files_simple()"]
        FindFiles --> DiscoverFiles
        DiscoverFiles["File Discovery Engine"]
    end
    
    DiscoverFiles --> Process
    
    subgraph "Core Processing"
        Process["process_files()"]
        Process --> Replace
        Replace["perform_replace()"]
        Replace --> Backup
        Backup["create_backup()"]
    end
    
    Replace --> Count
    Replace --> IsBinary
    Replace --> Escape
    
    subgraph "Pattern Matching & Detection"
        Count["count_occurrences()"]
        IsBinary["is_binary_file()"]
        Escape["escape_regex() / escape_replacement()"]
    end
    
    Replace --> Track
    Backup --> Backup2
    
    subgraph "Session & Backup Management"
        Track["track_modified_file()"]
        Track --> SessionMeta
        SessionMeta["Session Metadata Manager"]
        Backup2["Backup File Management"]
    end
    
    SessionMeta --> Finalize
    
    subgraph "Output & Reporting"
        Finalize["finalize_session_metadata()"]
        Finalize --> Summary
        Summary["show_summary()"]
        Summary --> Log
        Log["Logging Functions"]
    end
    
    %% Универсальная цветовая схема - используем контрастные границы и заливку
    style Main fill:#00000010,stroke:#333,stroke-width:2px,stroke-dasharray: 5 5
    style Validate fill:#00000010,stroke:#666,stroke-width:1px
    style Parse fill:#00000010,stroke:#666,stroke-width:1px
    style Init fill:#00000010,stroke:#666,stroke-width:1px
    style FindFiles fill:#00000010,stroke:#444,stroke-width:1.5px
    style DiscoverFiles fill:#00000010,stroke:#444,stroke-width:1.5px
    style Process fill:#00000010,stroke:#0077cc,stroke-width:2px
    style Replace fill:#00000010,stroke:#0077cc,stroke-width:2px
    style Backup fill:#00000010,stroke:#0077cc,stroke-width:2px
    style Count fill:#00000010,stroke:#555,stroke-width:1px
    style IsBinary fill:#00000010,stroke:#555,stroke-width:1px
    style Escape fill:#00000010,stroke:#555,stroke-width:1px
    style Track fill:#00000010,stroke:#8800cc,stroke-width:1.5px
    style SessionMeta fill:#00000010,stroke:#8800cc,stroke-width:1.5px
    style Backup2 fill:#00000010,stroke:#8800cc,stroke-width:1.5px
    style Finalize fill:#00000010,stroke:#009944,stroke-width:1.5px
    style Summary fill:#00000010,stroke:#009944,stroke-width:2px
    style Log fill:#00000010,stroke:#009944,stroke-width:1.5px
    
    %% Стили для подграфов (рамки)
    classDef entryPoint stroke:#333,stroke-width:2px,stroke-dasharray: 5 5
    classDef initGroup stroke:#666,stroke-width:1px
    classDef fileDiscovery stroke:#444,stroke-width:1.5px
    classDef coreProcessing stroke:#0077cc,stroke-width:2px
    classDef patternMatching stroke:#555,stroke-width:1px
    classDef sessionBackup stroke:#8800cc,stroke-width:1.5px
    classDef outputReporting stroke:#009944,stroke-width:1.5px
    

```

## Core Components

### 1. Argument Parser & Validator (parse_arguments)
Handles predictable, option-first argument parsing with multi-pattern support:
- **Options parsing**: All options before positional arguments
- **Pattern detection**: File glob patterns, explicit file lists, or default
- **Environment override**: Supports SR_* environment variables
- **Validation**: Ensures valid combinations of flags and modes

### 2. File Discovery Engine (find_files_simple, process_files)
Intelligently locates and filters target files:
- **Pattern matching**: Glob patterns with recursive traversal
- **Exclusion filtering**: Directories, file patterns, hidden files
- **Size limits**: Configurable maximum file size (default 100MB)
- **Multiple modes**: Pattern mode or explicit file list mode

### 3. Binary Detection System (is_binary_file)
Multi-layer binary file detection for safety:
- **Layer 1**: Fast grep heuristic (`grep -I` pattern)
- **Layer 2**: File utility MIME type verification (if available)
- **Layer 3**: Fallback detection for grep-only systems
- **Configurability**: Three methods (multi_layer, file_only, grep_only)

### 4. Pattern Matching & Escaping (escape_regex, escape_replacement, count_occurrences)
Robust text matching with proper special character handling:
- **Regex escaping**: Safely escapes metacharacters
- **Replacement escaping**: Handles & and \\ in sed replacements
- **Occurrence counting**: Uses grep with configurable flags
- **Options**: Case-insensitive, word boundary, extended regex support

### 5. Text Replacement Engine (perform_replace)
Core replacement logic with multiple modes:
- **Modes**: In-place editing, copy output, backup-only
- **Tools**: Uses sed with customizable delimiters
- **Flags**: Global, ignore-case, extended regex, word boundary
- **Safety**: Respects dry-run, creates backups, tracks changes

### 6. Backup Manager (create_backup, update_backup_filelist)
Comprehensive file backup with metadata tracking:
- **Location**: Configurable backup directory (~/.sr-backups/ default)
- **Organization**: Session-based with timestamp prefixes
- **Metadata**: Stores session info, file lists, command history
- **Ownership**: Preserves file owner/group/permissions
- **Cleanup**: Automatic rotation with configurable max backups

### 7. Session Tracker (init_session, track_modified_file, finalize_session_metadata)
Session-based operation tracking for reliable rollback:
- **Session ID**: Unique timestamp-based identifier
- **File tracking**: Real-time list of modified files
- **Metadata storage**: Complete command and configuration snapshot
- **Rollback support**: Enables restore from any session

### 8. Rollback System (perform_rollback, cleanup_old_backups, list_backups)
Robust session and file restoration:
- **File list parsing**: Triple-fallback file reading methods
- **Verification**: Validates backup files before restoration
- **Restoration**: Preserves original ownership/permissions
- **Cleanup**: Manages backup directory rotation

## Processing Pipeline

```mermaid
sequenceDiagram
    participant User
    participant Main as main()
    participant Parser as parse_arguments()
    participant Finder as File Finder
    participant Processor as process_files()
    participant Replacer as perform_replace()
    participant Backup as Backup Mgr
    participant Session as Session Tracker
    participant Summary as Summary
    
    User->>Main: sr command with options
    Main->>Parser: Parse arguments
    Parser->>Main: Validated args
    Main->>Finder: Find matching files
    Finder->>Main: File list
    Main->>Processor: Process files
    loop For each file
        Processor->>Processor: Validate file
        Processor->>Replacer: Perform replacement
        Replacer->>Backup: Create backup
        Backup->>Session: Track file
        Replacer->>Processor: Success/Failure
    end
    Processor->>Summary: Compilation stats
    Summary->>User: Show results
    Session->>Backup: Finalize metadata
```

## Function Hierarchy & Workflows

### Complete Function Call Graph

```mermaid
graph TD
    subgraph "Main Entry"
        A["main()"]
    end
    subgraph "Initialization Layer"
        B["validate_environment()"]
        C["parse_arguments()"]
        D["init_session()"]
        E["generate_session_id()"]
    end
    subgraph "File Discovery Layer"
        F["find_files_simple()"]
        G["should_exclude_file()"]
        H["should_exclude_dir()"]
    end
    subgraph "Processing Layer"
        I["process_files()"]
        J["perform_replace()"]
        K["count_occurrences()"]
        L["is_binary_file()"]
    end
    subgraph "Utility Functions"
        M["escape_regex()"]
        N["escape_replacement()"]
        O["get_absolute_path()"]
        P["check_directory()"]
    end
    subgraph "Backup & Session Management"
        Q["create_backup()"]
        R["track_modified_file()"]
        S["update_backup_filelist()"]
        T["save_initial_session_metadata()"]
        U["finalize_session_metadata()"]
    end
    subgraph "Rollback & Recovery"
        V["perform_rollback()"]
        W["list_backups()"]
        X["cleanup_old_backups()"]
    end
    subgraph "Logging & Output"
        Y["log_info(), log_error(), log_debug()"]
        Z["show_summary()"]
        AA["show_usage(), show_help(), show_version()"]
    end
    
    A --> B
    A --> C
    A --> I
    A --> Z
    B --> P
    C --> E
    C --> F
    F --> G
    F --> H
    I --> J
    I --> K
    I --> L
    I --> Z
    J --> Q
    J --> M
    J --> N
    J --> K
    J --> L
    J --> R
    Q --> R
    R --> S
    Q --> T
    I --> U
    U --> S
    V --> W
    V --> X
    J --> Y
    I --> Y
    Z --> Y
    
    style A fill:#ff9999
    style B fill:#ffcc99
    style C fill:#ffcc99
    style I fill:#99ff99
    style J fill:#99ff99
    style Q fill:#99ccff
    style V fill:#ffccff
    style Z fill:#ccffff
```

### perform_replace() Detailed Workflow

```mermaid
flowchart TD
    A["perform_replace()"] --> B{"File Found?"}
    B -->|No| C["Return Error"]
    B -->|Yes| D["Read File"]
    D --> E{"Is Binary?"}
    E -->|Yes| C
    E -->|No| F["Create Backup"]
    F --> G{"Dry Run?"}
    G -->|Yes| H["Show Changes"]
    H --> C
    G -->|No| I["Count Occurrences"]
    I --> J{"Match Found?"}
    J -->|No| K["Return No Match"]
    J -->|Yes| L["Perform Replacement"]
    L --> M{"Replacement Success?"}
    M -->|No| N["Report Error"]
    M -->|Yes| O["Track File"]
    O --> P["Update Metadata"]
    P --> Q["Return Success"]
```

## Data Flow

The complete data flow through the system:

1. **Input**: Command-line arguments from user
2. **Parsing**: Arguments parsed into configuration variables
3. **File Discovery**: Pattern/list expanded to concrete file list
4. **Validation**: Each file checked for accessibility, type, size
5. **Backup**: Original file copied to backup directory
6. **Replacement**: sed processes file with proper escaping
7. **Tracking**: File name added to session tracking list
8. **Output**: Statistics computed and displayed
9. **Finalization**: Session metadata saved with file list

## Safety Features

- **Binary Detection**: Multi-layer system prevents accidental binary corruption
- **Backup Creation**: Automatic backups before any modification
- **Dry-Run Mode**: Preview changes without writing
- **Session Tracking**: Complete rollback capability via session metadata
- **Atomic Operations**: sed -i with proper error handling
- **Ownership Preservation**: chmod/chown maintains original permissions
- **Exclusive Patterns**: Excludes backup directories to prevent double-processing
- **File Validation**: Size, permission, and type checks before processing

## Performance Characteristics

- **Time**: O(n*m) where n=file count, m=pattern complexity
- **Space**: O(k) constant for file processing (streaming)
- **Throughput**: Typical 10-50+ files/second depending on file size
- **Backup**: Linear time with file count (parallel-capable future enhancement)

## See Also

- [Basic Examples](Basic-Examples) - Usage examples
- [Backup & Rollback](Backup-&-Rollback) - Backup system details
- [Command Reference](Command-Reference) - All command-line options