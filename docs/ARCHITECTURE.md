# Architecture Documentation

Technical documentation of the Darknetlinks project structure, design decisions, and implementation details.

---

## Overview

Darknetlinks is a **documentation-only repository** with a minimalist architecture focused on simplicity and maintainability. It contains no executable code, serving purely as a curated reference list of Tor hidden service addresses.

---

## Project Classification

| Attribute | Specification |
|-----------|---------------|
| **Type** | Static Reference Repository |
| **Architecture** | Flat File Structure |
| **Data Storage** | Markdown Text File |
| **Version Control** | Git |
| **Hosting** | GitHub |
| **Deployment** | None (static content) |
| **Runtime** | None |
| **Build Process** | None |
| **Dependencies** | None |

---

## Directory Structure

### Current Structure (v1.0)

```
Darknetlinks/
├── .git/                    # Git repository metadata
│   ├── objects/            # Git object database
│   ├── refs/               # Git references
│   ├── hooks/              # Git hooks
│   └── config              # Repository configuration
├── README.md               # Main data file (11.6 KB)
├── claude.md               # AI analysis document
└── docs/                   # Documentation directory
    ├── INDEX.md           # Documentation index
    ├── COMMAND_REFERENCE.md
    ├── GETTING_STARTED.md
    ├── ARCHITECTURE.md    # This file
    ├── SECURITY.md
    ├── CONTRIBUTING.md
    └── FAQ.md
```

**Total Size:** ~302 KB (including .git metadata)

### File Details

#### README.md
- **Purpose:** Primary data storage
- **Format:** UTF-8 Markdown
- **Size:** 11,642 bytes
- **Lines:** 199
- **Encoding:** UTF-8 Unicode text
- **Structure:** Unstructured bullet list
- **Content:** ~187 .onion URLs with descriptions

#### .git/
- **Purpose:** Version control metadata
- **Size:** ~290 KB
- **Contains:** Commit history, branches, configuration

---

## Data Architecture

### Current Data Model

**Format:** Unstructured Markdown

```markdown
# Heading
Introduction paragraph

- [Service Description] http://hash.onion
- [Service Description] http://hash.onion
...
```

**Schema (Implicit):**
- Service name/description (free text)
- URL (.onion address)
- No categories
- No metadata (dates, status, verification)
- No relationships

### Data Characteristics

| Characteristic | Value |
|----------------|-------|
| **Format** | Plain text (Markdown) |
| **Structure** | Unstructured list |
| **Encoding** | UTF-8 |
| **Line Endings** | Unix (LF) |
| **Size** | ~11 KB |
| **Entry Count** | ~187 links |
| **Duplicates** | None observed |
| **Categories** | Mixed/unsorted |

### Link Entry Pattern

**Regex Pattern:**
```regex
^- \[([^\]]+)\] (http://[a-z2-7]{16}\.onion|http://[a-z2-7]{56}\.onion)(/[^ ]*)?$
```

**Components:**
1. Bullet point: `-`
2. Description: `[...]`
3. URL: `.onion address`

**Example:**
```
- [ProtonMail] http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
  ^           ^                                                                      ^
  Bullet      Description                                                            URL
```

---

## Proposed Data Structures

### Option 1: Structured Markdown

```markdown
## Email Services

### ProtonMail
- **URL:** http://protonmail...onion
- **Status:** Active (verified 2025-11-16)
- **Description:** Encrypted email service
- **Category:** Email
- **Security:** High

### Elude
- **URL:** http://elude...onion
- **Status:** Unknown
- **Description:** Anonymous email
- **Category:** Email
```

**Pros:**
- Still human-readable
- Better organization
- Metadata included
- Easy to maintain

**Cons:**
- More verbose
- Harder to parse programmatically
- More complex structure

---

### Option 2: JSON Structure

