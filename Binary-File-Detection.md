# Binary File Detection

Automatically detect and skip binary files to prevent corruption.

## Overview

Multi-layer detection prevents accidental modification of binary files like images, archives, executables.

## Enable Binary Detection

```bash
sr --find "pattern" --replace "text" --skip-binary --recursive .
```

## Detection Methods

- Null byte scanning
- Magic number analysis
- Character encoding detection
- Statistical analysis

## Configuration

```bash
export SR_BINARY_THRESHOLD="0.3"
export SR_SKIP_BINARY="true"
```

## Supported Formats

Automatically detected:
- Images: PNG, JPG, GIF, BMP
- Archives: ZIP, TAR, GZ, RAR
- Executables: ELF, PE, Mach-O
- Documents: PDF, Office

## Override Detection

```bash
sr --find "text" --replace "new" --force-text file.bin
```

## See Also
- [Architecture Overview](./Architecture-Overview)