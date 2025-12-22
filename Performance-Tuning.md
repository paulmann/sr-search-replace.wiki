# Performance Tuning

## Optimization Tips

- Use `--skip-binary` to avoid processing binary files
- Enable parallel processing for large datasets
- Cache compiled regex patterns
- Limit file recursion depth
- Use `--dry-run` for testing

## Settings

```bash
export SR_MAX_WORKERS="4"
export SR_BUFFER_SIZE="8192"
export SR_TIMEOUT="300"
```

## Benchmarking

Use `--report json` to measure performance metrics and optimize accordingly.

[Tool Configuration](./Tool-Configuration)