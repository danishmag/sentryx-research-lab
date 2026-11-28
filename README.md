# SENTRYX Research Lab (academic test site)

This is a static website for a **fictional** organisation. It serves as an authorised, harmless target for the
first controlled live assessment by SENTRYX, a final-year university cybersecurity project. It has no forms,
logins, scripts, cookies, analytics or personal data, and no intentionally vulnerable software.

- **Hosting:** GitHub Pages, free, from the `main` branch root.
- **Custom domain:** `sentryx-lab.dns.army` (free dynv6 zone, controlled by the project owner). See `CNAME`.
- **Content:** `index.html`, `about.html`, `services.html`, `contact.html`, `404.html`, plus `assets/`.
- **Not indexed:** `robots.txt` and a `noindex` meta tag keep search engines away. The site exists for testing, not traffic.

This repository is separate from the SENTRYX code repository by design.

---

## 1. Publish on GitHub Pages

1. Create an **empty public** repository `sentryx-research-lab` under the personal account `danishmag`. Add no
   README, licence or .gitignore. Public is needed for free Pages hosting.
2. Push this folder: `git push -u origin main`. The remote is `git@github-personal:danishmag/sentryx-research-lab.git`.
3. Open **Settings › Pages** and set:
   - Source: *Deploy from a branch*;
   - Branch: `main`;
   - Folder: `/ (root)`.
4. **Custom domain:** `sentryx-lab.dns.army` (already in the `CNAME` file). Save it once the DNS records below exist.
5. **Recommended (prevents domain takeover):** open your GitHub profile **Settings › Pages › Add a domain** and
   enter `sentryx-lab.dns.army`. GitHub shows a TXT record (`_github-pages-challenge-danishmag`) to add at
   dynv6 (§2, record 7), then select **Verify**.
6. **HTTPS:** once DNS resolves, GitHub requests a Let's Encrypt certificate. This usually takes minutes but can
   take up to 24 hours. Then tick **Enforce HTTPS** under Settings › Pages. If the option stays greyed out,
   remove the custom domain, save, add it again, and wait.

## 2. DNS records to create at dynv6 (zone `sentryx-lab.dns.army`)

Names are relative to the zone. "Zone" means the name `sentryx-lab.dns.army` itself.

| # | Type | Name | Value | Purpose |
|---|---|---|---|---|
| 1 | A | zone | `185.199.108.153` | GitHub Pages. In dynv6 this is the zone's **IPv4 address** field |
| 2 | AAAA | zone | `2606:50c0:8000::153` | GitHub Pages IPv6. The zone's **IPv6 address** field |
| 3 | CNAME | `www` | `danishmag.github.io` | `www` redirects to the apex; GitHub then also covers `www` in the certificate |
| 4 | TXT | zone (empty name) | `v=spf1 -all` | SPF: this domain sends no e-mail |
| 5 | TXT | `_dmarc` | `v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s` | DMARC: reject everything (no report address, so no personal data) |
| 6 | TXT | `sxlab-revoked._domainkey` | `v=DKIM1; p=` | A deliberately **revoked** DKIM key (empty `p=`): a known test case, no key material |
| 7 | TXT | `_github-pages-challenge-danishmag` | value shown by GitHub (§1 step 5) | GitHub Pages domain verification |
| — | TXT | `_sentryx-challenge` | value shown by SENTRYX at the time of the live run | SENTRYX DNS control proof (later; it expires after 24 h) |

**dynv6 notes.**
- dynv6 gives a zone **one** IPv4 and **one** IPv6 address in the zone settings. One address of each is enough
  for GitHub Pages; the four published addresses are for redundancy. If dynv6 lets you add extra A/AAAA
  records with an empty name, you may also add:
  - A: `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - AAAA: `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
- If the dynv6 record form does not accept an empty name for the SPF TXT (record 4), use the name `@`, or
  whatever dynv6 documents for the zone root.
- Do **not** add MX records: the domain must not receive mail.
- Do **not** set the zone address through dynv6's dynamic-update (DDNS) client. That would replace the GitHub
  address with your home IP.

**Check from your own computer** before saving the custom domain in GitHub:

```powershell
nslookup -type=A sentryx-lab.dns.army
nslookup -type=AAAA sentryx-lab.dns.army
nslookup -type=CNAME www.sentryx-lab.dns.army
nslookup -type=TXT sentryx-lab.dns.army
nslookup -type=TXT _dmarc.sentryx-lab.dns.army
nslookup -type=TXT sxlab-revoked._domainkey.sentryx-lab.dns.army
```

## 3. Controlled DNS testing plan (known expected results)

Run this only after the records above have propagated, the site serves over HTTPS, and you have started the
first authorised live assessment in SENTRYX (see SENTRYX `design/first-live-assessment.md`).

**Assessment options:**
- domain: `sentryx-lab.dns.army`;
- direct verification: on;
- TLS on discovered subdomains: **off**;
- DKIM selectors: `sxlab-revoked, sxlab-absent`.

