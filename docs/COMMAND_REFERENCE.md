# Command Reference

Complete reference guide for all commands used with the Darknetlinks project, including viewing, searching, Git operations, and Tor browser usage.

---

## Table of Contents

- [Viewing Commands](#viewing-commands)
- [Search Commands](#search-commands)
- [Git Commands](#git-commands)
- [Tor Browser Commands](#tor-browser-commands)
- [File Management](#file-management)
- [Advanced Usage](#advanced-usage)

---

## Viewing Commands

Commands for reading and displaying the link collection.

### cat - Display Entire File

Display the complete README.md file.

**Syntax:**
```bash
cat README.md
```

**Example:**
```bash
# View all links
cat /path/to/Darknetlinks/README.md

# View with line numbers
cat -n README.md
```

**Output:**
```
# Darknetlinks
This is a project I have with all .onion site....
- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
...
```

**Use Cases:**
- Quick overview of all links
- Piping to other commands
- Redirecting to files

---

### less - Page Through File

View the file one page at a time with navigation.

**Syntax:**
```bash
less README.md
```

**Example:**
```bash
# View file with paging
less README.md

# View with line numbers
less -N README.md

# View and search for pattern
less +/market README.md
```

**Navigation Keys:**
- `Space` - Next page
- `b` - Previous page
- `j` - Down one line
- `k` - Up one line
- `/pattern` - Search forward
- `?pattern` - Search backward
- `n` - Next search result
- `q` - Quit

**Use Cases:**
- Reading long link list
- Searching while viewing
- Not loading entire file into memory

---

### more - Simple Pager

Basic file paging (less feature-rich than `less`).

**Syntax:**
```bash
more README.md
```

**Example:**
```bash
# View file
more README.md
```

**Navigation:**
- `Space` - Next page
- `Enter` - Next line
- `q` - Quit

---

### head - View First Lines

Display the beginning of the file.

**Syntax:**
```bash
head [options] README.md
```

**Examples:**
```bash
# View first 10 lines (default)
head README.md

# View first 20 lines
head -n 20 README.md

# View first 5 lines
head -5 README.md
```

**Output:**
```
# Darknetlinks
This is a project I have with all .onion sites...

- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb...
- [Elude Email] http://eludemailxhnqzfmxehy3bk5guyhlx...
```

**Use Cases:**
- Quick preview
- Viewing introduction
- Checking file format

---

### tail - View Last Lines

Display the end of the file.

**Syntax:**
```bash
tail [options] README.md
```

**Examples:**
```bash
# View last 10 lines (default)
tail README.md

# View last 30 lines
tail -n 30 README.md

# View last 15 lines
tail -15 README.md
```

**Use Cases:**
- See recently added links
- Check latest entries
- Verify file completeness

---

## Search Commands

Commands for finding specific links or content.

### grep - Search for Patterns

Search for text patterns in the link collection.

**Syntax:**
```bash
grep [options] pattern README.md
```

**Basic Examples:**
```bash
# Find all marketplace links
grep -i market README.md

# Find email services
grep -i email README.md

# Find specific domain
grep "protonmail" README.md

# Case-sensitive search
grep "Empire" README.md
```

**Advanced Examples:**
```bash
# Show line numbers with results
grep -n "forum" README.md

# Count matching lines
grep -c "search" README.md

# Show lines that DON'T match
grep -v "market" README.md

# Show 2 lines of context before and after
grep -C 2 "bitcoin" README.md

# Show only matching part
grep -o "http://[a-z0-9]*\.onion" README.md

# Multiple patterns
grep -E "market|forum|shop" README.md

# Whole word match only
grep -w "search" README.md
```

**Output Examples:**
```bash
$ grep -i email README.md
- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
- [Elude Email] http://eludemailxhnqzfmxehy3bk5guyhlxkfwcrqkb4tr7ix33b4qlyoapad.onion

$ grep -n "market" README.md
45:- [Empire Market] http://empiremktxgjovhm2kz....onion
67:- [Wallstreet Market] http://wallst4qihu2fvb...onion
```

**Common Options:**
- `-i` - Ignore case
- `-n` - Show line numbers
- `-c` - Count matches
- `-v` - Invert match (show non-matching)
- `-C N` - Show N lines of context
- `-A N` - Show N lines after match
- `-B N` - Show N lines before match
- `-o` - Show only matched text
- `-E` - Extended regex
- `-w` - Match whole words

**Use Cases:**
- Finding specific service types
- Searching for keywords
- Filtering link categories
- Verifying link presence

---

### ack / ag - Advanced Search

Faster alternatives to grep (if installed).

**Examples:**
```bash
# Search with ack
ack "marketplace" README.md

# Search with ag (The Silver Searcher)
ag "search engine" README.md
```

---

## Git Commands

Version control operations for the repository.

### git clone - Download Repository

Clone the repository to your local machine.

**Syntax:**
```bash
git clone <repository-url> [directory]
```

**Examples:**
```bash
# Clone repository
git clone https://github.com/username/Darknetlinks.git

# Clone to specific directory
git clone https://github.com/username/Darknetlinks.git mydarklinks

# Clone specific branch
git clone -b branchname https://github.com/username/Darknetlinks.git

# Clone with depth (shallow clone)
git clone --depth 1 https://github.com/username/Darknetlinks.git
```

**Output:**
```
Cloning into 'Darknetlinks'...
remote: Enumerating objects: 50, done.
remote: Counting objects: 100% (50/50), done.
remote: Compressing objects: 100% (35/35), done.
remote: Total 50 (delta 20), reused 40 (delta 15)
Receiving objects: 100% (50/50), 15.30 KiB | 1.53 MiB/s, done.
Resolving deltas: 100% (20/20), done.
```

**Use Cases:**
- First time accessing repository
- Getting fresh copy
- Contributing to project

---

### git pull - Update Repository

Get the latest changes from remote repository.

**Syntax:**
```bash
git pull [remote] [branch]
```

**Examples:**
```bash
# Update current branch
git pull

# Pull from specific remote and branch
git pull origin main

# Pull with rebase
git pull --rebase

# Pull from specific branch
git pull origin feature-branch
```

**Output:**
```
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 2), reused 0 (delta 0)
Unpacking objects: 100% (3/3), done.
From https://github.com/username/Darknetlinks
   273d7ab..9a4f3e2  main       -> origin/main
Updating 273d7ab..9a4f3e2
Fast-forward
 README.md | 3 +++
 1 file changed, 3 insertions(+)
```

**Use Cases:**
- Updating local copy
- Getting new links
- Staying synchronized

---

### git status - Check Repository State

View current repository status.

**Syntax:**
```bash
git status
```

**Example:**
```bash
git status
```

**Output (Clean):**
```
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

**Output (With Changes):**
```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")
```

**Use Cases:**
- Check for updates
- Verify changes before commit
- See current branch

---

### git log - View Commit History

Display commit history.

**Syntax:**
```bash
git log [options]
```

**Examples:**
```bash
# View full log
git log

# View last 5 commits
git log -5

# One line per commit
git log --oneline

# Show file changes
git log --stat

# Pretty format
git log --pretty=format:"%h - %an, %ar : %s"

# Graph view
git log --graph --oneline --all

# Search commits
git log --grep="marketplace"

# Show commits for specific file
git log README.md
```

**Output:**
```bash
$ git log --oneline -5
273d7ab Update README.md
d884d4c Update README.md
022bfe4 Update README.md
0973bb9 Update README.md
ed0df94 Update README.md
```

**Use Cases:**
- Track changes
- Find when links were added
- Understand project history

---

### git diff - View Changes

Show differences between commits, branches, or files.

**Syntax:**
```bash
git diff [options] [file]
```

**Examples:**
```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged

# Compare specific file
git diff README.md

# Compare two commits
git diff 273d7ab d884d4c

# Compare branches
git diff main feature-branch

# Show only changed files
git diff --name-only
```

**Output:**
```diff
diff --git a/README.md b/README.md
index 1234567..abcdefg 100644
--- a/README.md
+++ b/README.md
@@ -45,6 +45,7 @@
 - [Empire Market] http://empiremktxgjovhm2kz.onion
+- [New Market] http://newmarketexample.onion
 - [Wallstreet Market] http://wallst4qihu2fvb.onion
```

**Use Cases:**
- Review changes before commit
- Compare versions
- Understand modifications

---

### git fork (via GitHub)

Fork the repository to your account (web interface).

**Steps:**
1. Go to repository URL
2. Click "Fork" button (top right)
3. Select your account
4. Clone your fork:

```bash
git clone https://github.com/YOUR_USERNAME/Darknetlinks.git
cd Darknetlinks
git remote add upstream https://github.com/ORIGINAL_OWNER/Darknetlinks.git
```

**Use Cases:**
- Contributing to project
- Making personal modifications
- Submitting pull requests

---

### git branch - Branch Management

Create, list, or delete branches.

**Syntax:**
```bash
git branch [options] [branch-name]
```

**Examples:**
```bash
# List all branches
git branch

# List all branches (including remote)
git branch -a

# Create new branch
git branch new-links

# Delete branch
git branch -d old-branch

# Rename current branch
git branch -m new-name
```

**Use Cases:**
- Organizing contributions
- Feature development
- Testing changes

---

### git checkout - Switch Branches

Switch to different branches or commits.

**Syntax:**
```bash
git checkout [branch-name]
```

**Examples:**
```bash
# Switch to existing branch
git checkout main

# Create and switch to new branch
git checkout -b add-marketplaces

# Switch to specific commit
git checkout 273d7ab

# Discard changes to file
git checkout -- README.md
```

---

### git add - Stage Changes

Add files to staging area for commit.

**Syntax:**
```bash
git add [file]
```

**Examples:**
```bash
# Add specific file
git add README.md

# Add all files
git add .

# Add all modified files
git add -u

# Interactive add
git add -i
```

---

### git commit - Save Changes

Commit staged changes to repository.

**Syntax:**
```bash
git commit [options]
```

**Examples:**
```bash
# Commit with message
git commit -m "Add 5 new marketplace links"

# Commit with detailed message
git commit -m "Add marketplace links" -m "Added Empire, Wallstreet, and others"

# Commit all modified files
git commit -am "Update existing links"

# Amend last commit
git commit --amend
```

**Good Commit Messages:**
```bash
git commit -m "Add 3 new search engine links"
git commit -m "Update ProtonMail onion address"
git commit -m "Remove dead marketplace links"
git commit -m "Organize links by category"
git commit -m "Fix typos in service descriptions"
```

---

### git push - Upload Changes

Push commits to remote repository.

**Syntax:**
```bash
git push [remote] [branch]
```

**Examples:**
```bash
# Push to current branch
git push

# Push to specific branch
git push origin main

# Push new branch
git push -u origin new-links

# Push all branches
git push --all

# Force push (use with caution!)
git push --force
```

**Output:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 456 bytes | 456.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0)
To https://github.com/username/Darknetlinks.git
   273d7ab..9a4f3e2  main -> main
```

---

### Contributing Workflow

Complete workflow for contributing new links:

```bash
# 1. Fork repository (via GitHub web interface)

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/Darknetlinks.git
cd Darknetlinks

# 3. Add upstream remote
git remote add upstream https://github.com/ORIGINAL_OWNER/Darknetlinks.git

# 4. Create feature branch
git checkout -b add-email-services

# 5. Edit README.md
nano README.md  # or your preferred editor

# 6. Check changes
git diff README.md

# 7. Stage changes
git add README.md

# 8. Commit changes
git commit -m "Add 3 new email service links"

# 9. Push to your fork
git push -u origin add-email-services

# 10. Create pull request (via GitHub web interface)

# 11. Keep your fork updated
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

---

## Tor Browser Commands

Commands related to using Tor Browser with the links.

### Opening Tor Browser

**Linux:**
```bash
# If installed via package manager
tor-browser

# If using downloaded bundle
cd /path/to/tor-browser
./start-tor-browser.desktop
```

**macOS:**
```bash
open -a "Tor Browser"
```

**Windows (Command Prompt):**
```cmd
"C:\Program Files\Tor Browser\Browser\firefox.exe"
```

---

### Copying .onion Links

**Using grep and clipboard:**

**Linux (xclip):**
```bash
# Copy first ProtonMail link
grep -o "http://protonmail[a-z0-9]*\.onion" README.md | head -1 | xclip -selection clipboard

# Copy all links to file
grep -oE "http://[a-z0-9]{16,56}\.onion(/[^ )]*)?" README.md > onion_links.txt
```

**macOS (pbcopy):**
```bash
grep -o "http://protonmail[a-z0-9]*\.onion" README.md | head -1 | pbcopy
```

---

### Extracting All .onion URLs

**Extract all unique .onion addresses:**

```bash
# Extract all onion URLs
grep -oE "http://[a-z0-9]{16,56}\.onion(/[^ )]*)?" README.md

# Extract unique URLs (no duplicates)
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md | sort -u

# Count total links
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md | wc -l

# Save to file
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md | sort -u > all_links.txt
```

---

### Testing .onion Connectivity

**Using curl through Tor SOCKS proxy:**

```bash
# Test single onion site (Tor must be running)
curl --socks5-hostname localhost:9050 http://example.onion

# Test with timeout
curl --socks5-hostname localhost:9050 -m 30 http://example.onion

# Just check if reachable (no content)
curl --socks5-hostname localhost:9050 -I http://example.onion
```

**Using torsocks:**
```bash
# Install torsocks first
sudo apt install torsocks  # Debian/Ubuntu

# Test connection
torsocks curl http://example.onion

# Test with timeout
torsocks curl -m 30 http://example.onion
```

---

## File Management

Commands for managing the Darknetlinks files.

### Backing Up README.md

```bash
# Simple copy
cp README.md README.md.backup

# Copy with timestamp
cp README.md README.md.$(date +%Y%m%d)

# Create dated backup
cp README.md backup/README.md.$(date +%Y%m%d_%H%M%S)
```

---

### Comparing Versions

```bash
# Compare current with backup
diff README.md README.md.backup

# Side-by-side comparison
diff -y README.md README.md.backup

# Unified diff format
diff -u README.md.backup README.md > changes.patch
```

---

### Editing README.md

**Using nano:**
```bash
nano README.md
# Ctrl+O to save, Ctrl+X to exit
```

**Using vim:**
```bash
vim README.md
# Press 'i' for insert mode
# Press 'Esc' then ':wq' to save and quit
```

**Using VS Code:**
```bash
code README.md
```

---

## Advanced Usage

Advanced commands and workflows.

### Creating Custom Link Categories

**Extract links by category:**

```bash
# Create marketplaces file
grep -i "market" README.md > marketplaces.txt

# Create email services file
grep -iE "email|mail" README.md > email_services.txt

# Create search engines file
grep -iE "search|engine" README.md > search_engines.txt

# Create forums file
grep -i "forum" README.md > forums.txt
```

---

### Link Statistics

**Generate statistics about the link collection:**

```bash
# Count total links
grep -c "^- \[" README.md

# Count .onion URLs
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md | wc -l

# Count V2 addresses (16 chars)
grep -oE "http://[a-z0-9]{16}\.onion" README.md | wc -l

# Count V3 addresses (56 chars)
grep -oE "http://[a-z0-9]{56}\.onion" README.md | wc -l

# Find most common words in descriptions
grep "^- \[" README.md | sed 's/^- \[//; s/\] http.*//' | \
  tr '[:upper:]' '[:lower:]' | tr ' ' '\n' | \
  sort | uniq -c | sort -rn | head -20
```

---

### Automated Link Checking Script

**Basic shell script to check link reachability:**

```bash
#!/bin/bash
# check_links.sh - Check .onion link availability

echo "Extracting links from README.md..."
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md | sort -u > temp_links.txt

echo "Testing links (this may take a while)..."
while IFS= read -r url; do
  echo -n "Testing $url... "
  if torsocks curl -s -m 30 -o /dev/null "$url"; then
    echo "✓ UP"
    echo "$url" >> working_links.txt
  else
    echo "✗ DOWN"
    echo "$url" >> dead_links.txt
  fi
done < temp_links.txt

echo "Results:"
echo "Working: $(wc -l < working_links.txt 2>/dev/null || echo 0)"
echo "Dead: $(wc -l < dead_links.txt 2>/dev/null || echo 0)"
```

**Usage:**
```bash
chmod +x check_links.sh
./check_links.sh
```

---

### Searching Multiple Files

**If project expands to multiple category files:**

```bash
# Search all .md files
grep -r "market" *.md

# Search with file names
grep -Hn "search" *.md

# Search in docs directory
grep -r "email" docs/
```

---

### Using jq for JSON (Future)

**If links are ever converted to JSON format:**

```bash
# Parse JSON file
jq '.' links.json

# Filter by category
jq '.[] | select(.category == "marketplace")' links.json

# Extract all URLs
jq -r '.[].url' links.json

# Count by category
jq -r '.[].category' links.json | sort | uniq -c
```

---

### Git Aliases

**Create shortcuts for common commands:**

```bash
# Add to ~/.gitconfig
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --graph --oneline --all'

# Usage
git st          # instead of git status
git co main     # instead of git checkout main
git visual      # pretty log graph
```

---

### Batch Operations

**Multiple operations in one command:**

```bash
# Update repo and search for new markets
git pull && grep -i "market" README.md

# Backup before editing
cp README.md README.md.backup && nano README.md

# Edit, add, commit in sequence
nano README.md && git add README.md && git commit -m "Update links" && git push
```

---

## Environment Variables

**Useful environment variables:**

```bash
# Set default editor
export EDITOR=nano
export VISUAL=nano

# Set for git commits
git config --global core.editor "nano"

# Tor SOCKS proxy
export SOCKS_PROXY=socks5h://localhost:9050
```

---

## Keyboard Shortcuts

### Terminal Shortcuts

- `Ctrl+C` - Cancel current command
- `Ctrl+Z` - Suspend current command
- `Ctrl+L` - Clear screen (same as `clear`)
- `Ctrl+R` - Search command history
- `Ctrl+A` - Move to beginning of line
- `Ctrl+E` - Move to end of line
- `Ctrl+U` - Delete from cursor to start
- `Ctrl+K` - Delete from cursor to end
- `Tab` - Auto-complete file/command names

### Git Shortcuts

```bash
# Instead of typing full commands
git status      →  git st      (with alias)
git checkout    →  git co      (with alias)
git commit -m   →  git ci -m   (with alias)
```

---

## Troubleshooting Commands

### Git Issues

```bash
# Reset to last commit (discard changes)
git reset --hard HEAD

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Fix merge conflicts
git merge --abort  # Cancel merge

# Clean untracked files
git clean -fd

# Refresh remote info
git fetch --prune
```

### File Issues

```bash
# Check file encoding
file README.md

# Convert line endings (DOS to Unix)
dos2unix README.md

# Count lines/words/characters
wc README.md

# Check file permissions
ls -la README.md
```

---

## Quick Reference Card

### Most Used Commands

```bash
# View links
cat README.md
less README.md
grep "search" README.md

# Update repository
git pull

# Contribute
git checkout -b new-links
# ... edit file ...
git add README.md
git commit -m "Add new links"
git push -u origin new-links

# Search
grep -i "market" README.md
grep -n "email" README.md

# Extract URLs
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md
```

---

## Command Cheat Sheet

| Task | Command |
|------|---------|
| View all links | `cat README.md` |
| Search links | `grep "keyword" README.md` |
| Count links | `grep -c "^- \[" README.md` |
| Extract URLs | `grep -oE "http://.*\.onion" README.md` |
| Clone repo | `git clone <url>` |
| Update repo | `git pull` |
| Create branch | `git checkout -b name` |
| Stage changes | `git add README.md` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| View history | `git log --oneline` |

---

## Additional Resources

- **Git Documentation**: https://git-scm.com/doc
- **Grep Manual**: `man grep`
- **Bash Guide**: https://www.gnu.org/software/bash/manual/
- **Tor Manual**: https://2019.www.torproject.org/docs/tor-manual.html

---

**Version:** 1.0
**Last Updated:** 2025-11-16
**For:** Darknetlinks Project

**Need Help?** See [FAQ.md](FAQ.md) or [GETTING_STARTED.md](GETTING_STARTED.md)
