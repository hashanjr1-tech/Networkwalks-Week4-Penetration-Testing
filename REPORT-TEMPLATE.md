# Penetration Testing Report — Mediroza General Hospital
 
*Networkwalks Week 4 — Black-box Penetration Test (Training Exercise)*
 
> Training exercise only. Use only verified findings from the authorised lab. Do not include raw patient, employee, shareholder, or credential data.
 
## 1. Executive summary
 
This engagement was a 5-day black-box penetration test against `https://medirozahospital.com`, carried out under written authorisation as part of the Networkwalks Week 4 training project. Testing focused on the public website, the Patient Portal, and the Staff Portal.
 
The assessment identified a critical chain of vulnerabilities: reconnaissance of `robots.txt` and missing HTTP security headers made the Patient Portal an easy priority target, and lab report PDFs distributed through that portal were protected with trivially weak passwords. These passwords were recovered in seconds using a basic dictionary attack, fully exposing the patient health information (PHI) contained in the reports. No credentials were guessed or brute-forced against the login forms themselves during this phase of testing.
 
Overall risk to the client is rated **Critical**, driven primarily by the ease of recovering PHI from the "encrypted" reports.
 
## 2. Scope and rules of engagement
 
- **Target:** `https://medirozahospital.com` (as stated in the Networkwalks training brief)
- **Engagement:** Black-box penetration test
- **Duration:** 5 days
- **Authorisation:** As stated in the Networkwalks training brief
- **Out of scope:** Social engineering, denial-of-service testing, and systems outside the agreed target.
## 3. Methodology
 
1. **Passive/active reconnaissance** — Queried DNS (`nslookup`, `dig A`, `dig MX`) to confirm hosting and mail records, then pulled `robots.txt` and `sitemap.xml` via `curl` to map the site structure, including disallowed paths.
2. **Header and endpoint enumeration** — Used `curl -I` and `curl -sSI` against the homepage, `/patient/login.php`, and `/staff/login.php` to capture response headers, cookies, and server banners.
3. **Security header review** — Piped header responses through `grep -iE` for `strict-transport-security`, `content-security-policy`, `x-frame-options`, `x-content-type-options`, `referrer-policy`, and `permissions-policy` on both login endpoints.
4. **Source review** — Saved rendered login pages (`patient_login.html`, `staff_login.html`) and used `grep`/`sed` to inspect form structure, input fields, and client-side logic (e.g. show-password toggle).
5. **Authenticated portal review** — Logged into the Patient Portal and located three password-protected pathology report PDFs available for download.
6. **Encryption analysis** — Used a Hash Calculator tool to extract `pdf2john`/hashcat-compatible hashes (PDF R3, 128-bit, MD5+RC4) from each retrieved PDF.
7. **Offline password recovery** — Ran a dictionary attack (built-in 100-entry wordlist) against each extracted hash using a Password Cracker Lab tool, recovering the password for each file.
8. **Content disclosure** — Opened each decrypted PDF to confirm full recovery of patient lab report contents.
## 4. Findings
 
### Finding 01 — Information Disclosure via robots.txt and sitemap.xml
 
- **Severity:** Low
- **Affected component:** Web server root (`robots.txt`)
- **Description:** `robots.txt` explicitly disallows `/patient/`, `/staff/`, and `/old/`, directly naming sensitive and potentially legacy directories to any unauthenticated visitor who requests the file.
- **Evidence:** `Screenshot_2026-11-27_185419.png`
- **Impact:** Hands an attacker a directory map for free, shortening reconnaissance and flagging the Patient Portal, Staff Portal, and a possible legacy `/old/` path as priority targets.
- **Recommendation:** Do not list sensitive or legacy paths in `robots.txt`. Rely on authentication and access control rather than obscurity, and audit or remove the `/old/` path if it hosts deprecated content.
- **Validation:** Re-request `robots.txt` after remediation and confirm sensitive paths are no longer listed; confirm `/old/` returns 404/410 or requires authentication.
### Finding 02 — Missing HTTP Security Headers
 
- **Severity:** Medium
- **Affected component:** `/patient/login.php`, `/staff/login.php` (site-wide)
- **Description:** Header checks for `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy` returned no matches on either login page.
- **Evidence:** `Screenshot_2026-11-27_193852.png`, `Screenshot_2026-11-27_193730.png`
- **Impact:** Increases exposure to clickjacking, MIME-sniffing, and protocol-downgrade attacks, and makes any future injection-style vulnerability more impactful.
- **Recommendation:** Deploy HSTS, a restrictive CSP, `X-Frame-Options: DENY` (or CSP `frame-ancestors`), `X-Content-Type-Options: nosniff`, and a conservative `Referrer-Policy` site-wide, not only on login forms.
- **Validation:** Re-run the same header check after remediation and confirm each header is present with secure values.
### Finding 03 — Weak Password Policy Enabling PDF Encryption Bypass
 
