# Getting Started with Darknetlinks

Welcome to Darknetlinks! This guide will help you understand what this project is and how to use it safely and effectively.

---

## What is Darknetlinks?

**Darknetlinks** is a curated collection of Tor hidden service addresses (.onion URLs). It serves as a reference list of dark web sites across various categories including:

- Email services
- Search engines
- Marketplaces
- Forums and communities
- File hosting
- Cryptocurrency services
- And more...

**Important:** This is a static reference document - there's no application to install or code to run. You simply read the link collection and use Tor Browser to access the sites.

---

## Prerequisites

Before using Darknetlinks, you'll need:

### 1. Tor Browser (Required)

.onion addresses only work through the Tor network.

**Download:** https://www.torproject.org/download/

**Installation:**
- **Windows/Mac:** Download and run installer
- **Linux:** Download, extract, and run `start-tor-browser.desktop`

**Verification:** Ensure Tor Browser connects successfully to the Tor network before accessing any links.

### 2. Git (Optional, for contributing)

**Check if installed:**
```bash
git --version
```

**Install if needed:**
- **Ubuntu/Debian:** `sudo apt install git`
- **macOS:** `brew install git` or install Xcode Command Line Tools
- **Windows:** Download from https://git-scm.com/

### 3. Basic Command Line Knowledge (Optional)

Helpful for:
- Cloning the repository
- Searching links
- Contributing via Git

---

## Safety First!

⚠️ **READ THIS BEFORE ACCESSING ANY LINKS** ⚠️

### Critical Warnings

1. **Unverified Links** - The repository owner acknowledges they cannot guarantee link safety
2. **Potential Scams** - Many dark web sites are phishing attempts or scams
3. **Illegal Content** - Some linked services may be illegal in your jurisdiction
4. **Malware Risk** - Dark web sites may attempt to compromise your system
5. **Law Enforcement** - Some sites may be honeypots or monitored

### Safety Recommendations

✅ **DO:**
- Use Tor Browser exclusively for .onion sites
- Keep Tor Browser updated
- Use highest security settings in Tor Browser
- Research a site before visiting
- Use a VPN (controversial - see [SECURITY.md](SECURITY.md))
- Keep antivirus updated
- Use a dedicated machine if possible

❌ **DON'T:**
- Access .onion sites in regular browsers
- Download files from untrusted sources
- Provide personal information
- Use your real identity
- Enable JavaScript on unknown sites
- Click suspicious links
- Trust marketplaces with cryptocurrency without research

**For more details, see [SECURITY.md](SECURITY.md)**

---

## Quick Start

### Method 1: View on GitHub (Easiest)

1. Go to the repository on GitHub
2. Click on `README.md`
3. Browse the link collection
4. Copy any URL you want to visit
5. Paste into Tor Browser

**Time:** 2 minutes

---

### Method 2: Clone Repository (Recommended)

**Step 1: Clone the repository**
```bash
git clone https://github.com/username/Darknetlinks.git
cd Darknetlinks
```

**Step 2: View the links**
```bash
cat README.md
# or
less README.md
```

**Step 3: Search for specific services**
```bash
# Find email services
grep -i email README.md

# Find marketplaces
grep -i market README.md

# Find search engines
grep -i search README.md
```

**Step 4: Copy a link and use in Tor Browser**

**Time:** 5-10 minutes

---

### Method 3: Download ZIP (No Git Required)

1. Go to the repository on GitHub
2. Click green "Code" button
3. Select "Download ZIP"
4. Extract the ZIP file
5. Open `README.md` in any text editor

**Time:** 3 minutes

---

## Using the Links

### Step-by-Step Process

**1. Start Tor Browser**
```bash
# Linux
tor-browser

# macOS
open -a "Tor Browser"

# Windows - double-click Tor Browser icon
```

**2. Wait for Tor to connect**
- You'll see "Connected to Tor Network" message
- Browser will open to a start page

**3. Find a link in README.md**

Example entry:
```
- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
```

**4. Copy the .onion URL**
- Select the entire URL (starting with `http://`)
- Copy to clipboard (Ctrl+C or Cmd+C)

**5. Paste into Tor Browser address bar**
- Click the address bar in Tor Browser
- Paste the URL (Ctrl+V or Cmd+V)
- Press Enter

**6. Wait for the site to load**
- .onion sites are often slower than regular websites
- Be patient - may take 10-60 seconds

**7. Verify the site looks legitimate**
- Check for correct branding
- Look for signs of phishing
- When in doubt, don't proceed

---

## Searching the Link Collection