```json
{
  "links": [
    {
      "id": "protonmail-001",
      "name": "ProtonMail",
      "url": "http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion",
      "category": "email",
      "description": "Secure encrypted email service",
      "verified": "2025-11-16",
      "status": "online",
      "security_level": "high",
      "tags": ["email", "encryption", "privacy"]
    },
    {
      "id": "torch-001",
      "name": "Torch",
      "url": "http://torch...onion",
      "category": "search",
      "description": "Dark web search engine",
      "verified": "2025-11-15",
      "status": "online",
      "security_level": "medium",
      "tags": ["search", "index"]
    }
  ],
  "categories": ["email", "search", "marketplace", "forum", "hosting"],
  "version": "1.0",
  "updated": "2025-11-16"
}
```

**Pros:**
- Structured data
- Easy to parse
- Enables programmatic access
- Supports validation
- Better for APIs

**Cons:**
- Not human-friendly
- Requires tools to edit
- More complex
- Larger file size

---

### Option 3: YAML Structure

```yaml
version: "1.0"
updated: "2025-11-16"

categories:
  email:
    - name: ProtonMail
      url: http://protonmailrmez3lotccipshtkleegetolb73fuirgj7r4o4vfu7ozyd.onion
      description: Secure encrypted email
      verified: 2025-11-16
      status: online

  search:
    - name: Torch
      url: http://torch...onion
      description: Dark web search engine
      verified: 2025-11-15
      status: online
```

**Pros:**
- More readable than JSON
- Still structured
- Supports comments
- Easy to edit manually

**Cons:**
- Requires YAML parser
- Indentation-sensitive
- Less universal than JSON

---

### Option 4: SQLite Database

```sql
CREATE TABLE links (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    url TEXT UNIQUE NOT NULL,
    category TEXT,
    description TEXT,
    verified_date DATE,
    status TEXT,
    security_level TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);

CREATE TABLE categories (
    id INTEGER PRIMARY KEY,
    name TEXT UNIQUE NOT NULL,
    description TEXT
);

CREATE TABLE tags (
    id INTEGER PRIMARY KEY,
    link_id INTEGER,
    tag TEXT,
    FOREIGN KEY (link_id) REFERENCES links(id)
);
```

**Pros:**
- Relational data
- Fast queries
- Indexes for performance
- ACID compliance
- Supports complex relationships

**Cons:**
- Binary format (not git-friendly)
- Requires database tools
- Overkill for current scale
- Merge conflicts difficult

---

## Architecture Decisions

### Decision 1: Single File vs. Multiple Files

**Current:** Single file (README.md)

**Rationale:**
- Simple to navigate
- Easy to search
- Low maintenance
- No organization overhead

**Future Consideration:** Split when:
- File exceeds 1000 links
- Performance issues emerge
- Need better categorization

**Proposed Structure:**
```
Darknetlinks/
├── README.md (index)
├── categories/
│   ├── email.md
│   ├── marketplaces.md
│   ├── forums.md
│   ├── search.md
│   └── misc.md
```

---

### Decision 2: Plain Text vs. Structured Data

**Current:** Plain text Markdown

**Rationale:**
- Human-readable
- Git-friendly
- No tooling required
- Easy contributions
- Universal access

**Future Consideration:** Structured format when:
- Need programmatic access
- Building web interface
- Implementing validation
- Adding automated checks

---

### Decision 3: No Automation vs. Automated Checks

**Current:** No automation

**Rationale:**
- Simple to maintain
- No infrastructure needed
- No runtime dependencies
- Manual curation quality

**Future Consideration:** Add automation for:
- Link availability checking
- Dead link removal
- Duplicate detection
- Format validation

**Proposed Tool Stack:**
```
Python/Bash script → Tor connection → curl/requests
                   ↓
              Check status
                   ↓
          Update link status
                   ↓
         Generate reports
```

---

### Decision 4: GitHub vs. Self-Hosted

**Current:** GitHub-hosted

**Rationale:**
- Free hosting
- Built-in version control
- Community familiar with platform
- Pull request workflow
- Visibility and discoverability

**Alternatives Considered:**
- GitLab: Similar to GitHub
- Self-hosted Git: More control, more overhead
- Dark web hosting: Harder to access, more anonymous

---

## Scalability Considerations

### Current Capacity

**Sustainable Load:**
- File size: Up to ~100 KB (1000+ links)
- GitHub: No issues
- Git: Performs well
- Manual maintenance: Manageable

