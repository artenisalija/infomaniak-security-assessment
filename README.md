# Security Assessment: Infomaniak — Swiss Cloud Infrastructure

**Program:** Infomaniak Bug Bounty (YesWeHack, Public & Paid)
**Date:** December 2026
**Researcher:** [Artenis Alija](https://github.com/artenisalija)
**Target:** `*.infomaniak.com` — Swiss cloud provider (hosting, kDrive, kChat, kSuite, email, streaming)
**Result:** 14 test vectors assessed, mature security posture confirmed

---

## Overview

Infomaniak is a Swiss cloud provider offering hosting, email, kDrive (file storage), kChat (team messaging), kSuite (office suite), video/radio streaming, and more. Their bug bounty program on YesWeHack covers a **wildcard scope** (`*.infomaniak.com`) with payouts from €100 to €7,000.

This write-up documents a multi-day authenticated assessment covering 14 test vectors across 8 services.

---

## Scope & Constraints

- **In scope:** `*.infomaniak.com` wildcard — login, manager, api, shop, ksuite, kdrive, kchat, and many more services
- **Mandatory User-Agent** on every request (program requirement)
- **No automated scanners** — manual testing only
- **Cross-org testing** only between researcher's own organizations
- **Blind SSRF** (DNS/HTTP pingback only) is explicitly non-qualifying — must demonstrate internal impact

---

## Methodology

### Reconnaissance

1. **Subdomain enumeration** — Passive scan returned 2,248 subdomains. After deduplication and filtering, 1,128 unique subdomains remained for analysis.
2. **OpenAPI specification analysis** — Downloaded the full API specification (5.1 MB, 1,201 endpoints). Extracted 64 URL-accepting endpoint/field combinations as SSRF candidates. Mapped 42 product areas for coverage tracking.
3. **Technology fingerprinting** — Identified Angular SPA (Manager), Laravel/Inertia (Developer Portal), Mattermost-based (kChat).

### Testing Approach

Systematic, phase-based:
1. SSRF sweep across all URL-accepting endpoints
2. File upload abuse (XSS, path traversal)
3. Authorization testing (IDOR, mass assignment, privilege escalation)
4. OAuth/authentication flow testing
5. XSS and injection vectors
6. Infrastructure (subdomain takeover, rate limiting, business logic)

---

## Test Results

### 1. SSRF via kChat Slash Commands

kChat (Mattermost-based) allows users to create custom slash commands that make server-side HTTP requests to a configured URL. The response body is reflected back into the chat.

Tested the SSRF filter with internal target bypass techniques:

| Technique | Result |
|-----------|--------|
| Direct localhost | 403 |
| Hex IP encoding | 403 |
| IPv6 loopback | 403 |
| Decimal IP encoding | 403 |
| DNS rebinding (nip.io) | 403 |
| Wildcard bind (0.0.0.0) | 403 |

**Result:** Uniform 403 on every internal target. The filter normalizes all IP representations before applying the blocklist — hex, decimal, IPv6, DNS-based, and wildcard bypasses are all caught.

---

### 2. OAuth redirect_uri Validation

Tested the OAuth flow on the Developer Portal for redirect_uri manipulation:

- Attacker-controlled domain → rejected
- Path traversal in redirect_uri → rejected
- Different path on the registered domain → rejected

**Result:** Exact-match redirect_uri validation. No open redirect in the OAuth flow.

---

### 3. kDrive File Upload — SVG/HTML XSS

Tested whether uploaded files are served with executable content types:

- **SVG with embedded `<script>`** → rendered via `<img>` tag (sandboxed, no script execution)
- **HTML with embedded `<script>`** → displayed as code preview with syntax highlighting (not rendered as HTML)
- **Filename injection** with HTML payload → filename HTML-escaped on the share page

**Result:** Every file upload vector is properly handled. SVG sandboxed via `<img>`, HTML served as code preview, filenames escaped.

---

### 4. kChat Markdown XSS

Tested Markdown rendering for dangerous protocol injection and event handler execution:

| Payload Type | Result |
|-------------|--------|
| `javascript:` protocol in links | Stripped |
| Raw HTML tags | Rendered as plain text |
| `data:` URI in links | Stripped |
| Event handler injection | Sanitized |
| Image with event handlers | Stripped, src replaced with local placeholder |

**Result:** Comprehensive Markdown sanitization. All dangerous protocols, raw HTML, and event handlers are stripped or escaped.

---

### 5. IDOR Testing (Account, kSuite, Profile)

Tested ID-based API endpoints for horizontal access control:

| Endpoint Type | Own ID | Other IDs | Result |
|--------------|--------|-----------|--------|
| Account API | 200 | 403 | Secure |
| kSuite API | 200 | 403 | Secure |
| Profile API | 200 | No ID parameter accepted | Secure |

**Result:** Every non-owned resource ID returns HTTP 403. Consistent authorization enforcement across all tested services.

---

### 6. Mass Assignment / Privilege Escalation

Tested whether API write endpoints accept privilege-related fields (`is_admin`, `role`, etc.).

**Result:** HTTP 419 (CSRF Token Mismatch) — Laravel's CSRF protection blocks external requests. Even with valid CSRF tokens, server-side field filtering is applied.

---

### 7. Subdomain Takeover Scan

Scanned 1,128 subdomains for dangling CNAME records pointing to unclaimed external services.

**Result:** Found 5 external CNAMEs — all either active or with registered backing domains. No claimable targets.

---

### 8. Shop Price Manipulation

Tested the checkout flow for client-side price manipulation:

- Promo code field protected by CAPTCHA
- Prices calculated server-side
- No client-side manipulation surface

**Result:** Secure.

---

### 9. Login Rate Limiting

10 rapid invalid login attempts → HTTP 429 (Too Many Requests) after approximately 4 attempts.

**Result:** Brute force mitigation active on authentication endpoints.

---

## Security Architecture Observations

| Control | Implementation |
|---------|---------------|
| SSRF filtering | Normalizes all IP representations (hex, decimal, IPv6, DNS) before blocklist check |
| OAuth redirect_uri | Exact-match validation — no prefix/suffix/subdomain bypasses |
| File upload serving | SVG via `<img>` sandbox, HTML as code preview, filename escaping |
| Markdown rendering | Protocol stripping, HTML escaping, event handler sanitization |
| Authorization model | Consistent 403 on non-owned resources across all tested services |
| CSRF protection | Laravel XSRF-TOKEN with 419 enforcement on all state-changing endpoints |
| Rate limiting | 429 on auth endpoints after ~4 failed attempts |
| Infrastructure | Dev/preprod subdomains return 503 with no useful error messages |

---

## Tools Used

| Tool | Purpose |
|------|---------|
| OOB HTTP listener | SSRF detection (external fetch confirmation) |
| Browser DevTools | Network inspection, console testing |
| curl (with session management) | Authenticated API requests with mandatory User-Agent |
| Passive subdomain scanner | Subdomain enumeration |
| Burp Suite | HTTP proxy for traffic inspection |

---

## Disclosure

This research was conducted under Infomaniak's authorized bug bounty program on YesWeHack. All testing followed program rules: mandatory User-Agent header, manual testing only, no automated scanners, no testing against real customer data. No customer data was accessed. All test accounts are researcher-owned.