### Basic Search

**Find all email services:**
```bash
grep -i email README.md
```

**Find all marketplaces:**
```bash
grep -i market README.md
```

**Find specific service by name:**
```bash
grep "ProtonMail" README.md
```

### Advanced Search

**Case-insensitive search with line numbers:**
```bash
grep -in "forum" README.md
```

**Search for multiple terms:**
```bash
grep -iE "email|mail|message" README.md
```

**Count how many links match:**
```bash
grep -ic "search" README.md
```

**Extract all .onion URLs:**
```bash
grep -oE "http://[a-z0-9]{16,56}\.onion" README.md
```

For more search commands, see [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)

---

## Understanding .onion Addresses

### What is a .onion address?

- Special top-level domain for Tor hidden services
- Not accessible via regular internet
- Requires Tor Browser or Tor network connection
- Provides anonymity for both server and client

### Two Types of .onion Addresses

**V2 (Deprecated - 16 characters):**
```
http://example1234567.onion
```
- Shorter addresses (16 random characters)
- Less secure (being phased out)
- May stop working soon

**V3 (Current - 56 characters):**
```
http://example1234567890abcdefghijklmnopqrstuvwxyz123456.onion
```
- Longer addresses (56 random characters)
- More secure encryption
- Recommended format

### Can I trust a .onion site?

**Short answer:** Not automatically.

**Verification methods:**
1. **Check multiple sources** - Does the URL appear on trusted directories?
2. **Look for official announcements** - Did the service announce this address?
3. **Check PGP signatures** - Some services sign their addresses
4. **Community verification** - Is the link verified on forums like Dread?
5. **Test cautiously** - Visit with maximum security settings first

---

## Keeping Your Copy Updated

If you cloned the repository, update it regularly to get new links:

```bash
# Navigate to repository directory
cd /path/to/Darknetlinks

# Pull latest changes
git pull

# View what changed
git log -5
```

**Recommended frequency:** Weekly or before looking for new services

---

## Common Use Cases

### Use Case 1: Finding Secure Email

```bash
# Search for email services
grep -i email README.md

# Output shows options like:
# - [ProtonMail] http://protonmail...onion
# - [Elude Email] http://elude...onion

# Copy desired URL to Tor Browser
```

### Use Case 2: Finding Dark Web Search Engines

```bash
# Search for search engines
grep -iE "search|engine" README.md

# Output shows:
# - [Torch] http://torch...onion
# - [Candle] http://candle...onion

# Use these to discover more .onion sites
```

### Use Case 3: Finding Forums

```bash
# Search for discussion forums
grep -i forum README.md

# Output shows various forums
# Visit in Tor Browser to participate
```

---

## Contributing New Links

Found a good .onion site not in the list? Contribute it!

### Quick Contribution Guide

**1. Fork the repository** (via GitHub web interface)

**2. Clone your fork**
```bash
git clone https://github.com/YOUR_USERNAME/Darknetlinks.git
cd Darknetlinks
```

**3. Create a new branch**
```bash
git checkout -b add-new-service
```

**4. Edit README.md**
```bash
nano README.md  # or your preferred editor
```

Add your link in this format:
```
- [Service Name] http://example.onion
```

**5. Commit your changes**
```bash
git add README.md
git commit -m "Add [Service Name] onion link"
```

**6. Push to your fork**
```bash
git push -u origin add-new-service
```

**7. Create Pull Request** (via GitHub web interface)