| Check | Configured truth | Expected SENTRYX evidence | Expected finding |
|---|---|---|---|
| SPF | `v=spf1 -all` | `spf` status `present`, all-qualifier `-` | None (no SPF rule fires) |
| DMARC | `p=reject; sp=reject; adkim=s; aspf=s`, no `rua` | `dmarc` status `present`, policy `reject`, 0 report addresses | None |
| DKIM `sxlab-revoked` | `v=DKIM1; p=` | selector status `key_revoked` | None (DKIM is observation only) |
| DKIM `sxlab-absent` | not published | selector status `selector_not_found` | None |
| DKIM summary | no usable key | `dkim_summary` status `not_determined`, never "absent" | None |
| Apex DNS | A `185.199.108.153` (+ AAAA, + any extras) | `dns_record_set` A/AAAA present, collection method `direct` | None |
| TLS apex and `www` | GitHub-issued Let's Encrypt certificate covering `sentryx-lab.dns.army` (and `www`) | `tls_certificate` retrieved, trusted, name matches, valid ≈90 days | None. TLS-EXPIRING-SOON is an informational observation only, and only within 30 days of expiry |
| Certificate Transparency | Let's Encrypt certificates for the apex (and `www`) | crt.sh candidates: `sentryx-lab.dns.army` and `www.sentryx-lab.dns.army`; no names outside the zone | None. CT names are candidates |
| Shodan / InternetDB | GitHub's shared Pages addresses | Indexed services of **GitHub's** servers, marked provider infrastructure / shared hosting, ownership `unconfirmed` | Possible CVE **candidates** on GitHub's addresses. They are **not your assets** (§5) |

**Optional second phase.** This checks that SENTRYX detects a known, harmless change. Change one record, wait
for its TTL, then run a new assessment:
- DMARC `p=none` should give the informational observation **DMARC-MONITOR-ONLY**.
- Or SPF `v=spf1 ~all` should give the observation **SPF-SOFTFAIL-ALL**.

Restore the strict records afterwards. Never publish `+all`, and never remove DMARC, on a domain that could be
abused, even briefly.

**Subdomain discovery.** SENTRYX discovers names only through Certificate Transparency. Expect exactly the
names that have certificates (apex, `www`). Names that exist only in DNS, without a certificate, are not
discovered; that is a documented limitation, not a failure.

## 4. Scope: only `sentryx-lab.dns.army`

I checked SENTRYX v2.0.0-rc.1's code (`security/domain.py`, `collectors/`):
- **Scope rule:** the scope is the exact name you register plus its own subdomains:
  `host == sentryx-lab.dns.army` or `host` ends with `.sentryx-lab.dns.army`. SENTRYX does **not** reduce a name
  to a "registrable domain", so `dns.army` and other dynv6 users' zones are out of scope.
- **Authorisation gate:** the DNS proof is a TXT record at `_sentryx-challenge.sentryx-lab.dns.army`, which only
  the zone's controller can publish. A separate authorisation acknowledgement is recorded.
- **DMARC:** only `_dmarc.sentryx-lab.dns.army` is queried. The organisational-domain fallback that would query
  `_dmarc.dns.army` is not implemented.
- **Certificate Transparency:** names outside the scope (e.g. other `*.dns.army` names) are dropped and only counted.
- **TLS checks:** only `sentryx-lab.dns.army` and `www.sentryx-lab.dns.army` (subdomain TLS stays off), through the
  egress guard. The connection goes to GitHub's address with SNI set to your host name, so it fetches only
  your site's certificate.
- **Shodan:** queried only for addresses that your in-scope names resolve to. Shodan is never searched by
  organisation or netblock, and indexed addresses are never contacted directly.

## 5. Limitations of GitHub Pages shared infrastructure

- **Shared addresses:** `185.199.108–111.153` and the `2606:50c0:800x::153` addresses serve **thousands of
  unrelated GitHub Pages sites**. They, their open ports, banners and any CVE candidates belong to **GitHub**,
  not to you or to SENTRYX Research Lab. Treat every IP-level result as third-party, shared infrastructure:
  - do not request an ownership review for these addresses;
  - do not draft outreach about them;
  - do not report them as weaknesses of the lab.
- **Not yours to test:** GitHub's servers are outside your authorisation. SENTRYX only fetches your own
  certificate there and reads public indexes. Do not run any other tool against those addresses.
- **What is yours:** only the DNS zone `sentryx-lab.dns.army` (records you published) and this repository's
  content. The parent `dns.army`, dynv6's name servers and other dynv6 zones are not yours.
- **Fixed by GitHub, not by you:** the certificate (Let's Encrypt via GitHub), TLS settings, HTTP headers and
  server software. SENTRYX observations about them describe GitHub's configuration.
- **No custom security headers:** GitHub Pages cannot set HTTP headers. The pages carry a meta
  Content-Security-Policy instead, which covers scripts and styles but not framing.
- **Logging:** GitHub may keep its own access logs. The site itself records nothing.
- **Lag:** propagation, certificate issuance and crt.sh indexing can lag by hours. A missing CT name shortly
  after setup is expected.
- **One case study:** a single run against one owned domain validates the live collectors on that domain only.
  It is not a measurement of real-world accuracy.