**Bottlenecks:**
- Manual curation effort
- No automated validation
- Single contributor dependency
- Unstructured format limits programmatic use

---

### Scaling Scenarios

#### Scenario 1: 500 Links (Current × 2.5)

**Impact:**
- File size: ~30 KB
- Still manageable
- No architecture changes needed

**Actions Required:**
- None

---

#### Scenario 2: 1,000 Links (Current × 5)

**Impact:**
- File size: ~60 KB
- Harder to navigate
- Manual maintenance burden increases

**Actions Required:**
- Consider categorization
- Add table of contents
- Improve search documentation

**Proposed Changes:**
```markdown
# Darknetlinks

## Table of Contents
- [Email Services](#email-services)
- [Marketplaces](#marketplaces)
- [Forums](#forums)
...

## Email Services
- [ProtonMail] http://...
...
```

---

#### Scenario 3: 5,000 Links (Current × 25)

**Impact:**
- File size: ~300 KB
- Unwieldy single file
- Git performance issues possible
- Navigation difficult

**Actions Required:**
- **Split into multiple files** (required)
- **Add structured data** (recommended)
- **Build index/search tool** (optional)

**Proposed Architecture:**
```
Darknetlinks/
├── README.md (index + top links)
├── data/
│   └── links.json (structured data)
├── categories/
│   ├── email.md
│   ├── marketplaces.md
│   └── [...]
└── tools/
    └── search.py (search utility)
```

---

#### Scenario 4: 10,000+ Links (Enterprise Scale)

**Impact:**
- Cannot maintain in flat files
- Need database
- Web interface essential
- Automated tools required

**Actions Required:**
- **Database backend** (PostgreSQL/SQLite)
- **API layer** (REST API)
- **Web frontend** (React/Vue.js)
- **Automated link checking**
- **User authentication** (for contributions)

**Proposed Architecture:**
```
Darknetlinks/
├── backend/
│   ├── api/           # REST API
│   ├── database/      # DB migrations
│   ├── workers/       # Link checking
│   └── config/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── data/
│   └── darknetlinks.db (SQLite)
└── docs/
```

**Tech Stack:**
- **Backend:** Python (Flask/FastAPI) or Node.js (Express)
- **Database:** PostgreSQL or SQLite
- **Frontend:** React + TypeScript
- **Worker:** Python + stem (Tor library)
- **Hosting:** Self-hosted or cloud

---

## Performance Analysis

### Current Performance

| Operation | Time | Notes |
|-----------|------|-------|
| Clone repository | ~2 seconds | Over broadband |
| Open README.md | Instant | 11 KB file |
| Search (grep) | <0.1 seconds | 199 lines |
| Git pull | <1 second | Small changes |
| GitHub web view | <2 seconds | Static page |

**Bottleneck:** None at current scale

---

### Future Performance Considerations

**At 1,000 links (60 KB):**
- Grep: Still instant
- Git: No issues
- Editor load: Instant
- **Bottleneck:** Manual navigation

**At 5,000 links (300 KB):**
- Grep: Still fast (<0.5s)
- Git: Minor slowdown
- Editor load: Slight delay
- **Bottleneck:** File size, organization

**At 10,000+ links:**
- Grep: Noticeable delay (1-2s)
- Git: Slow diffs
- Editor: Laggy
- **Bottleneck:** Architecture (need database)

---

## Technology Stack

### Current Stack

**Core:**
- Git (version control)
- Markdown (data format)
- GitHub (hosting)

**User Tools:**
- Text editor (viewing/editing)
- Command line (searching)
- Web browser (GitHub UI)
- Tor Browser (link access)

**Developer Tools:**
- Git CLI
- Any text editor
- grep/ack/ag (searching)

**Infrastructure:**
- None (static files only)

---

### Proposed Stack (Future)

**For Automated Checking:**
- **Language:** Python 3.9+
- **Tor Interface:** stem library
- **HTTP Client:** requests + PySocks
- **Scheduler:** cron or GitHub Actions
- **Testing:** pytest