For detailed instructions, see [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Troubleshooting

### Tor Browser Won't Connect

**Problem:** Tor Browser can't establish connection

**Solutions:**
1. Check your internet connection
2. Try using a bridge (Tor Settings → Bridges)
3. Check if Tor is blocked in your country
4. Restart Tor Browser
5. Try a different network

### .onion Site Won't Load

**Problem:** Site times out or shows error

**Possible causes:**
1. **Site is down** - Many dark web sites are unreliable
2. **Slow connection** - .onion sites are inherently slower
3. **Wrong URL** - Double-check you copied it correctly
4. **Site moved** - May have new address
5. **Tor circuit issue** - Try "New Circuit" in Tor Browser

**Solutions:**
- Wait longer (up to 60 seconds)
- Click "New Circuit for this Site" in Tor Browser
- Try again later
- Check if others report site is down
- Verify URL is correct

### Repository Clone Failed

**Problem:** `git clone` gives error

**Solutions:**
```bash
# Try HTTPS instead of SSH
git clone https://github.com/username/Darknetlinks.git

# Check git is installed
git --version

# Check internet connection
ping github.com
```

### Can't Find What I'm Looking For

**Problem:** Can't locate specific type of service

**Solutions:**
1. **Use better search terms:**
   ```bash
   # Try variations
   grep -iE "email|mail|message" README.md
   ```

2. **Browse entire file:**
   ```bash
   less README.md
   # Use / to search within less
   ```

3. **Check if service exists:**
   - Not all dark web services are in this list
   - List is community-maintained
   - Consider contributing if you find new services

---

## Best Practices

### For Browsing

1. **Always use Tor Browser** - Never regular browsers
2. **Use Security Level: Safest** - In Tor Browser settings
3. **Don't maximize window** - Prevents fingerprinting
4. **Disable JavaScript** - On unknown sites (Safest mode does this)
5. **Don't log in with real identity** - Use pseudonyms only
6. **Don't download files** - Unless absolutely necessary and trusted
7. **Clear cookies regularly** - Use New Identity feature

### For Searching

1. **Use specific keywords** - Better results
2. **Try variations** - "email" vs "mail"
3. **Use case-insensitive search** - `grep -i`
4. **Save useful searches** - Create aliases or scripts

### For Contributing

1. **Verify links work** - Test before submitting
2. **Use descriptive names** - Clear service descriptions
3. **Follow format** - Match existing entry style
4. **One service per commit** - Easier to review
5. **Write clear commit messages** - Explain what you added

---

## Next Steps

Now that you understand the basics:

1. **Read [SECURITY.md](SECURITY.md)** - Understand risks thoroughly
2. **Browse README.md** - See what services are available
3. **Set up Tor Browser** - Configure security settings
4. **Try a safe site first** - Start with ProtonMail or a search engine
5. **Learn Git** - If you want to contribute (see [COMMAND_REFERENCE.md](COMMAND_REFERENCE.md))
6. **Join the community** - Consider contributing new links

---

## Frequently Asked Questions

**Q: Is this legal?**
A: The repository itself is legal - it's just a list of URLs. However, some linked services may be illegal in your jurisdiction. See [SECURITY.md](SECURITY.md)

**Q: Are these links safe?**
A: No guarantees. The maintainer cannot verify safety. Proceed with caution.

**Q: Do I need a VPN?**
A: Debated. Tor alone provides anonymity. VPNs can help or hurt. See [SECURITY.md](SECURITY.md)

**Q: Why are .onion sites so slow?**
A: Traffic routes through multiple Tor relays for anonymity, adding latency.

**Q: Can I use these links in Chrome/Firefox?**
A: No. Must use Tor Browser.

**Q: How do I know if a link is a scam?**
A: You often don't. Research thoroughly, never trust blindly. See [SECURITY.md](SECURITY.md)

**Q: Site won't load - is it dead?**
A: Possibly. Dark web sites go offline frequently. Try later or search for updated address.

**Q: Can I add my own .onion site?**
A: Yes! See [CONTRIBUTING.md](CONTRIBUTING.md)

For more FAQs, see [FAQ.md](FAQ.md)

---

## Getting Help

### Documentation Resources

- **[FAQ.md](FAQ.md)** - Frequently asked questions
- **[COMMAND_REFERENCE.md](COMMAND_REFERENCE.md)** - All commands explained
- **[SECURITY.md](SECURITY.md)** - Security guidelines
- **[CONTRIBUTING.md](CONTRIBUTING.md)** - Contribution guide

### External Resources

- **Tor Project:** https://www.torproject.org
- **Tor Manual:** https://2019.www.torproject.org/docs/tor-manual.html
- **Dark Web Safety Guides:** Search engines or security blogs

### Community Support

- Open an issue on GitHub
- Check existing issues for similar problems
- Contribute improvements to documentation

---

## Summary

**Darknetlinks is:**
- A curated list of .onion URLs
- Free and open source
- Community-maintained
- Simple to use

**To use it:**
1. Get Tor Browser
2. Read README.md
3. Copy .onion URL
4. Paste in Tor Browser
5. Browse safely

**Remember:**
- ⚠️ Read [SECURITY.md](SECURITY.md) first
- 🔍 Verify before trusting
- 🤝 Contribute back if helpful
- 🛡️ Stay safe and anonymous

---

**Ready to start?** Open Tor Browser and explore!

**Need more info?** Check [SECURITY.md](SECURITY.md) next.

**Want to contribute?** See [CONTRIBUTING.md](CONTRIBUTING.md).

---

**Document Version:** 1.0
**Last Updated:** 2025-11-16
**For:** Darknetlinks Project
