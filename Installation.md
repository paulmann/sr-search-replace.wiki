# 📥 Installation Guide

This page is a redirect to the full **[Installation Guide](https://github.com/paulmann/sr-search-replace/wiki/Installation-Guide)**.

---

Please visit the **[Installation Guide](https://github.com/paulmann/sr-search-replace/wiki/Installation-Guide)** for complete installation instructions including:

- Prerequisites and system requirements
- Installation methods (curl, git clone, package manager, Docker)
- Platform-specific instructions (Linux, macOS, BSD)
- Verification and testing
- Upgrade instructions
- Common installation issues and solutions

## Quick Install

```bash
# Download the latest version
curl -L https://raw.githubusercontent.com/paulmann/sr-search-replace/main/sr.sh -o sr

# Make it executable
chmod +x sr

# Test the installation
./sr --version

# Install globally (optional)
sudo cp sr /usr/local/bin/
```

## Install via npm

You can also install `sr-search-replace` globally via npm:

```bash
npm install -g sr-search-replace
```

Verify installation:

```bash
sr --version
sr --help
```

Run without global installation:

```bash
npx sr-search-replace --version
```

### Notes

- This package provides the `sr` command.
- A POSIX-compatible environment is still required because the tool depends on standard shell utilities such as `bash`, `find`, `sed`, and `grep`.
- For full system requirements and platform-specific dependency setup, see the [Installation Guide](https://github.com/paulmann/sr-search-replace/wiki/Installation-Guide).

See the full **[Installation Guide](https://github.com/paulmann/sr-search-replace/wiki/Installation-Guide)** for more details.