# Contributing to AVD Training Wiki

Thank you for your interest in contributing! This repository thrives on community input.

---
# How to Contribute

**Content:**
- Add new resources (training, blogs, tools)
- Update outdated information
- Fix broken links
- Share code samples or scripts

**Issues:**
- Report broken links
- Suggest new topics
- Report errors

---
# Quick Contributions

**Small changes** (typos, links):
1. Click "Edit" on any wiki page
2. Make your changes
3. Add commit message
4. Submit

**Larger contributions:**
1. Fork the repository
2. Create a branch
3. Make edits
4. Submit pull request

---
# Guidelines

**Quality:**
- Ensure accuracy
- Test links before submitting
- Use official Microsoft docs when possible

**Style:**
- Clear, concise language
- Keep paragraphs short
- Use `---` followed by `#` for sections
- Update "Last Updated" dates

**Include:**
- Official Microsoft Learn paths
- Established community resources
- Well-maintained tools
- Tested solutions

**Avoid:**
- Commercial products (unless widely used)
- Untested solutions
- Duplicate content

---
# Pull Request Process

```bash
# Fork and clone
git clone https://github.com/YOUR-USERNAME/AVDTraining.wiki.git
cd AVDTraining.wiki
git checkout -b feature/your-change

# Make changes, then commit
git add .
git commit -m "Add: Brief description"
git push origin feature/your-change
```

**Commit messages:**
- Start with verb: Add, Update, Fix, Remove
- Be specific
- Examples:
  - "Add: New troubleshooting scenario"
  - "Update: AZ-140 certification links"
  - "Fix: Broken community blog links"

---
# Adding Resources

**Training courses:**
```markdown
|[Course Title](URL)|Level|Description|
|--|--|--|
|[New Course](https://link)|Beginner|Brief description|
```

**GitHub repos:**
```markdown
- **[Repo Name](URL)** - What it does
```

**Blogs:**
```markdown
- **[Author's Blog](URL)** - Focus area
```

---
# Reporting Issues

**Template:**
```markdown
**Type:** [Broken Link / Outdated / Suggestion]
**Location:** [Page and section]
**Description:** [Details]
**Proposed Solution:** [If applicable]
```

---
# Code of Conduct

- Use welcoming, inclusive language
- Be respectful of different viewpoints
- Accept constructive criticism gracefully
- Focus on what's best for the community

---
# Questions?

