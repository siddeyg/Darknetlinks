# Security & Safety Guide

⚠️ **CRITICAL: Read this entire document before accessing any .onion links** ⚠️

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Critical Warnings](#critical-warnings)
- [Understanding the Risks](#understanding-the-risks)
- [Tor Browser Security](#tor-browser-security)
- [Safe Browsing Practices](#safe-browsing-practices)
- [Legal Considerations](#legal-considerations)
- [Privacy Protection](#privacy-protection)
- [Scams and Phishing](#scams-and-phishing)
- [Malware Protection](#malware-protection)
- [VPN Usage](#vpn-usage)
- [Operational Security](#operational-security)
- [Emergency Procedures](#emergency-procedures)

---

## Executive Summary

**The dark web is inherently risky.** This document provides essential security guidance, but **no guide can eliminate all risks**. By accessing .onion sites from this collection, you accept:

- ❌ **No guarantees of link safety**
- ❌ **No verification of service legitimacy**
- ❌ **Potential exposure to illegal content**
- ❌ **Risk of malware and exploits**
- ❌ **Possibility of law enforcement monitoring**
- ❌ **Potential legal consequences**

**If you cannot accept these risks, do not proceed.**

---

## Critical Warnings

### ⚠️ Warning 1: Unverified Links

**The repository maintainer explicitly states:**
> "I promise none of these are phishing scams, but in todays world who can you trust ¯\_(ツ)_/¯"

**This means:**
- Links are **not verified** for safety
- Links may be **phishing attempts**
- Links may **contain malware**
- Links may be **law enforcement honeypots**
- Services may be **scams**

**You are responsible for your own verification.**

---

### ⚠️ Warning 2: Illegal Content

Many linked services may:
- Sell illegal goods (drugs, weapons, stolen data)
- Host illegal content
- Facilitate illegal activities
- Violate laws in your jurisdiction

**Accessing these sites may be illegal depending on:**
- Your country's laws
- Your state/province laws
- Your local laws
- Terms of your internet service
- Your employment policies

---

### ⚠️ Warning 3: No Support or Liability

This project provides:
- ❌ No technical support for security issues
- ❌ No legal support if you face consequences
- ❌ No financial support if you're scammed
- ❌ No recourse if links are malicious
- ❌ No responsibility for your actions

**You are completely on your own.**

---

### ⚠️ Warning 4: Persistent Risks

Even with perfect security practices:
- Tor is not 100% anonymous
- Browser exploits exist
- Law enforcement has resources to track users
- "Secure" sites can be compromised
- Your device can be infected
- Your identity can be exposed

**Complete safety is impossible.**

---

## Understanding the Risks

### Technical Risks

**1. Browser Exploits**
- JavaScript vulnerabilities
- CSS-based attacks
- Font rendering exploits
- Image processing vulnerabilities
- Plugin exploits

**Impact:** Remote code execution, deanonymization, device compromise

---

**2. Malware**
- Drive-by downloads
- Malicious file attachments
- Infected documents
- Trojan applications
- Ransomware

**Impact:** System infection, data theft, ransomware, keylogging

---

**3. Traffic Analysis**
- Entry node monitoring
- Exit node snooping
- Timing attacks
- Traffic correlation
- Global adversary attacks

**Impact:** Deanonymization, activity tracking

---

**4. Phishing**
- Fake login pages
- Cloned legitimate sites
- Social engineering
- Trust exploitation

**Impact:** Credential theft, financial loss, identity exposure

---

### Legal Risks

**1. Accessing Illegal Services**
- Viewing illegal content (even accidentally)
- Purchasing illegal goods
- Participating in illegal activities
- Soliciting illegal services

**Consequences:** Criminal charges, prosecution, imprisonment, fines

---

**2. Geographic Restrictions**
- Some countries ban Tor usage
- Some countries ban VPN usage
- Some countries monitor dark web activity
- Some countries have strict internet laws

**High-Risk Countries:**
- China (Tor blocked, VPN restricted)
- Russia (Tor restricted)
- Iran (Tor blocked)
- Turkey (Tor access difficult)
- Belarus, UAE, Syria, Egypt, etc.

---

**3. Regulatory Issues**
- GDPR violations
- Financial regulations (AML, KYC)
- Export controls
- Sanctions violations

---

### Personal Risks

**1. Financial Scams**
- Fake marketplaces
- Exit scams (operator disappears with funds)
- Selective scamming
- Phishing for cryptocurrency

**Impact:** Financial loss with no recourse

---

**2. Identity Exposure**
- Metadata leaks
- Social engineering
- Operational security failures
- Correlation attacks

**Impact:** Real identity revealed, harassment, doxxing

---

**3. Social Consequences**
- Employment termination
- Social stigma
- Relationship damage
- Reputation harm

---

## Tor Browser Security

### Essential Settings

**1. Security Level: Safest**

Settings → Privacy & Security → Security Level → Safest

**What this does:**
- Disables JavaScript on all sites
- Disables some fonts
- Disables video/audio auto-play
- Disables WebGL
- Blocks dangerous features

**Trade-off:** Many sites won't work, but you're much safer

---

**2. Don't Maximize Window**

**Why:** Window size is fingerprinting vector

**How:** Use default window size, resist urge to maximize

---

**3. Never Use Add-ons or Extensions**

**Why:**
- Can break Tor's anonymity
- Introduce vulnerabilities
- Create unique fingerprint

**Exception:** None. Never install extensions in Tor Browser.

---

**4. Disable JavaScript Manually for Unknown Sites**

**How:**
- Click padlock icon → Safest mode, or
- Type `about:config` → search `javascript.enabled` → toggle to false

**When:** Any unfamiliar or suspicious site

---

**5. Never Sign In With Real Credentials**

**Rules:**
- Don't use real name
- Don't use real email
- Don't reuse usernames from regular internet
- Don't provide identifying information

---

**6. Keep Tor Browser Updated**

**Why:** Security patches fix critical vulnerabilities

**How:**
- Check for updates weekly
- Download from official site only: https://www.torproject.org

---

### Advanced Tor Hardening

**1. Use Tor Bridges**

**What:** Obfuscated Tor entry points

**When:**
- Tor is blocked in your country
- You don't want ISP knowing you use Tor
- Added security layer

**How:** Tor Settings → Bridges → Request bridges from torproject.org

---

**2. Use Disposable Circuits**

**What:** New circuit for each site

**How:**
- Onion icon (top left) → "New Circuit for this Site"
- Use frequently for critical sites

---

**3. Verify .onion Addresses**

**How:**
- Check multiple sources
- Verify PGP signatures if provided
- Look for official announcements
- Check community forums (e.g., Dread)

---

**4. Never Download Files**

**Why:**
- Files can contain malware
- Opening files can leak real IP
- PDF/documents can have trackers

**If you must:**
- Use isolated VM
- Use Tails OS
- Never open on host machine

---

## Safe Browsing Practices

### Before Visiting Any Site

1. ✅ **Research the site**
   - Search for reviews
   - Check multiple link sources
   - Look for scam warnings

2. ✅ **Verify the URL**
   - Check against multiple directories
   - Look for official announcements
   - Beware of typosquatting

3. ✅ **Prepare your environment**
   - Close other applications
   - Ensure Tor is working properly
   - Set security level to Safest

4. ✅ **Consider using Tails**
   - Live OS designed for anonymity
   - Leaves no trace
   - Tor integrated
   - Download: https://tails.boum.org

---

### While Browsing

1. ✅ **Assume every site is hostile**
2. ✅ **Don't click unexpected links**
3. ✅ **Don't download anything**
4. ✅ **Don't enable JavaScript unless absolutely necessary**
5. ✅ **Don't enter personal information**
6. ✅ **Don't log in to regular internet accounts**
7. ✅ **Watch for social engineering**
8. ✅ **Exit immediately if something seems wrong**

---

### After Browsing

1. ✅ **Use "New Identity" feature**
   - Onion icon → New Identity
   - Clears state and gets new circuit

2. ✅ **Clear all data**
   - Settings → Privacy & Security → Clear Data

3. ✅ **Close Tor Browser**
   - Don't minimize, actually close

4. ✅ **Consider system reboot**
   - If you visited high-risk sites

---

## Legal Considerations

### Know Your Local Laws

**Research:**
- Is Tor legal in your country?
- Is VPN legal in your country?
- What content is illegal to view?
- What activities are criminalized?
- What are the penalties?

**Resources:**
- Local legal counsel
- Digital rights organizations
- Privacy advocacy groups

---

### Jurisdictional Issues

**Your risk increases if:**
- You're in a country with strict internet laws
- You access content illegal in your jurisdiction
- You participate in illegal marketplaces
- You communicate with criminal organizations
- You download illegal materials

---

### Law Enforcement Capabilities

**Do not underestimate:**
- FBI, DEA, Europol have dark web task forces
- Tor nodes can be monitored
- Major operations have been shut down (AlphaBay, Silk Road, etc.)
- Arrests are common
- Surveillance is sophisticated

**Known tactics:**
- Honeypot sites
- Seized server data analysis
- Blockchain analysis
- Traffic correlation
- Browser exploits (e.g., Operation Torpedo)
- Social engineering

---

### What is (Generally) Legal

✅ **Using Tor Browser** - Legal in most countries
✅ **Browsing .onion sites** - Generally legal
✅ **Accessing privacy services** - Legal (ProtonMail, etc.)
✅ **Reading news/information** - Legal
✅ **Using encrypted communication** - Legal in most countries

---

### What is (Generally) Illegal

❌ **Viewing illegal content** - Illegal everywhere
❌ **Purchasing illegal goods** - Illegal
❌ **Hacking or unauthorized access** - Illegal
❌ **Fraud or identity theft** - Illegal
❌ **Distribution of illegal materials** - Illegal

**When in doubt, assume it's illegal.**

---

## Privacy Protection

### Identity Separation

**Create separate personas:**

1. **Real Life**
   - Real name, email, accounts
   - Never mix with dark web

2. **Regular Internet Pseudonym**
   - Reddit, forums, etc.
   - Not linked to real identity
   - Never use on dark web

3. **Dark Web Persona**
   - Unique username
   - Unique email (if needed)
   - No connection to other personas
   - Disposable

**Never link these personas.**

---

### Operational Security (OpSec) Rules

1. **Never share personal information**
   - Real name, location, birthday, workplace, etc.

2. **Never reuse usernames**
   - Don't use same username as regular internet

3. **Never use real email**
   - Create dark web-only email on .onion service

4. **Never log in to regular accounts**
   - Facebook, Gmail, Amazon - NEVER via Tor

5. **Never post identifying details**
   - Writing style can identify you
   - Metadata in files identifies you
   - Timestamps reveal timezone

6. **Never use Tor and regular browser simultaneously**
   - Don't access same sites in both
   - Easy to correlate activity

---

### Device Security

**Best Practice: Dedicated Device**
- Use separate computer for dark web browsing
- Never used for regular internet
- No personal data stored
- Preferably air-gapped when not in use

**Alternative: Tails OS**
- Boots from USB
- Leaves no trace on computer
- Tor integrated
- Amnesia mode

**Minimum: Isolated VM**
- Virtual machine for Tor browsing
- No shared folders
- No clipboard sharing
- Snapshot and restore after each session

---

## Scams and Phishing

### Common Scam Types

**1. Market Exit Scams**
- Marketplace accepts deposits
- Operator disappears with all funds
- No warning, total loss

**Examples:** Silk Road 2.0, Evolution Market, others

**Protection:** Never keep funds in marketplace wallets

---

**2. Phishing Sites**
- Fake clone of legitimate site
- Steals login credentials
- Steals cryptocurrency

**How to spot:**
- Slightly different .onion address
- Typos in domain
- Poor quality clone
- Requests unusual information

**Protection:** Verify URLs from multiple sources

---

**3. Selective Scamming**
- Marketplace vendor builds reputation
- Selectively scams some customers
- Maintains enough legitimate business to continue

**Protection:** Escrow, small test orders, research vendors

---

**4. Fake Services**
- Advertise hitmen, hackers, illegal services
- All payment upfront
- Never deliver
- Pure scam

**Reality:** Most "hitman" and "hacker for hire" sites are scams

**Protection:** Don't use illegal services (duh)

---

### Red Flags

🚩 **Urgent time pressure** - "Act now or deal expires"
🚩 **Too good to be true** - Unrealistic prices or promises
🚩 **No escrow** - Require payment before delivery
🚩 **Poor English** - Obvious translation or grammar issues
🚩 **Requests personal info** - Real name, address beyond necessary
🚩 **New vendor with no feedback** - No reputation history
🚩 **Inconsistent information** - Details don't add up
🚩 **Requires payment via irreversible method** - Cryptocurrency only, no escrow

---

### Verification Methods

✅ **Check multiple sources**
- Link appears on multiple directories
- Community vouches for it
- Official announcement

✅ **Look for PGP signatures**
- Legitimate services often sign their .onion addresses
- Verify signature against public key

✅ **Check forums**
- Dread (dark web Reddit)
- DNM subreddit
- Other communities

✅ **Test with small amount**
- If it's a market, start with tiny purchase
- Build trust gradually

---

## Malware Protection

### Infection Vectors

1. **Malicious JavaScript**
   - Exploits browser vulnerabilities
   - Runs in context of Tor Browser
   - Can deanonymize or infect

**Protection:** Disable JavaScript (Safest mode)

---

2. **Malicious Files**
   - PDFs with exploits
   - Office documents with macros
   - Images with malformed headers
   - Executables

**Protection:** Don't download anything

---

3. **Drive-by Downloads**
   - Automatic download without user action
   - Exploits browser vulnerabilities

**Protection:** Keep Tor Browser updated, Safest mode

---

### Malware Protection Layers

**Layer 1: Tor Browser Security Settings**
- Safest mode enabled
- JavaScript disabled by default

**Layer 2: Operating System**
- Keep OS updated
- Use Linux (more secure than Windows)
- Consider Tails or Whonix

**Layer 3: Antivirus/Antimalware**
- Keep updated
- Full system scans regularly
- Real-time protection enabled

**Layer 4: Network Isolation**
- VM or separate machine
- Firewall rules
- No file sharing with host

**Layer 5: Behavioral**
- Don't download files
- Don't enable JavaScript
- Don't visit sketchy sites

---

## VPN Usage

### The VPN Debate

**Arguments FOR using VPN with Tor:**
✅ Hides Tor usage from ISP
✅ Prevents ISP knowing you use Tor
✅ If Tor is compromised, VPN is secondary layer

**Arguments AGAINST using VPN with Tor:**
❌ VPN provider knows you use Tor
❌ VPN provider can log activity
❌ VPN can reduce anonymity (fewer users)
❌ VPN can slow down already-slow Tor
❌ Tor alone is sufficient for anonymity

---

### Recommended Approach

**For most users:**
- **Tor alone is sufficient**
- VPN adds complexity without much benefit

**When to use VPN:**
- Tor is blocked in your country (use VPN to access Tor)
- You don't want ISP knowing you use Tor
- Your threat model requires it

---

### VPN Configuration

**If you use VPN with Tor:**

**Option 1: VPN → Tor (Recommended)**
```
You → VPN → Tor → Internet
```
- VPN sees you use Tor, but not what you do
- Exit node doesn't know your real IP
- ISP sees VPN, not Tor

**Option 2: Tor → VPN (Advanced)**
```
You → Tor → VPN → Internet
```
- VPN sees Tor exit node, not your IP
- ISP sees Tor usage
- Complex to configure
- Breaks .onion access

**Most users should use Option 1 if using VPN at all.**

---

### VPN Provider Selection

**Requirements:**
✅ No logs policy (verified)
✅ Based in privacy-friendly jurisdiction
✅ Accepts cryptocurrency
✅ Doesn't require personal information
✅ Good reputation
✅ Tor-friendly

**Recommended research:**
- PrivacyTools.io
- r/VPN wiki
- Independent reviews

**Never trust VPN:**
- Based in Five Eyes countries (US, UK, CA, AU, NZ)
- Requiring personal info
- Logging traffic
- Free VPNs

---

## Operational Security

### Communication Security

**Email:**
- Use .onion email services only
- ProtonMail onion address
- Never use real email

**Messaging:**
- Use Tor-compatible encrypted messaging
- Signal over Tor (Android only)
- Ricochet (Tor-native IM)
- Never use Facebook Messenger, WhatsApp, etc.

**Forums:**
- Create dark web-only accounts
- Never link to regular internet persona
- Assume all communications monitored

---

### Financial Security

**Cryptocurrency:**
- Bitcoin is **not anonymous** (pseudonymous)
- Use Monero for better privacy
- Use mixers/tumblers for Bitcoin (CoinJoin, Wasabi, etc.)
- Never send from exchange to dark web service directly
- Use fresh addresses

**Wallet Security:**
- Use hardware wallet
- Never reuse addresses
- Run own node
- Use Tor for all cryptocurrency transactions

---

### Physical Security

**Your Computer:**
- Full disk encryption (required)
- Strong password/passphrase
- Auto-lock after inactivity
- Secure boot if possible

**Your Location:**
- Avoid home network for illegal activity
- Public WiFi (with VPN/Tor) adds distance
- Never visit physical locations related to dark web services

**Your Devices:**
- Don't discuss dark web activity on phone/email
- Assume phone is compromised
- Keep dark web device separate

---

## Emergency Procedures

### If You Think You're Compromised

**Immediate Actions:**

1. **Disconnect from internet** (pull ethernet, disable WiFi)
2. **Power off computer** (hard shutdown)
3. **Do not turn back on** until you've assessed

**Assessment:**
4. Boot from Tails USB or Linux live CD
5. Run antivirus/antimalware scan
6. Check for rootkits
7. Review firewall logs
8. Check system logs for anomalies

**Recovery:**
9. **Assume system is compromised**
10. **Wipe and reinstall OS** (only safe option)
11. **Change all passwords** from different device
12. **Monitor accounts** for unauthorized access

---

### If You Receive Law Enforcement Contact

**Do:**
✅ Remain silent (right to remain silent)
✅ Request lawyer immediately
✅ Provide no information
✅ Comply with lawful orders only
✅ Document everything

**Don't:**
❌ Answer questions without lawyer
❌ Consent to searches
❌ Make statements
❌ Volunteer information
❌ Try to explain yourself

**Legal Defense:**
- Consult lawyer specializing in cybercrime/digital privacy
- Organizations like EFF can provide guidance
- Lawyer should have experience with Tor-related cases

---

### If You're Scammed

**Reality Check:**
- No recourse for illegal transactions
- Cannot report to police
- Funds are gone
- Learn from it

**What you can do:**
- Report on dark web forums (Dread, etc.)
- Warn others
- Leave negative feedback if marketplace allows
- Move on

---

## Conclusion

Using the dark web is inherently risky. No amount of security practice can eliminate all risk.

### Risk Levels by Activity

**Low Risk:**
- Browsing ProtonMail
- Reading news sites
- Using search engines
- Accessing privacy tools

**Medium Risk:**
- Browsing marketplaces (no purchases)
- Participating in forums
- Downloading files from trusted sources

**High Risk:**
- Making purchases from marketplaces
- Engaging in illegal activities
- Downloading files from untrusted sources
- Accessing illegal content

**Extreme Risk:**
- Hosting services
- Operating marketplaces
- Large-scale illegal activities
- Targeted by law enforcement

---

### Final Recommendations

1. **Don't be stupid**
2. **If it feels wrong, it probably is**
3. **When in doubt, don't**
4. **Assume everything is compromised**
5. **Trust no one**
6. **Read r/darknet for current threats and scams**
7. **Stay updated on Tor vulnerabilities**
8. **Minimize your dark web footprint**

---

### Resources

**Official Tor Resources:**
- Tor Project: https://www.torproject.org
- Tor Security: https://support.torproject.org

**Privacy & Security:**
- EFF Surveillance Self-Defense: https://ssd.eff.org
- PrivacyTools.io: https://www.privacytools.io
- PRISM Break: https://prism-break.org

**Dark Web Communities:**
- r/darknet (Reddit)
- r/onions (Reddit)
- r/Tor (Reddit)
- Dread (dark web forum)

**Legal Resources:**
- Electronic Frontier Foundation: https://www.eff.org
- Local legal aid organizations

---

⚠️ **Remember: This guide does not guarantee your safety. You are responsible for your own actions and their consequences.** ⚠️

---

**Document Version:** 1.0
**Last Updated:** 2025-11-16
**For:** Darknetlinks Project Security Guidance
