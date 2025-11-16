# Frequently Asked Questions (FAQ)

Common questions about Darknetlinks, Tor, and dark web browsing.

---

## Table of Contents

- [General Questions](#general-questions)
- [Technical Questions](#technical-questions)
- [Security Questions](#security-questions)
- [Legal Questions](#legal-questions)
- [Usage Questions](#usage-questions)
- [Contributing Questions](#contributing-questions)
- [Troubleshooting](#troubleshooting)

---

## General Questions

### What is Darknetlinks?

**Answer:** Darknetlinks is a curated collection of Tor hidden service (.onion) URLs. It's a reference list maintained in a GitHub repository that contains approximately 187 links to various dark web services including email, search engines, marketplaces, forums, and more.

**More info:** [GETTING_STARTED.md](GETTING_STARTED.md)

---

### Who maintains this project?

**Answer:** The project is maintained by the repository owner with contributions from the community via pull requests.

**Contribution info:** [CONTRIBUTING.md](CONTRIBUTING.md)

---

### Is this project legal?

**Answer:** Yes, maintaining a list of URLs is generally legal. However, accessing some of the linked services may be illegal in your jurisdiction. The project itself is just a reference document.

**More info:** [SECURITY.md - Legal Considerations](SECURITY.md#legal-considerations)

---

### How is this different from The Hidden Wiki?

**Answer:**
- **Format:** Git repository vs. wiki-style website
- **Access:** GitHub-hosted vs. .onion-hosted
- **Maintenance:** Version-controlled vs. frequently vandalized
- **Scope:** More focused vs. comprehensive
- **Contributions:** PR-based vs. open editing

---

### Is this list complete?

**Answer:** No. This is a curated selection of ~187 services. The dark web has thousands of sites. This list focuses on well-known or useful services.

---

### Are these links verified?

**Answer:** No. The maintainer explicitly states they cannot guarantee link safety. Users must verify links themselves.

⚠️ **See:** [SECURITY.md](SECURITY.md)

---

### Can I trust these links?

**Answer:** No link should be blindly trusted. Even if a link was safe when added, sites can:
- Be compromised
- Change ownership
- Become scams
- Go offline
- Be seized by law enforcement

**Always verify before trusting.**

---

### Why use GitHub instead of hosting on Tor?

**Answer:**
**Advantages:**
- Easier to access (no Tor required to view)
- Version control built-in
- Familiar platform for contributors
- Better discoverability
- Not susceptible to .onion downtime

**Disadvantages:**
- GitHub could take down repository
- Not anonymous for contributors
- Requires regular internet access

---

## Technical Questions

### What is Tor?

**Answer:** Tor (The Onion Router) is free software for enabling anonymous communication. It directs internet traffic through a network of thousands of relays to conceal user's location and usage from network surveillance or traffic analysis.

**Official site:** https://www.torproject.org

---

### What is a .onion address?

**Answer:** A .onion address is a special-use top-level domain suffix that designates an anonymous hidden service reachable via the Tor network. Example: `http://example1234567.onion`

**Types:**
- **V2:** 16 character hash (deprecated, being phased out)
- **V3:** 56 character hash (current standard, more secure)

---

### Why are .onion sites so slow?

**Answer:** Traffic is routed through at least 3 Tor relays (entry, middle, exit) for anonymity. Each hop adds latency. Additionally:
- Hidden services add 3 more hops
- Relay bandwidth varies
- No performance prioritization
- Encryption overhead

**Typical load time:** 10-60 seconds (vs. <3 seconds for regular sites)

---

### Can I access .onion sites without Tor Browser?

**Answer:** Technically possible but **NOT recommended**:
- Requires Tor daemon running
- Configure browser to use Tor proxy
- Easy to misconfigure and leak identity
- Security risks

**Always use Tor Browser for .onion access.**

---

### Do I need to install anything besides Tor Browser?

**Answer:** For basic usage, no. Just Tor Browser.

**Optional tools:**
- `git` (for cloning repository)
- `torsocks` (for command-line Tor access)
- Text editor (for viewing/editing README.md locally)

---

### What's the difference between V2 and V3 .onion addresses?

| Feature | V2 (Old) | V3 (New) |
|---------|----------|----------|
| **Length** | 16 characters | 56 characters |
| **Example** | `example1234567.onion` | `exampleabcd...xyz123.onion` |
| **Encryption** | RSA-1024 | ED25519 (stronger) |
| **Status** | Deprecated | Current standard |
| **Support** | Until late 2021 | Ongoing |

**Recommendation:** Use V3 addresses when available.

---

### Can I run my own .onion service?

**Answer:** Yes, Tor Browser Bundle includes everything needed.

**Basic steps:**
1. Configure hidden service in Tor config
2. Point to local web server
3. Tor generates .onion address
4. Share address

**Difficulty:** Medium (requires technical knowledge)
**Docs:** https://community.torproject.org/onion-services/

---

## Security Questions

### Is Tor completely anonymous?

**Answer:** No. Tor provides strong anonymity but is not perfect.

**Weaknesses:**
- End-to-end correlation attacks
- Browser fingerprinting
- User errors (logging in with real identity)
- Nation-state level adversaries
- Zero-day exploits

**Tor is very strong, but not invincible.**

**More info:** [SECURITY.md](SECURITY.md)

---

### Should I use a VPN with Tor?

**Answer:** Debated in security community.

**Arguments for:**
- Hides Tor usage from ISP
- Extra layer if Tor compromised

**Arguments against:**
- VPN provider knows you use Tor
- Can reduce anonymity
- Adds complexity
- Tor alone is sufficient

**Recommendation:** For most users, Tor alone is fine. Use VPN only if you understand implications.

**Detailed analysis:** [SECURITY.md - VPN Usage](SECURITY.md#vpn-usage)

---

### Can law enforcement track me on Tor?

**Answer:** Sometimes, yes.

**Known capabilities:**
- Seized server data analysis
- Browser exploits (Operation Torpedo)
- Traffic correlation (global adversary)
- Blockchain analysis (Bitcoin)
- Social engineering
- Operational security mistakes by users

**Bottom line:** Tor makes tracking hard but not impossible, especially for well-resourced agencies like FBI, NSA, etc.

---

### What security settings should I use in Tor Browser?

**Answer:**

**Minimum (Essential):**
- Security Level: Safer or Safest
- Never maximize window
- Never install extensions
- Keep Tor Browser updated

**Recommended (High Security):**
- Security Level: Safest (disables JavaScript)
- Use "New Identity" between sessions
- Don't download files
- Clear cookies regularly

**Detailed guide:** [SECURITY.md - Tor Browser Security](SECURITY.md#tor-browser-security)

---

### How do I know if a link is safe?

**Answer:** You never know for certain, but you can verify:

**Verification methods:**
1. Check multiple link directories
2. Look for official announcements
3. Check dark web forums (Dread, etc.)
4. Verify PGP signatures if available
5. Research service reputation
6. Test with Safest security settings first
7. Don't provide sensitive info until verified

**Remember:** Even "verified" sites can be compromised.

---

### Should I disable JavaScript?

**Answer:** **Yes**, on unknown sites.

**How:** Tor Browser Security Level "Safest" disables JavaScript automatically.

**Why:**
- JavaScript can exploit browser vulnerabilities
- Can deanonymize users
- Can fingerprint browsers
- Common attack vector

**Trade-off:** Many sites won't function without JavaScript.

**Strategy:** Start with JavaScript disabled (Safest), only enable for trusted sites if necessary.

---

## Legal Questions

### Is using Tor illegal?

**Answer:** In most countries, no. Tor is legal in:
- United States
- Canada
- Most European countries
- Most of South America
- Australia

**Countries where Tor is blocked/restricted:**
- China (blocked)
- Russia (restricted)
- Iran (blocked)
- Belarus
- Turkmenistan
- Some Middle Eastern countries

**Check your local laws.**

---

### Is browsing .onion sites illegal?

**Answer:** Generally no, browsing is not illegal. However:

**Illegal in some jurisdictions:**
- Viewing certain content (child exploitation, etc.)
- Accessing banned services
- Bypassing censorship (in some countries)

**Legal gray areas:**
- Accessing marketplaces (even without purchasing)
- Viewing hacking tutorials
- Encrypted communications

**Legal concerns:** What you DO on .onion sites may be illegal, even if browsing itself isn't.

---

### Can I get in trouble just for having this repository?

**Answer:** Very unlikely. Having a list of URLs is generally protected speech/information.

**However:**
- Context matters (are you involved in illegal activity?)
- Jurisdiction matters (some countries have stricter laws)
- Employment policies may prohibit

**Not legal advice. Consult lawyer for your specific situation.**

---

### What should I do if law enforcement contacts me?

**Answer:**

**Do:**
1. Remain silent (right to remain silent)
2. Request lawyer immediately
3. Comply with lawful orders
4. Stay calm
5. Document everything

**Don't:**
1. Answer questions without lawyer
2. Consent to searches without warrant
3. Make statements
4. Volunteer information
5. Try to explain

**Get lawyer specializing in cybercrime/digital privacy.**

**More info:** [SECURITY.md - Emergency Procedures](SECURITY.md#emergency-procedures)

---

## Usage Questions

### How do I use this repository?

**Answer:**

**Quick method:**
1. View README.md on GitHub
2. Copy .onion URL
3. Paste in Tor Browser

**Better method:**
```bash
git clone https://github.com/username/Darknetlinks.git
cd Darknetlinks
cat README.md
```

**Full guide:** [GETTING_STARTED.md](GETTING_STARTED.md)

---

### How do I search for specific types of services?

**Answer:** Use `grep` to search README.md:

```bash
# Find email services
grep -i email README.md

# Find marketplaces
grep -i market README.md

# Find search engines
grep -i search README.md

# Case-insensitive search for "forum"
grep -i forum README.md
```

**Full command reference:** [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)

---

### How do I copy a .onion link?

**Answer:**

**From terminal:**
```bash
# Extract all .onion URLs
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md

# Find specific service
grep "ProtonMail" README.md
# Then copy the URL manually
```

**From GitHub web:**
1. Click on README.md
2. Find the service
3. Select and copy the .onion URL
4. Paste into Tor Browser

---

### Why won't a link load?

**Answer:**

**Common reasons:**
1. **Site is down** - Dark web sites are unreliable
2. **Slow connection** - Wait longer (up to 60 seconds)
3. **Wrong URL** - Double-check you copied correctly
4. **Site moved** - May have new address
5. **Tor circuit issue** - Try "New Circuit for this Site"
6. **Site seized** - Law enforcement took it down
7. **Your Tor connection is broken** - Check Tor status

**Troubleshooting:**
- Wait longer (dark web is slow)
- Try "New Circuit for this Site" in Tor Browser
- Try again later
- Check if others report site is down
- Verify URL is correct

---

### How often is the link list updated?

**Answer:** No fixed schedule. Updates occur when:
- Maintainer adds new links
- Community submits pull requests
- Dead links are removed
- Information is updated

**Check commit history for update frequency:**
```bash
git log --oneline
```

**Keep your local copy updated:**
```bash
git pull
```

---

### Can I use these links on my phone?

**Answer:** Yes, but you need Tor Browser for mobile.

**Android:**
- **Tor Browser for Android** (official)
- Download from Google Play Store or F-Droid
- Use exactly like desktop version

**iOS:**
- **Onion Browser** (recommended, not official)
- Available on App Store
- Some limitations compared to desktop

**Security note:** Mobile browsing is generally less secure than desktop.

---

## Contributing Questions

### How do I add a new link?

**Answer:**

**Quick version:**
1. Fork repository on GitHub
2. Edit README.md
3. Add link in format: `- [Service Name] http://example.onion`
4. Commit and push
5. Create pull request

**Detailed guide:** [CONTRIBUTING.md](CONTRIBUTING.md)

---

### What if I want to add multiple links?

**Answer:** Add them all in one pull request.

**Best practice:**
```markdown
- [Service 1] http://example1.onion
- [Service 2] http://example2.onion
- [Service 3] http://example3.onion
```

**Commit message:** "Add 3 new email service links"

---

### How do I report a dead link?

**Answer:**

**Option 1: Open an issue**
1. Go to GitHub repository
2. Click "Issues" tab
3. Click "New issue"
4. Title: "Dead link: [Service Name]"
5. Describe which link is dead

**Option 2: Submit fix yourself**
1. Fork repository
2. Remove dead link from README.md
3. Commit: "Remove dead link: [Service Name]"
4. Create pull request

---

### How long until my pull request is reviewed?

**Answer:**

**Typical timeline:**
- Simple additions: 24-48 hours
- Complex changes: 3-7 days

**Factors:**
- Maintainer availability
- Need to verify links
- Complexity of submission

**Be patient.** Maintainers are volunteers.

---

### What if my pull request is rejected?

**Answer:**

**Common reasons:**
- Link doesn't work
- Already exists (duplicate)
- Known scam site
- Doesn't meet guidelines

**What to do:**
1. Read rejection reason carefully
2. Learn from feedback
3. Fix issues if possible
4. Resubmit or try different contribution

**Not personal.** Quality control is important.

---

### Do I need to know Git to contribute?

**Answer:** Basic Git knowledge helps, but GitHub web interface allows simple contributions without command line.

**Web-based contribution:**
1. Fork on GitHub (click button)
2. Edit README.md in web interface
3. Commit in web interface
4. Create PR in web interface

**Learning Git:**
- [Git documentation](https://git-scm.com/doc)
- [GitHub guides](https://guides.github.com)
- [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)

---

## Troubleshooting

### Tor Browser won't connect

**Problem:** Tor Browser can't establish connection to Tor network.

**Solutions:**

1. **Check internet connection**
   ```bash
   ping google.com
   ```

2. **Try Tor bridges**
   - Tor Settings → Bridges → Request bridges

3. **Check if Tor is blocked**
   - Some countries/networks block Tor
   - Use bridges or VPN

4. **Restart Tor Browser**
   - Complete restart
   - Wait 30 seconds

5. **Update Tor Browser**
   - Download latest from torproject.org

6. **Check system time**
   - Incorrect time can break Tor
   - Sync system clock

---

### .onion site shows error page

**Problem:** Error or blank page when accessing .onion URL.

**Possible errors:**
- "Unable to connect"
- "Onionsite Not Found"
- "Onionsite Has Disconnected"
- Blank page

**Solutions:**

1. **Wait longer**
   - .onion sites are slow
   - Wait up to 60 seconds

2. **Try new circuit**
   - Onion icon → "New Circuit for this Site"

3. **Check URL**
   - Verify you copied correctly
   - Check for typos

4. **Try again later**
   - Site may be temporarily down
   - Dark web sites are unreliable

5. **Verify site is still active**
   - Check forums/directories
   - May be permanently offline

---

### Can't clone repository - Git error

**Problem:** `git clone` command fails.

**Common errors and solutions:**

**"Permission denied (publickey)"**
```bash
# Use HTTPS instead of SSH
git clone https://github.com/username/Darknetlinks.git
```

**"Repository not found"**
- Check URL is correct
- Repository may be private
- Check username spelling

**"Could not resolve host"**
- Check internet connection
- Check DNS settings

**Git not installed:**
```bash
# Ubuntu/Debian
sudo apt install git

# macOS
brew install git

# Windows
# Download from git-scm.com
```

---

### Search not finding service I know exists

**Problem:** `grep` command doesn't find service you're looking for.

**Solutions:**

1. **Try different keywords**
   ```bash
   # Try variations
   grep -i "email" README.md
   grep -i "mail" README.md
   grep -i "message" README.md
   ```

2. **Search without case sensitivity**
   ```bash
   grep -i "keyword" README.md
   ```

3. **Search for partial URL**
   ```bash
   grep "protonmail" README.md
   ```

4. **Browse entire file**
   ```bash
   less README.md
   # Use / to search within less
   ```

5. **Service might not be in list**
   - Not all dark web services are included
   - Consider contributing it

---

### How do I update my local copy?

**Problem:** Your cloned repository is outdated.

**Solution:**
```bash
# Navigate to repository
cd /path/to/Darknetlinks

# Pull latest changes
git pull

# Verify update
git log -5
```

**If you get merge conflicts:**
```bash
# If you haven't made changes
git reset --hard origin/main
git pull
```

---

### Tor Browser is really slow

**Problem:** Everything on Tor is extremely slow.

**Understanding:**
- Tor is inherently slower than regular browsing
- 3+ relay hops add latency
- Hidden services add 3 more hops

**Mitigation:**
1. **Check Tor circuit**
   - Onion icon → Circuit for this site
   - Some relays are slow
   - Try "New Circuit"

2. **Close other applications**
   - Reduces bandwidth competition

3. **Check your internet speed**
   - Slow base connection makes Tor slower

4. **Use bridges**
   - Sometimes faster than guard nodes

5. **Be patient**
   - Dark web is slow by design
   - Trade-off for anonymity

**Expected speeds:**
- Page load: 10-60 seconds
- Downloads: Very slow (avoid if possible)

---

### Getting "Your connection is not secure" warnings

**Problem:** Security warnings in Tor Browser.

**Possible causes:**
1. **Site uses HTTP not HTTPS** - Normal for many .onion sites
2. **Self-signed certificate** - Common on dark web
3. **Actual security issue** - Could be man-in-the-middle

**What to do:**
- **For .onion sites:** Usually safe to proceed (Tor provides encryption)
- **For regular sites via Tor:** Investigate before proceeding
- **If suspicious:** Don't proceed

**Note:** .onion to .onion connections are encrypted through Tor, even without HTTPS.

---

## Still Have Questions?

### Additional Resources

**Documentation:**
- [Getting Started Guide](GETTING_STARTED.md)
- [Command Reference](COMMAND_REFERENCE.md)
- [Security Guide](SECURITY.md)
- [Architecture Documentation](ARCHITECTURE.md)
- [Contributing Guide](CONTRIBUTING.md)

**External Resources:**
- [Tor Project Documentation](https://www.torproject.org/docs)
- [Tor Project Support](https://support.torproject.org)
- [r/Tor](https://reddit.com/r/Tor)
- [r/onions](https://reddit.com/r/onions)
- [r/darknet](https://reddit.com/r/darknet)

**Get Help:**
1. Search this FAQ
2. Check documentation above
3. Search existing GitHub issues
4. Open new GitHub issue
5. Ask on Reddit communities

---

## Contributing to FAQ

**Found an error or have a question that should be added?**

1. Open GitHub issue with your question
2. Submit pull request to add Q&A
3. Suggest improvements

Help us make this FAQ more useful!

---

**Document Version:** 1.0
**Last Updated:** 2025-11-16
**For:** Darknetlinks Project

**Questions not answered here?** Open an issue on GitHub!