- Open a discussion on GitHub
- Create an issue with "question" label
- Ask in [AVD Tech Community](https://techcommunity.microsoft.com/category/azurevirtualdesktop)

---

**Thank you for contributing!** 🚀
- Open-source tools with active maintenance
- Verified troubleshooting solutions
- Real-world tested configurations
- Current best practices and recommendations

❌ **Avoid:**
- Commercial products or services (unless widely recognized)
- Untested or experimental solutions
- Personal opinions without factual backing
- Duplicate content already covered elsewhere in the wiki
- Self-promotion without substantial value
- Copyrighted content without permission

---

## 📝 Pull Request Process

### 1. Fork and Branch
```bash
# Fork the repository on GitHub, then:
git clone https://github.com/YOUR-USERNAME/AVDTraining.wiki.git
cd AVDTraining.wiki
git checkout -b feature/your-contribution-name
```

### 2. Make Your Changes
- Edit the relevant `.md` files
- Follow the existing format and style
- Update the "Last Updated" date at the top of modified pages
- Test all links to ensure they work

### 3. Commit Your Changes
```bash
git add .
git commit -m "Add: Brief description of your changes"
```

**Commit Message Guidelines:**
- Use clear, descriptive messages
- Start with a verb (Add, Update, Fix, Remove)
- Examples:
  - "Add: New troubleshooting scenario for FSLogix"
  - "Update: AZ-140 certification links"
  - "Fix: Broken links in Community Resources"

### 4. Push and Create Pull Request
```bash
git push origin feature/your-contribution-name
```

Then create a Pull Request on GitHub with:
- **Title:** Clear, concise description
- **Description:** What you changed and why
- **Related Issues:** Reference any relevant issue numbers

### 5. Review Process
- Maintainers will review your PR
- You may be asked to make changes
- Once approved, your contribution will be merged!

---

## 🔍 Types of Contributions

### Adding New Resources

**When adding training courses:**
```markdown
|[Course Title](URL)|Level|Description|
|--|--|--|
|[New Course Name](https://link)|Beginner/Intermediate/Advanced|Brief description|
```

**When adding GitHub repos:**
```markdown
- **[Repository Name](GitHub-URL)** - Brief description of what it does
  - Main features or use cases
```

**When adding community blogs:**
```markdown
- **[Author's Blog](URL)** - Focus area (e.g., AVD automation, security)
```

### Updating Existing Content

1. Find outdated information
2. Research the current accurate information
3. Update the content
4. Add a note in the PR about what changed
5. Update the "Last Updated" date

### Creating New Pages

**Before creating a new page:**
1. Check if the topic is already covered
2. Ensure it fits the wiki's scope (AVD training and resources)
3. Create an issue first to discuss with maintainers
4. Follow the existing page structure:

```markdown
# Page Title

**Last Updated:** Month Year

Brief introduction explaining the purpose of this page.

---

## Section 1

Content...

---

## Section 2

Content...

---

**Related Resources:** Links to other wiki pages or external resources
```

---

## 🐛 Reporting Issues

### Issue Template

When reporting issues, please include:

**For broken links:**
- Page name where the link appears
- The broken URL
- Suggested replacement (if known)

**For outdated content:**
- Section reference
- What's outdated
- Current/correct information
- Source for the update

**For new resource suggestions:**
- Resource name and URL
- Why it's valuable
- Where it should be added

### Creating an Issue

```markdown
**Issue Type:** [Broken Link / Outdated Content / Suggestion / Other]

**Location:** [Page name or section]

**Description:**
[Detailed description of the issue or suggestion]

**Proposed Solution:** (if applicable)
[Your suggested fix or addition]

**Additional Context:**
[Any other relevant information]
```

---

## ✅ Checklist for Contributors

Before submitting your contribution:

- [ ] Content is accurate and up-to-date
- [ ] Links are tested and working
- [ ] Markdown formatting is correct
- [ ] "Last Updated" date is current on modified pages
- [ ] Follows existing style and structure
- [ ] Commit messages are clear and descriptive
- [ ] No spelling or grammar errors
- [ ] References official sources where appropriate
- [ ] Adds value to the existing content

---

## 🏆 Recognition

Contributors will be:
- Listed in the [What's New](7.-Whats-New.md) page
- Acknowledged in the [Home](Home.md) page
- Credited in commit history
- Building a reputation in the AVD community!

Significant contributions may be highlighted in the monthly updates.

---

## 📧 Questions?

Not sure about something? Have questions about contributing?

- **Open a discussion** on GitHub Discussions
- **Create an issue** with the "question" label
- **Ask in the community** - [AVD Tech Community](https://techcommunity.microsoft.com/category/azurevirtualdesktop)

---

## 🤝 Code of Conduct

### Our Pledge

We pledge to make participation in this project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

### Our Standards

**Positive behavior:**
- Using welcoming and inclusive language
- Being respectful of differing viewpoints
- Gracefully accepting constructive criticism
- Focusing on what's best for the community

**Unacceptable behavior:**
- Trolling, insulting/derogatory comments, and personal attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

### Enforcement

Instances of unacceptable behavior may be reported by contacting the project maintainers. All complaints will be reviewed and investigated and will result in a response that is deemed necessary and appropriate to the circumstances.

---
# 📚 Additional Resources

- [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/)
- [How to Create a Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

---
# 🎉 Thank You!

Your contributions help thousands of people learn Azure Virtual Desktop. Every improvement, no matter how small, makes a difference. We're grateful for your support of the AVD community!

**Happy Contributing!** 🚀
