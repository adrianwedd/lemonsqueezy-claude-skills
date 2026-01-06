# Contributing to Lemon Squeezy Claude Skills

Thank you for considering contributing to this project! This document provides guidelines and instructions for contributing.

---

## 🎯 Ways to Contribute

- **Report bugs** - Found an issue? Let us know!
- **Suggest new skills** - Have an idea for a useful Lemon Squeezy automation?
- **Improve documentation** - Help make the docs clearer and more comprehensive
- **Share usage examples** - Show how you're using these skills in production
- **Code improvements** - Bug fixes, optimizations, or new features

---

## 🐛 Reporting Bugs

When reporting bugs, please include:

1. **Skill name** - Which skill is affected?
2. **Expected behavior** - What should happen?
3. **Actual behavior** - What actually happens?
4. **Steps to reproduce** - How can we recreate the issue?
5. **Environment details**:
   - Claude Code version
   - Lemon Squeezy API mode (TEST or PROD)
   - Operating system
6. **Error messages** - Full error text (redact API keys!)
7. **API response** - If relevant, include (sanitized) API response

**Example:**
```markdown
**Skill:** /customer-lookup
**Expected:** Find customer by email
**Actual:** Returns "Customer not found" for valid email
**Steps to reproduce:**
1. Run /customer-lookup with customer@example.com
2. Error appears even though customer exists

**Environment:**
- Claude Code CLI v1.2.3
- Lemon Squeezy TEST mode
- macOS 14.2

**Error message:**
Customer not found: customer@example.com

**API Response:**
{"data": [], "meta": {"page": {"currentPage": 1, "total": 0}}}
```

---

## 💡 Suggesting New Skills

Before suggesting a new skill, check:
- Is it possible with the [Lemon Squeezy API](https://docs.lemonsqueezy.com/api)?
- Does it solve a real workflow problem?
- Would it be useful to multiple users?

**New skill proposal template:**
```markdown
**Skill name:** /skill-name
**Purpose:** One-sentence description
**Use case:** When would someone use this?
**API endpoints needed:** Which Lemon Squeezy endpoints?
**Time saved:** Estimate time savings vs manual process
**Example interaction:**
User: "Example command"
Claude: [Expected output]
```

**Priority skill ideas (help wanted!):**
- `/order-lookup` - Fast order search by number
- `/webhook-test` - Verify webhook integration
- `/customer-export` - Build email list (CSV)
- `/license-key-tool` - Manage premium content access
- `/subscription-manager` - Handle recurring billing

---

## 📝 Documentation Improvements

Documentation improvements are always welcome! Common areas:

- **Clarity** - Simplify complex explanations
- **Examples** - Add real-world usage scenarios
- **Troubleshooting** - Document common issues and fixes
- **API changes** - Update for new Lemon Squeezy features
- **Screenshots** - Visual guides for setup steps

**Documentation style guidelines:**
- Use clear, concise language
- Include code examples with comments
- Add warnings for security/data risks
- Test all commands before documenting
- Use emoji sparingly (only for section headers)

---

## 🔧 Code Contributions

### Skill Structure

All skills must follow this structure:

```
skills/
└── skill-name/
    └── skill.md
```

**skill.md format:**
```markdown
---
name: skill-name
description: One-sentence description (< 100 chars)
triggers:
  - "keyword phrase 1"
  - "keyword phrase 2"
  - "keyword phrase 3"
invoker: user|assistant
---

# Skill Name

## Purpose
[What this skill does]

## When to Use This Skill
[Trigger scenarios]

## Required Environment Variables
[List required .dev.vars]

## API Endpoints Used
[Which Lemon Squeezy endpoints]

## Implementation Guide
[Step-by-step execution logic]

## Example Interactions
[Real usage examples]

## Error Handling
[Common errors and solutions]

## Testing Checklist
[How to verify it works]
```

### Coding Standards

- **Security first** - Never log API keys or customer data
- **Error handling** - Catch and explain all API errors
- **User feedback** - Provide clear success/failure messages
- **API efficiency** - Minimize unnecessary API calls
- **Rate limiting** - Respect 60 requests/minute limit
- **Testing** - Test in both TEST and PROD modes
- **Documentation** - Update docs with code changes

### Testing Your Changes

Before submitting:

1. **Test in TEST mode:**
   ```bash
   # Use TEST API key in .dev.vars
   LEMON_SQUEEZY_API_KEY=test_key_here
   ```

2. **Test error cases:**
   - Invalid order numbers
   - Non-existent customers
   - Network failures
   - API rate limiting

3. **Verify output format:**
   - Clear, readable output
   - No sensitive data exposed
   - Helpful error messages

4. **Check documentation:**
   - README updated if needed
   - GETTING-STARTED accurate
   - Examples reflect changes

---

## 📤 Pull Request Process

1. **Fork the repository**
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-skill-name
   ```

3. **Make your changes:**
   - Write the skill code
   - Add documentation
   - Create examples
   - Update relevant guides

4. **Test thoroughly:**
   - Test in TEST mode
   - Verify error handling
   - Check documentation accuracy

5. **Commit with clear messages:**
   ```bash
   git commit -m "Add /order-lookup skill

   - Implements fast order search by number or email
   - Includes order status, customer info, product details
   - Handles edge cases (refunded, pending orders)
   - Updates GETTING-STARTED with new skill triggers"
   ```

6. **Push to your fork:**
   ```bash
   git push origin feature/your-skill-name
   ```

7. **Open a Pull Request:**
   - Clear title describing the change
   - Description explaining why and how
   - Link to related issues
   - Screenshots if UI changes

**Pull request template:**
```markdown
## Description
[What does this PR do?]

## Motivation
[Why is this change needed?]

## Changes
- [ ] New skill: /skill-name
- [ ] Documentation updates
- [ ] Bug fix in existing skill
- [ ] Performance improvement
- [ ] Other: [describe]

## Testing
- [x] Tested in TEST mode
- [ ] Tested in PROD mode (if applicable)
- [x] Error cases verified
- [x] Documentation updated

## Screenshots
[If applicable]

## Breaking Changes
[List any breaking changes or "None"]

## Related Issues
Closes #123
```

---

## 🔐 Security Guidelines

**NEVER commit:**
- API keys or secrets
- Customer email addresses
- Order numbers or transaction IDs
- Any personally identifiable information (PII)

**Always:**
- Use `.dev.vars` for local credentials
- Use environment variables in production
- Sanitize examples (use "customer@example.com", not real emails)
- Add `.dev.vars` to `.gitignore`
- Use placeholder values in documentation

**If you accidentally commit secrets:**
1. **Rotate the key immediately** in Lemon Squeezy dashboard
2. **Notify maintainers** via private message (not GitHub issue)
3. **Update .gitignore** to prevent future accidents

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## 🙏 Recognition

Contributors will be:
- Listed in README.md acknowledgments
- Credited in release notes
- Thanked in project documentation

---

## 💬 Questions?

- **Documentation:** Read [GETTING-STARTED.md](GETTING-STARTED.md) and [docs/COMPLETE-GUIDE.md](docs/COMPLETE-GUIDE.md)
- **Issues:** [GitHub Issues](https://github.com/adrianwedd/lemonsqueezy-claude-skills/issues)
- **Discussions:** [GitHub Discussions](https://github.com/adrianwedd/lemonsqueezy-claude-skills/discussions)

---

**Thank you for contributing!** 🎉
