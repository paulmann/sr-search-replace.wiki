# Support Channels

> **Historical page (sr 6.x).** It documents the Bash implementation, which
> sr 7 replaced with a Python rewrite and a different command line. Nothing
> below applies to 7.x; the page is kept for reference. Current
> documentation: [Home](Home), [Installation](Installation),
> [Quick-Start](Quick-Start) and `sr help` (27 topics). The text below is
> unchanged.

Multiple ways to get help, report issues, and stay updated with sr-search-replace.

## Table of Contents

- [GitHub Issues](#github-issues)
- [Email Support](#email-support)
- [Website & Documentation](#website--documentation)
- [Response Time](#response-time)
- [Community Resources](#community-resources)

---

## GitHub Issues

**Best for:** Bug reports, feature requests, and technical discussions

### Report Bugs

Found a problem? Please create an issue on GitHub:

👉 **[GitHub Issues - sr-search-replace](https://github.com/paulmann/sr-search-replace/issues)**

**When reporting a bug, please include:**
- Steps to reproduce the issue
- Expected behavior
- Actual behavior
- Your operating system and shell (bash version)
- Command output (with `-d` flag for debug info)
- Any error messages or logs

**Example issue title:**
```
Error: Backup creation fails on macOS with special characters in path
```

### Request Features

Have an idea for improvement? Open a feature request issue:

👉 **[GitHub Issues - Feature Requests](https://github.com/paulmann/sr-search-replace/issues/new?labels=enhancement)**

Include:
- Clear description of the feature
- Use cases and benefits
- Suggested implementation (if you have one)
- Examples of expected behavior

### Discussions

For general questions and discussions:

👉 **[GitHub Discussions](https://github.com/paulmann/sr-search-replace/discussions)**

---

## Email Support

**Best for:** Direct support, custom consulting, and business inquiries

### Direct Email

For direct support, bug reports, or general inquiries:

📧 **[sr@deynekin.com](mailto:sr@deynekin.com)**

**Email support options:**
- Bug reports and technical issues
- Custom implementation questions
- Integration assistance
- Security concerns (use GPG if available)
- Commercial licensing inquiries

**Please include in your email:**
- Your name and organization (if applicable)
- Clear description of your issue or question
- Environment details (OS, shell version, script version)
- Relevant command examples and output
- Steps already taken to resolve the issue

**Typical response time:** Within 24-48 hours during business days

---

## Website & Documentation

**Best for:** General information, technical documentation, and project overview

### Main Website

Visit the official website for more information about sr-search-replace and related projects:

🌐 **[deynekin.com](https://deynekin.com)**

**Website includes:**
- Project overview and features
- Use case scenarios
- Installation instructions
- Additional tools and resources
- Contact information and social media

### Documentation

Comprehensive documentation is available on this Wiki:

📖 **Available Guides:**
- [Quick Start Tutorial](Quick-Start-Tutorial) - Get started in 5 minutes
- [Installation Guide](Installation-Guide) - Installation for different systems
- [Command Reference](Command-Reference) - All available commands and options
- [Basic Examples](Basic-Examples) - Common usage scenarios
- [Architecture Overview](Architecture-Overview) - Technical architecture
- [Tool Configuration](Tool-Configuration) - Configuration and customization
- [Backup & Rollback](Backup-&-Rollback) - Backup and recovery procedures
- [Performance Tuning](Performance-Tuning) - Optimization tips

---

## Response Time

### Issue Resolution Timeline

| Type | Response Time | Notes |
|------|---------------|-------|
| **Critical Bugs** | 24 hours | Security issues, data loss risks |
| **Regular Bugs** | 48-72 hours | Normal bugs, workarounds available |
| **Feature Requests** | 1-2 weeks | Will be reviewed and discussed |
| **Email Inquiries** | 24-48 hours | Business days only |
| **Documentation** | 1-2 weeks | Wiki updates and improvements |

### Business Hours

- **Timezone:** UTC+3 (Moscow Time)
- **Business Days:** Monday - Friday
- **Support Days:** Monday - Friday

---

## Community Resources

### GitHub Repository

View the source code, contribute, or track development:

👨‍💻 **[paulmann/sr-search-replace](https://github.com/paulmann/sr-search-replace)**

**Repository includes:**
- Source code (sr.sh)
- Test suite
- Installation scripts
- Contributing guidelines
- License information

### Documentation Wiki

You're currently viewing the comprehensive wiki with guides and documentation:

📚 **[sr-search-replace Wiki](https://github.com/paulmann/sr-search-replace/wiki)**

### Reporting Security Issues

⚠️ **For security vulnerabilities:**

Please do NOT create a public GitHub issue for security problems. Instead, email:

📧 **[sr@deynekin.com](mailto:sr@deynekin.com)** with subject: **[SECURITY]**

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if you have one)

We will:
- Acknowledge receipt within 24 hours
- Investigate immediately
- Provide a fix or workaround
- Credit you in the release notes (if desired)

---

## Getting Help

### Quick Help Checklist

Before reaching out, please:

- [ ] Check the [Quick Start Tutorial](Quick-Start-Tutorial)
- [ ] Review the [Command Reference](Command-Reference)
- [ ] Check the [FAQ](FAQ) section (if available)
- [ ] Search existing [GitHub Issues](https://github.com/paulmann/sr-search-replace/issues)
- [ ] Try running with `-d` (debug flag) to see detailed output
- [ ] Check the error messages in the [Troubleshooting](Troubleshooting) section

### Effective Support Request

**Do this:**
```bash
# Include full command and output
sr -d "pattern" "replacement" --dry-run ./path/to/files

# Copy error messages verbatim
# Describe what you expected
# Describe what actually happened
# Include your OS and shell version
```

**Avoid:**
```bash
# Don't provide vague descriptions
# "It doesn't work" - not helpful!
# "Can you fix this?" - fix what?

# Don't assume we know your setup
# Include all relevant context
```

---

## Contact Summary

| Channel | Best For | Link |
|---------|----------|------|
| **GitHub Issues** | Bugs, Features | [github.com/paulmann/sr-search-replace/issues](https://github.com/paulmann/sr-search-replace/issues) |
| **GitHub Discussions** | Questions, Ideas | [github.com/paulmann/sr-search-replace/discussions](https://github.com/paulmann/sr-search-replace/discussions) |
| **Email** | Direct Support | [sr@deynekin.com](mailto:sr@deynekin.com) |
| **Website** | Information | [deynekin.com](https://deynekin.com) |
| **Wiki** | Documentation | [github.com/paulmann/sr-search-replace/wiki](https://github.com/paulmann/sr-search-replace/wiki) |
| **Security Issues** | Vulnerabilities | [sr@deynekin.com](mailto:sr@deynekin.com) (with [SECURITY] tag) |

---

## FAQ

**Q: How long does it take to get a response?**
A: Typically 24-48 hours for emails, 48-72 hours for GitHub issues. Critical security issues get priority.

**Q: Should I email or create a GitHub issue?**
A: Use GitHub Issues for public bugs/features. Use email for private matters, security issues, or commercial inquiries.

**Q: What if my issue isn't resolved?**
A: We'll keep working on it. Complex issues may take longer. Feel free to follow up.

**Q: Can I contribute to the project?**
A: Yes! See the [Contributing Guidelines](https://github.com/paulmann/sr-search-replace/blob/main/CONTRIBUTING.md) on GitHub.

**Q: Is there a commercial support option?**
A: Yes, contact [sr@deynekin.com](mailto:sr@deynekin.com) for commercial support inquiries.

---

## Quick Links

- 🏠 [Main Website](https://deynekin.com)
- 📧 [Email: sr@deynekin.com](mailto:sr@deynekin.com)
- 🐛 [Report a Bug](https://github.com/paulmann/sr-search-replace/issues/new?labels=bug)
- 💡 [Request a Feature](https://github.com/paulmann/sr-search-replace/issues/new?labels=enhancement)
- 📖 [Back to Wiki Home](Home)
- ⚙️ [View Repository](https://github.com/paulmann/sr-search-replace)