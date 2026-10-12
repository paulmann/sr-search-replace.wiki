# 🔎 Regular Expressions

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

Guide to using regular expressions with **sr** for advanced search and replace operations.

## Enabling Extended Regex

Use the `-E` or `--extended-regex` flag to enable extended regular expressions (ERE):

```bash
sr -E "*.txt" "pattern(group)" "replacement"
```

Without `-E`, **sr** uses fixed string matching by default (via grep `-F` flag).

## Basic Regex Syntax

| Pattern | Meaning | Example |
|---------|---------|----------|
| `.` | Any single character | `a.c` matches `abc`, `a1c` |
| `*` | Zero or more of previous | `ab*c` matches `ac`, `abc`, `abbc` |
| `+` | One or more of previous | `ab+c` matches `abc`, `abbc` but not `ac` |
| `?` | Zero or one of previous | `ab?c` matches `ac` or `abc` |
| `^` | Start of line | `^Hello` matches lines starting with Hello |
| `$` | End of line | `world$` matches lines ending with world |
| `\b` | Word boundary | `\bcat\b` matches `cat` but not `catalog` |
| `[abc]` | Character class | `[aeiou]` matches any vowel |
| `[^abc]` | Negated class | `[^0-9]` matches non-digit |
| `(abc)` | Group | `(foo)+` matches `foo`, `foofoo` |
| `a\|b` | Alternation | `cat\|dog` matches `cat` or `dog` |

## Common Regex Examples

### Case-Insensitive Matching

```bash
# Use -i flag for case-insensitive (no regex needed)
sr -i "*.txt" "hello" "world"

# Or combine with -E for regex
sr -i -E "*.js" "function\s+oldName" "function newName"
```

### Word Boundary Matching

```bash
# Use -w flag for whole-word matching
sr -w "*.txt" "cat" "dog"
# Matches 'cat' but not 'catalog' or 'scat'

# Or use \b in extended regex
sr -E "*.txt" "\bcat\b" "dog"
```

### Capture Groups and Backreferences

```bash
# Capture and reuse groups
sr -E "*.js" "(var|let) ([a-zA-Z]+)" "const \2"

# Swap two words
sr -E "*.txt" "(foo) (bar)" "\2 \1"

# Update version numbers
sr -E "*.md" "v([0-9]+)\.([0-9]+)\.([0-9]+)" "v\1.\2.$(($3+1))"
```

### Email and URL Patterns

```bash
# Redact email addresses
sr -E "*.log" "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}" "[EMAIL_REDACTED]"

# Update HTTP to HTTPS
sr -E "*.html" "http://([a-zA-Z0-9.-]+)" "https://\1"

# Redact IP addresses
sr -E "*.log" "([0-9]{1,3}\.){3}[0-9]{1,3}" "[IP_REDACTED]"
```

### Number Patterns

```bash
# Match any 4-digit year
sr -E "*.txt" "\b(19|20)[0-9]{2}\b" "YEAR"

# Match US phone numbers
sr -E "*.txt" "\b[0-9]{3}-[0-9]{3}-[0-9]{4}\b" "[PHONE_REDACTED]"
```

### Code Refactoring with Regex

```bash
# Update function signatures
sr -E "*.js" "function ([a-zA-Z]+)\(" "const \1 = ("

# Convert require to import
sr -E "*.js" "const ([a-zA-Z]+) = require\('([^']+)'\)" "import \1 from '\2'"

# Add semicolons at end of lines
sr -E "*.js" "^(.+[^;{},])$" "\1;"
```

## Multi-line Mode

```bash
# Enable multi-line matching with -m flag
sr -m "*.txt" "line1\nline2" "merged line"
```

## Regex with Tool Options

```bash
# Pass regex flags directly to sed
sr --sed-opts="-E" "*.txt" "pattern" "replacement"

# Combined approach with multiple expressions
sr --sed-opts="-E -e 's/foo/bar/g' -e 's/baz/qux/g'" "*.txt" "dummy" "dummy"
```

## Important Notes

- By default, **sr** uses **fixed string** matching (not regex) for safety
- Use `-E` to enable Extended Regular Expressions
- Special characters in fixed string mode are treated literally
- Backslash escaping may differ between GNU and BSD sed
- Always use `--dry-run` first when working with complex regex patterns

## Related Topics

- [Pattern Matching](https://github.com/paulmann/sr-search-replace/wiki/Pattern-Matching) - File glob patterns
- [Command Reference](https://github.com/paulmann/sr-search-replace/wiki/Command-Reference) - Complete option listing
- [Basic Examples](https://github.com/paulmann/sr-search-replace/wiki/Basic-Examples) - Practical examples