---
name: web-security-audit
description: Read-only external security audit of websites the user owns, using dig, curl and openssl - origin IP exposure and WAF bypass behind a CDN such as Cloudflare, proxy status, dangling CNAME subdomain takeover, exposed files (.git, .env, backups), TLS certificate expiry, HTTPS redirect, HSTS, CSP, SPF, DMARC, CAA and version-leaking headers, plus drift detection against a saved baseline. Use after DNS, CDN or server changes, before a launch, or when the user asks how secure their sites are.
---

# web-security-audit: read-only external audit

Measures the user's own sites from the outside with `dig`, `curl` and `openssl`.
**Strictly read only**: it never changes DNS, CDN or server configuration. Every
fix is applied by the user.

## Scope

Only audit domains the user owns or is authorized to test. Keep a target file in
the user's repository, for example `security/sites.json`:

```json
[
  {"domain": "example.com", "proxied": true, "origin": "203.0.113.10",
   "expect_hsts": true, "expect_csp": true, "mail": true}
]
```

`origin` is the server IP behind the CDN. It is sensitive: keep this file
private.

```bash
D=example.com
ORIGIN=203.0.113.10
```

## Checks, most important first

### 1. ORIGIN_BYPASSABLE (HIGH)

Request the site directly from the origin IP with the correct host name. If the
real site comes back, the CDN can be bypassed and its WAF and rate limits do not
apply.

```bash
curl -skI --resolve "$D:443:$ORIGIN" "https://$D/" | head -n 1
```

A `200` or a normal redirect means bypassable. Fix: allow only the CDN's IP
ranges on the origin, or use an authenticated tunnel or origin pull certificate.

### 2. ORIGIN_LEAK_VIA_SIBLING (HIGH)

A proxied domain shares its origin with a record that is **not** proxied, so the
"hidden" IP is public in DNS. Resolve every record of the zone (and other zones
on the same server) and compare:

```bash
for h in "$D" "www.$D" "mail.$D" "ftp.$D" "staging.$D"; do
  printf '%s %s\n' "$h" "$(dig +short A "$h" | tr '\n' ' ')"
done
```

Any hit equal to `$ORIGIN` is a leak. Also check `dig +short MX "$D"` and the
SPF record for the origin IP.

### 3. DANGLING_CNAME (HIGH)

A CNAME that points to a deleted resource on a hosting platform (GitHub Pages,
Vercel, Netlify, Heroku, cloud storage buckets and similar) lets anyone claim the
subdomain.

```bash
dig +short CNAME "sub.$D"
curl -sk "https://sub.$D/" | head -c 300
```

A CNAME to such a platform together with a "not found" or "no such app" page is a
finding.

### 4. EXPOSED_PATH (HIGH)

Sensitive files reachable over HTTP. Single-page apps answer every path with
`200`, so compare against a random path first:

Status and body hash come from the same response, and bodies stay in memory, so
nothing sensitive is written to disk. A failed transfer is reported as
inconclusive:

```bash
fetch() { curl -sk -w '\n%{http_code}' "https://$D$1"; }
hash() { printf '%s' "$1" | shasum | cut -c1-16; }
r="$(fetch "/does-not-exist-$RANDOM")" || { echo "INCONCLUSIVE baseline"; r=""; }
base="$(hash "${r%$'\n'*}")"
for p in /.git/config /.env /backup.zip /db.sql /wp-config.php.bak; do
  r="$(fetch "$p")" || { echo "INCONCLUSIVE $p"; continue; }
  code="${r##*$'\n'}"
  [ "$code" = 200 ] && [ "$(hash "${r%$'\n'*}")" != "$base" ] && echo "EXPOSED $p"
done
```

Confirm each hit by looking at the content (for example `[core]` in
`.git/config`).

### 5. CERT_EXPIRED / CERT_EXPIRING (HIGH / MEDIUM)

```bash
echo | openssl s_client -connect "$D:443" -servername "$D" 2>/dev/null | openssl x509 -noout -enddate
```

HIGH if expired, MEDIUM if it expires within 14 days. Check the origin
certificate too (`-connect "$ORIGIN:443"`): an expired origin certificate breaks
strict TLS between the CDN and the origin.

### 6. CDN_PROXY_OFF (HIGH / MEDIUM)

If the target says `proxied: true`, the public A record must point to the CDN,
not to the origin:

```bash
dig +short A "$D"
curl -sI "https://$D/" | grep -iE '^(server|cf-ray):'
```

### 7. NO_HTTPS_REDIRECT / NO_HSTS / NO_CSP (MEDIUM)

```bash
curl -sI "http://$D/" | grep -iE '^(HTTP/|location:)'
curl -sI "https://$D/" | grep -iE '^(strict-transport-security|content-security-policy):'
```

The status line must be a redirect (301, 302, 303, 307 or 308) and `location` must
start with `https://`. HSTS should have a `max-age` of at least 6 months.
A CSP is expected on pages that handle logins or payments.

### 8. SPF / DMARC / CAA (MEDIUM / LOW)

```bash
dig +short TXT "$D" | grep -i 'v=spf1'
dig +short TXT "_dmarc.$D"
dig +short CAA "$D"
```

Domains that send mail need SPF and DMARC. Domains that do not send mail should
publish `v=spf1 -all` and a `p=reject` DMARC policy. CAA limits which
certificate authorities may issue certificates.

### 9. VERSION_LEAK (LOW)

```bash
curl -sI "https://$D/" | grep -iE '^(server|x-powered-by):'
```

A version number (for example `nginx/1.18.0` or `PHP/8.1.2`) is a finding.

## Drift detection

The CDN does not notify you of every configuration change, so poll and diff.
Save the raw results of each run as JSON and compare them with a baseline that
the user keeps in their repository:

```bash
mkdir -p security/snapshots
jq -n --arg domain "$D" \
  --arg a "$(dig +short A "$D" | sort | tr '\n' ' ')" \
  --arg hsts "$(curl -sI "https://$D/" | grep -i '^strict-transport-security:' | tr -d '\r')" \
  --arg cert_end "$(echo | openssl s_client -connect "$D:443" -servername "$D" 2>/dev/null | openssl x509 -noout -enddate)" \
  '{domain: $domain, a: $a, hsts: $hsts, cert_end: $cert_end}' > security/snapshots/current.json
diff <(jq -S . security/snapshots/baseline.json) <(jq -S . security/snapshots/current.json) && echo "NO DRIFT"
```

Report any difference as `DRIFT` even when it breaks no rule. After an
intended change, update the target file first, then copy `current.json` over
`baseline.json`.

## Report format

One line per finding: severity, check id, domain, measured value, the command
that produced it, and the concrete fix. End with an overall result:
`PASS` (no findings), `DRIFT` (only drift) or `FAIL` (any finding).

## Rules for agents

- Read only: no writes to DNS, the CDN or the server.
- Every finding has evidence: the domain and the measured value.
- Claim that something is missing (for example "no HSTS header") only after a
  real request, never from assumption.
- Report HIGH findings on login or payment sites immediately, not buried in a
  summary.
