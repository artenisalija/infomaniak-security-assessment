# Security Assessment: Infomaniak — A Well-Defended Swiss Cloud Provider

**Program:** Infomaniak Bug Bounty (YesWeHack, Public & Paid)
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/cypherpunk)
**Result:** 0 exploitable vulnerabilities found — mature security posture confirmed

---

## Overview

Infomaniak is a Swiss cloud provider offering hosting, email, kDrive (file storage), kChat (team messaging), kSuite (office suite), video/radio streaming, and more. Their bug bounty program on [YesWeHack](https://yeswehack.com) covers a **wildcard scope** (`*.infomaniak.com`) with payouts from €100 (Low) to €7,000 (Critical).

This write-up documents a full-day authenticated assessment covering 14 test vectors across 8 services. Every test came back **secure**. Not every write-up needs a critical finding — understanding *why* something is secure teaches as much as understanding why something broke.

---

## Scope & Constraints

- **In scope:** `*.infomaniak.com` wildcard — login, manager, api, shop, ksuite, kdrive, kchat, and many more services
- **Mandatory User-Agent** on every request (program requirement)
- **No automated scanners** — all testing is strictly manual
- **Cross-org testing** only between researcher's own organizations
- **Blind SSRF** (DNS/HTTP pingback only) is explicitly **non-qualifying** — must demonstrate internal impact

---

## Methodology

### Reconnaissance

1. **Subdomain enumeration**: Passive scan returned 2,248 subdomains. After cleaning, 1,128 unique subdomains remained.
2. **OpenAPI spec analysis**: Downloaded the full API specification (5.1MB, 1,201 endpoints). Extracted 64 URL-accepting endpoint/field combinations as SSRF candidates. Mapped 42 product areas for coverage tracking.
3. **Technology fingerprinting**: Identified Angular SPA (Manager), Laravel/Inertia (Developer Portal), Mattermost-based (kChat).

### Testing Approach

Systematic, phase-based:
1. SSRF sweep (highest value — qualifying requires internal impact)
2. File upload abuse (XSS, path traversal)
3. Authorization testing (IDOR, mass assignment)
4. OAuth/Auth flow testing
5. XSS / injection
6. Infrastructure (subdomain takeover, rate limiting, business logic)

---

## Findings (All Secure)

### 1. SSRF via kChat Slash Commands

**The idea:** kChat (Mattermost-based) lets users create custom slash commands. When triggered, the kChat server makes an HTTP POST to the configured URL. If the SSRF filter is weak, an attacker could point it at internal services.

**What I tested:**
- Created a slash command pointing to an out-of-band (OOB) HTTP listener
- Confirmed the kChat server fetched the external URL
- The response body was **reflected** back into the chat

**Then tested internal targets:**

| Bypass Technique | Result |
|-----------------|--------|
| Direct localhost | 403 |
| Hex IP encoding | 403 |
| IPv6 loopback | 403 |
| Decimal IP encoding | 403 |
| DNS rebinding (nip.io) | 403 |
| Wildcard bind (0.0.0.0) | 403 |

**Verdict:** Uniform HTTP 403 on every internal target. The SSRF filter is comprehensive — it catches hex, decimal, IPv6, DNS-based, and wildcard bypasses. **Non-qualifying** because the program requires internal impact for SSRF.

**Takeaway:** This is what good SSRF protection looks like. The filter doesn't just check for `127.0.0.1` — it normalizes all representations before filtering.

---

### 2. OAuth redirect_uri Validation

**The idea:** If redirect_uri validation is loose, an attacker can steal authorization codes by redirecting to their own domain.

**What I tested:**
- Created an OAuth application on the Developer Portal
- Tested with attacker domain → rejected
- Path traversal → rejected
- Different path on same domain → rejected

**Verdict:** **Exact-match** redirect_uri validation. No open redirect in the OAuth flow.

---

### 3. kDrive File Upload — SVG/HTML XSS

**The idea:** If uploaded SVG or HTML files are served with an executable content type, embedded JavaScript executes in the context of that domain.

**What I tested:**

- **SVG upload** with embedded `<script>` tag → rendered via `<img>` tag (sandboxed, no script execution)
- **HTML upload** with embedded `<script>` → displayed as code preview with syntax highlighting (not rendered)
- **Filename injection** with HTML payload → filename HTML-escaped on the share page

**Verdict:** Every file upload vector is properly handled. SVG via img embedding, HTML as code preview, filenames escaped.

---

### 4. kChat Markdown XSS

**The idea:** Chat applications rendering Markdown can be vulnerable if they don't sanitize dangerous protocols or event handlers.

**Payloads tested:**

| Payload Type | Result |
|-------------|--------|
| `javascript:` protocol in links | Stripped, rendered as plain text |
| Raw HTML tags | Rendered as plain text |
| `data:` URI in links | Stripped |
| Event handler injection | Sanitized |
| Image with event handlers | Stripped, src replaced with local placeholder |

**Verdict:** Comprehensive Markdown sanitization. All dangerous protocols, raw HTML, and event handlers are stripped or escaped.

---

### 5. IDOR Testing (Account, kSuite, Profile)

**The idea:** If API endpoints accept resource IDs without proper authorization checks, an attacker can access other users' data.

**What I tested:**

| Endpoint Type | Own ID | Other IDs | Result |
|--------------|--------|-----------|--------|
| Account API | 200 (data) | 403 | Secure |
| kSuite API | 200 | 403 | Secure |
| Profile API | 200 (own data) | No ID param accepted | Secure |

Every non-owned ID returned HTTP 403 Forbidden. Consistent, clean authorization enforcement.

---

### 6. Mass Assignment / Privilege Escalation

**The idea:** If the API processes fields like `is_admin` or `role` in write requests, an attacker could escalate privileges.

**Result:** HTTP 419 (CSRF Token Mismatch) — Laravel's CSRF protection blocks external requests. Even with valid CSRF, server-side field filtering applies.

---

### 7. Subdomain Takeover Scan

**The idea:** If a subdomain's CNAME points to an external service no longer controlled, an attacker can claim it.

**What I found:** Scanned 1,128 subdomains. Found 5 external CNAMEs — all either active or with registered domains. **No claimable targets.**

---

### 8. Business Logic — Shop Price Manipulation

**Target:** Checkout flow

- Promo code field protected by CAPTCHA
- Prices calculated server-side
- No client-side manipulation surface

**Verdict:** Secure.

---

### 9. Login Rate Limiting

10 rapid invalid login attempts → HTTP 429 (Too Many Requests) after ~4 attempts. Brute force is mitigated.

---

## Key Takeaways

### For Bug Bounty Hunters

1. **Mature programs are hard — and that's okay.** Not finding a bug on a well-funded Swiss infrastructure provider in one day is normal. The methodology and documentation matter.
2. **Document everything.** Even negative results have value — they help you avoid repeating tests and build a systematic approach.
3. **Read the qualifying criteria carefully.** Infomaniak explicitly excludes blind SSRF without impact. Knowing this upfront saves hours.
4. **OpenAPI specs are gold.** A 5.1MB spec with 1,201 endpoints gives you a complete attack surface map before writing a single request.

### For Defenders (What Infomaniak Does Right)

1. **SSRF filtering covers all bypass techniques** — hex, decimal, IPv6, DNS rebinding, 0.0.0.0. This isn't trivial to implement correctly.
2. **OAuth uses exact-match redirect_uri validation** — the only secure approach.
3. **File uploads are served safely** — SVG via `<img>`, HTML as code preview, filenames escaped.
4. **Consistent authorization model** — every ID-based endpoint returns 403 for non-owned resources.
5. **Rate limiting on auth endpoints** — 429 after 4 attempts. Simple and effective.
6. **CSRF protection everywhere** — Laravel XSRF-TOKEN with 419 enforcement.
7. **Internal infrastructure hidden** — dev/preprod subdomains all return 503, no useful error messages.

---

## Tools Used

| Tool | Purpose |
|------|---------|
| OOB HTTP listener | SSRF detection (external fetch confirmation) |
| Browser DevTools | Network inspection, Console testing |
| Custom curl wrapper | Authenticated requests with mandatory UA |
| Passive subdomain scanner | Subdomain enumeration |
| Burp Suite | HTTP proxy for traffic inspection |

---

## Disclosure

This research was conducted under Infomaniak's authorized bug bounty program on YesWeHack. All testing followed the program's rules: mandatory User-Agent header, manual testing only, no automated scanners, no testing against real customer data.

No customer data was accessed. All test accounts are researcher-owned.

---

*If you found this useful, follow me for more bug bounty write-ups. Not every hunt ends with a critical — but every hunt builds the methodology for the next one.*

## License

This write-up is provided for educational purposes. The methodology described uses standard, well-known security testing techniques. No exploit code or vulnerability details are included.