**For Web Interface:**
- **Backend:** FastAPI (Python) or Express (Node.js)
- **Database:** PostgreSQL or SQLite
- **Frontend:** React + TypeScript
- **State Management:** Redux or Context API
- **UI Framework:** Tailwind CSS
- **Build Tool:** Vite
- **Deployment:** Docker containers

**For API:**
- **Protocol:** REST
- **Format:** JSON
- **Docs:** OpenAPI/Swagger
- **Auth:** API keys or OAuth
- **Rate Limiting:** Redis

---

## Security Architecture

### Current Security

**Version Control:**
- Git integrity checking
- Signed commits (optional)
- Branch protection (recommended)

**Content:**
- No executable code = no code vulnerabilities
- Static content = no runtime attacks
- Public repository = transparent

**Risks:**
- Malicious link additions
- Phishing URLs disguised as legitimate
- No verification process

**Mitigations:**
- Code review for PRs
- Community verification
- Maintainer approval required

---

### Future Security Considerations

**If adding automation:**
- Secure Tor connection
- API key management
- Input validation
- Rate limiting
- DDoS protection

**If adding database:**
- SQL injection prevention
- Encrypted storage
- Access controls
- Backup strategy

**If adding web interface:**
- XSS prevention
- CSRF protection
- Content Security Policy
- HTTPS enforcement
- Authentication/authorization

---

## Development Workflow

### Current Workflow

```
Contributor                  Maintainer
     |                            |
     | 1. Fork repo              |
     |-------------------------->|
     |                            |
     | 2. Clone fork             |
     | 3. Create branch          |
     | 4. Edit README.md         |
     | 5. Commit changes         |
     | 6. Push to fork           |
     |                            |
     | 7. Create PR              |
     |-------------------------->|
     |                            |
     |                            | 8. Review PR
     |                            | 9. Check links
     |                            | 10. Test format
     |                            |
     |                            | 11. Merge PR
     |<--------------------------|
     |                            |
     | 12. Update fork           |
     |                            |
```

**Cycle Time:**
- Contributor: 5-15 minutes
- Review: 1-24 hours
- Total: Same day to few days

---

### Proposed Workflow (With Automation)

```
Contributor                  CI/CD                   Maintainer
     |                         |                           |
     | 1. Submit PR           |                           |
     |----------------------->|                           |
     |                         | 2. Run tests             |
     |                         | 3. Validate format       |
     |                         | 4. Check duplicate URLs  |
     |                         | 5. Test link reachability|
     |                         |                           |
     |                         | 6. Report results        |
     |                         |-------------------------->|
     |                         |                           |
     |                         |                           | 7. Review
     |                         |                           | 8. Merge
     |<----------------------------------------------------|
     |                         |                           |
     |                         | 9. Update database       |
     |                         | 10. Rebuild index        |
     |                         | 11. Deploy changes       |
     |                         |                           |
```

---

## Testing Strategy

### Current Testing

**Manual:**
- Maintainer reviews PR
- Visual format check
- Manual link testing (optional)

**No Automated Testing:**
- No CI/CD
- No format validation
- No link checking
- No duplicate detection

---

### Proposed Testing

**Unit Tests:**
```python
def test_link_format():
    """Test .onion URL format"""
    assert is_valid_onion_url("http://example.onion")
    assert not is_valid_onion_url("http://example.com")

def test_duplicate_detection():
    """Test no duplicate URLs"""
    links = extract_links("README.md")
    assert len(links) == len(set(links))

def test_description_present():
    """Test all links have descriptions"""
    entries = parse_readme("README.md")
    assert all(entry.description for entry in entries)
```

**Integration Tests:**
```python
def test_link_reachability():
    """Test if links are accessible via Tor"""
    with TorConnection() as tor:
        for link in get_sample_links():
            response = tor.get(link, timeout=30)
            assert response.status_code in [200, 403, 503]

def test_readme_parsing():
    """Test README.md can be parsed"""
    links = parse_readme("README.md")
    assert len(links) > 0
    assert all(link.url for link in links)
```

**CI/CD Pipeline (GitHub Actions):**
```yaml
name: Validate Links
on: [pull_request]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Check format
        run: python scripts/validate_format.py
      - name: Check duplicates
        run: python scripts/check_duplicates.py
      - name: Test sample links
        run: python scripts/test_links.py --sample 5
```

