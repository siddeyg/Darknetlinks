# Contributing to Darknetlinks

Thank you for considering contributing to Darknetlinks! This document provides guidelines for adding new links and improving the project.

---

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Before Contributing](#before-contributing)
- [Contribution Workflow](#contribution-workflow)
- [Link Submission Guidelines](#link-submission-guidelines)
- [Pull Request Process](#pull-request-process)
- [Code of Conduct](#code-of-conduct)
- [Review Process](#review-process)

---

## Ways to Contribute

### 1. Add New Links

Submit new .onion links that aren't currently in the collection.

**Good candidates:**
- Well-known services
- Verified legitimate sites
- Active and maintained
- Useful to community

**Not acceptable:**
- Clearly illegal content
- Known scam sites
- Dead/offline services
- Duplicate entries

---

### 2. Update Existing Links

If you notice:
- Dead links (site offline permanently)
- Changed .onion addresses
- Outdated descriptions
- Better descriptions available

---

### 3. Improve Documentation

Help improve:
- This CONTRIBUTING.md file
- README.md organization
- Other documentation in /docs
- Examples and tutorials

---

### 4. Report Issues

Open GitHub issues for:
- Dead links
- Scam sites
- Incorrect information
- Documentation errors
- Suggestions for improvement

---

## Before Contributing

### 1. Verify the Link

**Test the link:**
```bash
# Using torsocks (if installed)
torsocks curl -I http://example.onion

# Check it loads in Tor Browser
```

**Verification checklist:**
✅ Link works in Tor Browser
✅ Site loads successfully
✅ Not an obvious phishing site
✅ Service is active (not abandoned)
✅ .onion address is correct

---

### 2. Check for Duplicates

**Search existing links:**
```bash
# Clone repository
git clone https://github.com/username/Darknetlinks.git
cd Darknetlinks

# Search for similar services
grep -i "keyword" README.md

# Check exact URL isn't already present
grep "example.onion" README.md
```

**Don't submit if:**
- Exact URL already exists
- Different URL for same service already listed (unless new mirror)

---

### 3. Research the Service

**Verify legitimacy:**
- Check multiple link directories
- Look for official announcements
- Search dark web forums (Dread, etc.)
- Check for scam warnings
- Verify PGP signatures if available

**Red flags:**
🚩 No information available about service
🚩 Widespread scam reports
🚩 Recent creation with no reputation
🚩 Suspicious claims

---

## Contribution Workflow

### Step 1: Fork the Repository

**Via GitHub Web Interface:**
1. Go to https://github.com/username/Darknetlinks
2. Click "Fork" button (top right)
3. Fork will be created at https://github.com/YOUR_USERNAME/Darknetlinks

---

### Step 2: Clone Your Fork

```bash
# Clone your fork (replace YOUR_USERNAME)
git clone https://github.com/YOUR_USERNAME/Darknetlinks.git

# Navigate into directory
cd Darknetlinks

# Add upstream remote (original repository)
git remote add upstream https://github.com/ORIGINAL_OWNER/Darknetlinks.git

# Verify remotes
git remote -v
```

**Expected output:**
```
origin    https://github.com/YOUR_USERNAME/Darknetlinks.git (fetch)
origin    https://github.com/YOUR_USERNAME/Darknetlinks.git (push)
upstream  https://github.com/ORIGINAL_OWNER/Darknetlinks.git (fetch)
upstream  https://github.com/ORIGINAL_OWNER/Darknetlinks.git (push)
```

---

### Step 3: Create a Branch

**Create descriptive branch name:**
```bash
# For adding links
git checkout -b add-email-services

# For fixing dead links
git checkout -b fix-dead-marketplace-links

# For documentation
git checkout -b improve-readme-organization
```

**Branch naming conventions:**
- `add-<description>` - Adding new links
- `fix-<description>` - Fixing existing links
- `update-<description>` - Updating information
- `docs-<description>` - Documentation changes

---

### Step 4: Make Changes

**Edit README.md:**
```bash
# Use your preferred editor
nano README.md
# or
vim README.md
# or
code README.md
```

**Add your link(s) following the format:**
```markdown
- [Service Name] http://exampleabcd1234.onion
```

**Examples:**
```markdown
- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
- [DuckDuckGo Search] http://duckduckgogg42xjoc72x3sjasowoarfbgcmvfimaftt6twagswzczad.onion
```

---

### Step 5: Review Changes

**Check what you changed:**
```bash
# See differences
git diff README.md

# Verify format is correct
cat README.md | grep "your-new-link"
```

**Ensure:**
✅ Format matches existing entries
✅ Description is clear and concise
✅ URL is complete and correct
✅ No typos in description or URL
✅ Proper Markdown formatting

---

### Step 6: Commit Changes

**Stage your changes:**
```bash
git add README.md
```

**Commit with descriptive message:**
```bash
git commit -m "Add ProtonMail onion address"
```

**Good commit message examples:**
```bash
git commit -m "Add 3 new email service links"
git commit -m "Update DuckDuckGo onion address"
git commit -m "Remove dead marketplace links"
git commit -m "Fix typo in ProtonMail description"
git commit -m "Organize links by category"
```

**Bad commit messages:**
```bash
git commit -m "update"
git commit -m "changes"
git commit -m "asdf"
git commit -m "fixed stuff"
```

---

### Step 7: Push to Your Fork

```bash
# Push branch to your fork
git push -u origin add-email-services

# If you get errors, ensure you're on correct branch
git branch  # Shows current branch
```

**Expected output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 456 bytes | 456.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0)
To https://github.com/YOUR_USERNAME/Darknetlinks.git
 * [new branch]      add-email-services -> add-email-services
Branch 'add-email-services' set up to track remote branch 'add-email-services' from 'origin'.
```

---

### Step 8: Create Pull Request

**Via GitHub Web Interface:**

1. Go to your fork: https://github.com/YOUR_USERNAME/Darknetlinks
2. Click "Pull requests" tab
3. Click "New pull request"
4. Select:
   - **Base repository:** ORIGINAL_OWNER/Darknetlinks
   - **Base branch:** main
   - **Head repository:** YOUR_USERNAME/Darknetlinks
   - **Compare branch:** add-email-services
5. Click "Create pull request"
6. Fill in PR template (see below)
7. Click "Create pull request"

---

## Link Submission Guidelines

### Format Requirements

**Required format:**
```markdown
- [Service Name] http://onionaddress.onion
```

**Components:**
1. **Bullet point:** `-` (dash with space)
2. **Description:** `[...]` (brackets around service name/description)
3. **Space:** Single space after closing bracket
4. **URL:** Complete .onion address including `http://` or `https://`

---

### Description Guidelines

**Good descriptions:**
✅ `[ProtonMail]` - Service name
✅ `[Torch Search Engine]` - Service name + type
✅ `[Dread Forum]` - Service name + category
✅ `[SecureDrop - Anonymous File Sharing]` - Name + function

**Bad descriptions:**
❌ `[Best marketplace ever!!!]` - Subjective, promotional
❌ `[Click here]` - Not descriptive
❌ `[http://example.onion]` - URL as description
❌ `[CHEAP DRUGS FAST SHIPPING]` - Promotional, shouty

**Rules:**
- Be descriptive but concise
- Include service name
- Optionally include service type
- No promotional language
- No ALL CAPS
- No excessive punctuation!!!
- Professional tone

---

### URL Requirements

**Valid .onion formats:**

**V2 (16 characters - deprecated but still accepted):**
```
http://example123456.onion
```

**V3 (56 characters - current standard):**
```
http://exampleabcdefghijklmnopqrstuvwxyz1234567890abcdefgh.onion
```

**Requirements:**
✅ Must include protocol (`http://` or `https://`)
✅ Must end with `.onion`
✅ Hash must be correct length (16 or 56 chars)
✅ Hash must be lowercase letters and numbers only
✅ May include path: `http://example.onion/path`

**Invalid examples:**
❌ `example.onion` - Missing protocol
❌ `http://example.com` - Not .onion
❌ `http://EXAMPLE.onion` - Uppercase not allowed
❌ `http://example.onion.com` - Double extension

---

### Categories

While README.md isn't currently organized by category, please consider what category your link fits:

**Common categories:**
- Email services
- Search engines
- Marketplaces
- Forums/Communities
- File hosting
- Cryptocurrency services
- VPN/Privacy tools
- News/Information
- Social networks
- Development/Tech
- Hosting services

*Future: These may be split into separate files*

---

### What NOT to Submit

❌ **Clearly illegal content:**
- Child exploitation material
- Violence/gore sites
- Terrorism-related content

❌ **Known scams:**
- Hitman services (all scams)
- Money doubling schemes
- Obvious phishing sites

❌ **Dead links:**
- Sites offline for >1 month
- Abandoned services
- Defunct marketplaces

❌ **Duplicate entries:**
- URL already in list
- Same service, same URL

❌ **Uncertain links:**
- Can't verify it works
- Suspicious or questionable
- No information available

---

## Pull Request Process

### PR Title Format

**Good PR titles:**
```
Add ProtonMail onion address
Update 5 dead marketplace links
Remove scam sites from email category
Fix typos in service descriptions
Organize README by category
```

**Bad PR titles:**
```
Update
Changes
Fix
New stuff
!!!IMPORTANT!!!
```

---

### PR Description Template

```markdown
## Description
Brief description of what you're adding/changing

## Type of Change
- [ ] New link(s)
- [ ] Update existing link(s)
- [ ] Remove dead/scam link(s)
- [ ] Documentation improvement
- [ ] Other (describe):

## Links Added/Modified
List the specific links:
- [Service Name] http://example.onion

## Verification
- [ ] I have tested the link(s) in Tor Browser
- [ ] Link(s) load successfully
- [ ] I have searched for duplicates
- [ ] Description follows format guidelines
- [ ] I have researched the service for legitimacy

## Additional Context
Any additional information about the submission
```

---

### Example PR

**Title:** `Add 3 secure email service links`

**Description:**
```markdown
## Description
Adding three verified email services that are currently active and well-regarded in the privacy community.

## Type of Change
- [x] New link(s)
- [ ] Update existing link(s)
- [ ] Remove dead/scam link(s)
- [ ] Documentation improvement

## Links Added
- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
- [Elude Email] http://eludemailxhnqzfmxehy3bk5guyhlxkfwcrqkb4tr7ix33b4qlyoapad.onion
- [Mail2Tor] http://mail2torjgmxgexntbrmhvgluavhj7ouul5yar6ylbvjkxwqf6ixkwyd.onion

## Verification
- [x] I have tested the links in Tor Browser
- [x] Links load successfully
- [x] I have searched for duplicates (none found)
- [x] Description follows format guidelines
- [x] I have researched the services (all well-known privacy email providers)

## Additional Context
All three services are established email providers with good reputation in privacy community. Verified addresses against official sources.
```

---

## Code of Conduct

### Be Respectful

- Treat all contributors with respect
- No harassment or discrimination
- Professional communication
- Constructive criticism only

---

### Be Honest

- Don't submit links you haven't verified
- Don't submit known scams
- Don't promote your own services dishonestly
- Disclose conflicts of interest

---

### Be Helpful

- Help other contributors
- Provide constructive feedback
- Share knowledge
- Improve documentation

---

## Review Process

### What Happens After Submission

1. **Automated checks** (if configured)
   - Format validation
   - Duplicate detection

2. **Maintainer review**
   - Verify link works
   - Check description quality
   - Research service legitimacy
   - Check for duplicates

3. **Feedback or approval**
   - May request changes
   - May ask for more information
   - May approve and merge

4. **Merge**
   - Your contribution is added
   - Appears in main repository
   - You're credited as contributor

---

### Review Timeframe

**Typical timeline:**
- Simple additions: 24-48 hours
- Complex changes: 3-7 days
- Documentation: 24-72 hours

**Factors affecting review time:**
- Maintainer availability
- Complexity of submission
- Number of links to verify
- Need for additional research

---

### If Changes Are Requested

**Responding to feedback:**

1. **Read feedback carefully**
2. **Make requested changes**
3. **Update your branch:**

```bash
# Make changes to README.md
nano README.md

# Stage changes
git add README.md

# Commit with descriptive message
git commit -m "Address review feedback: fix description format"

# Push to same branch
git push origin add-email-services
```

4. **PR automatically updates**
5. **Comment on PR:** "Changes made as requested"

---

### If PR is Rejected

**Common reasons:**
- Link is dead/doesn't work
- Known scam site
- Duplicate entry
- Doesn't meet guidelines
- Insufficient verification

**What to do:**
- Read rejection reason
- Learn from feedback
- Try again with different submission
- Ask questions if unclear

---

## Keeping Your Fork Updated

**Sync with upstream regularly:**

```bash
# Fetch latest from upstream
git fetch upstream

# Switch to main branch
git checkout main

# Merge upstream changes
git merge upstream/main

# Push to your fork
git push origin main
```

**Before starting new contribution:**
```bash
# Always sync first
git checkout main
git fetch upstream
git merge upstream/main
git push origin main

# Then create new branch
git checkout -b add-new-feature
```

---

## Advanced: Multiple Contributions

**Working on multiple submissions:**

```bash
# Contribution 1
git checkout -b add-email-services
# ... make changes ...
git push -u origin add-email-services
# Create PR #1

# Switch back to main
git checkout main

# Contribution 2 (independent of #1)
git checkout -b add-search-engines
# ... make changes ...
git push -u origin add-search-engines
# Create PR #2

# Switch between branches as needed
git checkout add-email-services
git checkout add-search-engines
git checkout main
```

---

## Getting Help

### If You're Stuck

**Resources:**
1. **Git documentation:** https://git-scm.com/doc
2. **GitHub guides:** https://guides.github.com
3. **Ask in PR comments**
4. **Open an issue** for questions
5. **Check [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)**

---

### Common Issues

**Issue: "Permission denied" when pushing**
**Solution:** You're pushing to original repo instead of your fork
```bash
# Check remotes
git remote -v

# Should push to origin (your fork), not upstream
git push origin branch-name
```

---

**Issue: "Branch already exists"**
**Solution:** Delete old branch or use different name
```bash
# Delete local branch
git branch -d old-branch-name

# Delete remote branch
git push origin --delete old-branch-name

# Or just use new name
git checkout -b add-services-v2
```

---

**Issue: "Merge conflicts"**
**Solution:** Sync with upstream first
```bash
git checkout main
git fetch upstream
git merge upstream/main
git checkout your-branch
git rebase main
# Resolve conflicts if any
git push -f origin your-branch
```

---

## Recognition

### Contributors

All contributors are valued members of the community. Your contributions help make this resource valuable for everyone.

**How you're recognized:**
- Listed as contributor on GitHub
- Credited in git commit history
- Appreciation from community

---

## Questions?

**Still have questions about contributing?**

1. Check [FAQ.md](FAQ.md)
2. Open an issue for discussion
3. Read [GETTING_STARTED.md](GETTING_STARTED.md)
4. Review [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)

---

## Thank You!

Thank you for contributing to Darknetlinks. Every contribution helps build a more comprehensive and useful resource for the privacy community.

**Ready to contribute?** Follow the workflow above and submit your first PR!

---

**Document Version:** 1.0
**Last Updated:** 2025-11-16
**For:** Darknetlinks Project