- **Severity:** Critical
- **Affected component:** Password-protected lab report PDFs distributed via the Patient Portal
- **Description:** All three retrieved lab report PDFs used standard PDF RC4/128-bit (R3) encryption. Hashes extracted from each file were cracked in well under a second against a 100-entry wordlist, recovering trivially weak passwords.
- **Evidence:** `Screenshot_2026-11-27_200219.png` (hash extraction), `Screenshot_2026-11-27_200317.png`, `Screenshot_2026-11-27_200606.png` (dictionary attacks)
- **Impact:** PDF encryption provided no meaningful protection. Anyone able to download these reports — including a low-privilege or unauthenticated user per Findings 01–02 — could recover full plaintext contents within seconds.
- **Recommendation:** Issue strong, unique, randomly generated passwords per report (never shared or reused), distribute them out-of-band, and consider replacing PDF password protection with authenticated, access-controlled delivery through the portal itself, with per-session access logging.
- **Validation:** Attempt the same dictionary attack against newly issued reports and confirm it fails against a reasonable wordlist within an agreed time budget.
### Finding 04 — Disclosure of Patient Health Information (PHI)
 
- **Severity:** Critical
- **Affected component:** Decrypted lab report PDFs
- **Description:** Successful exploitation of Finding 03 exposed full pathology report contents, including patient identifiers, referring doctor, specimen type, and individual test results with reference ranges and abnormal flags.
- **Evidence:** `Screenshot_2026-11-27_200730.png`, `Screenshot_2026-11-27_200753.png` (redact patient identifiers before publishing externally)
- **Impact:** Exposure of PHI is a serious privacy and regulatory risk (e.g. under POPIA or equivalent health-data protection law), with potential harm to patients and significant liability for the hospital.
- **Recommendation:** Treat this as the business-impact consequence of Finding 03; remediate at the root cause and conduct a data-protection impact assessment of the lab report distribution process.
- **Validation:** Confirm, after remediation of Finding 03, that PHI can no longer be recovered via dictionary attack within the test window.
## 5. Evidence index
 
| Evidence file | Description |
|---|---|
| `Screenshot_2026-11-27_185419.png` | `curl -I`, `robots.txt`, and `sitemap.xml` recon of medirozahospital.com |
| `Screenshot_2026-11-27_190044.png` | `nslookup` / `dig` recon confirming DNS resolution |
| `Screenshot_2026-11-27_190357.png` | Staff Login page (`/staff/login.php`) |
| `Screenshot_2026-11-27_190450.png` | Patient Portal login page (`/patient/login.php`) |
| `Screenshot_2026-11-27_190752.png` | Public Contact page (address, phone, email) |
| `Screenshot_2026-11-27_193730.png` | `curl -D` response header capture, patient and staff login pages |
| `Screenshot_2026-11-27_193759.png` | `grep` of form/input/button elements in saved login page HTML |
| `Screenshot_2026-11-27_193838.png` | `sed` extract of staff login page form source |
| `Screenshot_2026-11-27_193852.png` | Security header check across patient/staff login pages (headers absent) |
| `Screenshot_2026-11-27_195112.png` | Authenticated Patient Portal "My lab reports" page — 3 encrypted PDFs |
| `Screenshot_2026-11-27_200219.png` | Hash Calculator extracting pdf2john/hashcat-compatible hash |
| `Screenshot_2026-11-27_200317.png` | Dictionary attack — password recovered: `123456` |
| `Screenshot_2026-11-27_200606.png` | Dictionary attack — password recovered: `password` |
| `Screenshot_2026-11-27_200730.png` | Decrypted pathology report (redact identifiers before publishing) |
| `Screenshot_2026-11-27_200753.png` | Decrypted pathology report (redact identifiers before publishing) |
 
## 6. Recommendations and remediation
 
1. **Priority 1 (Critical):** Replace weak, shared PDF passwords with strong, unique, randomly generated credentials per report, delivered out-of-band — or retire PDF password protection in favour of authenticated in-portal viewing (Finding 03/04).
2. **Priority 2 (Medium):** Add the full set of HTTP security headers (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) across the site (Finding 02).
3. **Priority 3 (Low):** Remove sensitive/legacy path names from `robots.txt` and resolve or remove the `/old/` path (Finding 01).
4. Conduct a data-protection impact assessment for the lab report distribution workflow given the PHI exposure uncovered.
## 7. Limitations
 
- The dictionary attack used a built-in 100-entry wordlist; passwords resistant to this specific list were not tested against larger wordlists or brute-force within the engagement window.
- No credential brute-forcing or injection testing was performed against the Patient Portal or Staff Portal login forms themselves during this phase.
- Milestone 3 (staff salary and shareholder data exposure) had not yet been investigated/evidenced at the time of this report and is not included in the findings above.
- Testing was limited to the agreed target domain; no out-of-scope systems were assessed.
## 8. Conclusion
 
The most significant risk to Mediroza General Hospital is the ease with which "encrypted" patient lab reports could be opened using a trivial dictionary attack, fully exposing PHI. Reconnaissance weaknesses (an overly informative `robots.txt` and missing security headers) compounded this risk by making the Patient Portal an obvious, low-friction target. Remediation should prioritise strengthening the report-encryption/delivery mechanism first, followed by standard HTTP security header hardening and tightening of public reconnaissance surface.