---

## Deployment Architecture

### Current Deployment

**Type:** Static hosting (GitHub)

**Process:**
1. Contributor pushes to fork
2. Creates PR
3. Maintainer merges
4. GitHub updates repository
5. Changes immediately visible

**Infrastructure:**
- None required
- GitHub handles everything
- No build step
- No deployment step

---

### Future Deployment (With Web Interface)

**Architecture:**
```
┌─────────────┐
│   Users     │
└──────┬──────┘
       │
       │ HTTPS
       ▼
┌─────────────┐
│   CDN/      │
│   Nginx     │
└──────┬──────┘
       │
       ▼
┌─────────────┐     ┌─────────────┐
│  Frontend   │────│  Backend    │
│  (React)    │     │  (FastAPI)  │
└─────────────┘     └──────┬──────┘
                           │
                           ▼
                    ┌─────────────┐
                    │  PostgreSQL │
                    └─────────────┘
                           ▲
                           │
                    ┌──────┴──────┐
                    │   Worker    │
                    │ (Link Check)│
                    └─────────────┘
```

**Deployment Options:**
1. **Docker Compose** (simple, self-hosted)
2. **Kubernetes** (scalable, complex)
3. **Serverless** (AWS Lambda, low maintenance)
4. **Traditional VPS** (DigitalOcean, Linode)

---

## Monitoring & Observability

### Current Monitoring

**None implemented**

**Manual checks:**
- GitHub watch for PR activity
- Email notifications
- Periodic repository review

---

### Future Monitoring

**Metrics to track:**
- Link availability rate
- Response times for .onion sites
- Repository activity (commits, PRs)
- User traffic (if web interface)
- API usage (if API exists)

**Tools:**
```
Prometheus → Grafana → Alerts
     ↑
     │
Application metrics
Link checker results
API stats
```

---

## Future Architecture Proposals

### Proposal 1: Hybrid Approach

**Goal:** Maintain simplicity while adding structure

```
Darknetlinks/
├── README.md              # Human-readable index
├── data/
│   └── links.json        # Machine-readable data
├── categories/
│   ├── email.md
│   ├── marketplaces.md
│   └── [...]
└── tools/
    ├── export.py         # JSON → Markdown
    ├── import.py         # Markdown → JSON
    └── check.py          # Link checker
```

**Benefits:**
- Best of both worlds
- Human and machine readable
- Gradual migration path

---

### Proposal 2: API-First

**Goal:** Enable third-party integrations

```
Backend API
├── GET /links                  # List all
├── GET /links?category=email   # Filter
├── GET /links/:id              # Get one
├── GET /categories             # List categories
└── GET /health                 # Status

Frontend
├── /                           # Home
├── /browse                     # All links
├── /category/:name             # Category view
└── /search                     # Search
```

**Benefits:**
- Third-party apps can integrate
- Mobile apps possible
- Browser extensions
- Automation-friendly

---

### Proposal 3: Decentralized

**Goal:** Resilience and censorship resistance

**Technologies:**
- IPFS for content distribution
- Blockchain for integrity
- Distributed hosting
- DHT for link discovery

**Benefits:**
- Cannot be taken down
- No single point of failure
- Censorship-resistant

**Drawbacks:**
- Complex
- Harder to maintain
- Slower updates

---

## Conclusion

Darknetlinks uses a **minimalist, documentation-only architecture** that prioritizes:
1. **Simplicity** - Single file, no code
2. **Accessibility** - Plain text, universal access
3. **Maintainability** - Easy to update
4. **Transparency** - Git version control

This architecture is **appropriate for current scale** (187 links) but will need evolution as the project grows beyond 1,000 links.

**Recommended evolution path:**
1. **Phase 1 (0-500 links):** Keep current architecture ✅
2. **Phase 2 (500-1,000):** Add categorization and TOC
3. **Phase 3 (1,000-5,000):** Split into multiple files, add JSON data
4. **Phase 4 (5,000+):** Database backend, API, web interface

---

**Document Version:** 1.0
**Last Updated:** 2025-11-16
**For:** Darknetlinks Project
