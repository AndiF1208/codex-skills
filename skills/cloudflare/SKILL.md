---
name: cloudflare
description: Read-only inspection of a Cloudflare account with the official API - verify the token, list zones, check zone security settings against a target baseline (SSL/TLS mode, HTTPS, minimum TLS, HSTS), list DNS records with their proxy status, and read the audit log to see who changed what and when. Use whenever the user asks about Cloudflare configuration, DNS, SSL/TLS mode, HSTS, orange-cloud proxy status, or "what did I change in Cloudflare recently".
---

# cloudflare: read-only account inspection

Shows **what is configured** in Cloudflare and **who changed it when**. Pairs
with the `web-security-audit` skill, which measures the same sites from outside.

## Hard rule: read only

Use **GET requests only**. Never send POST, PUT, PATCH or DELETE. Changes to DNS,
proxy status, SSL mode or WAF are made by the user in the dashboard. Report the
finding, the target value and the exact click path, then re-check after the user
has changed it.

## Token

Create an API token (My Profile > API Tokens > Create Token > Custom) with read
permissions only:

- Account > Account Settings: Read (to resolve the account id)
- Account > Audit Logs: Read
- Zone > Zone: Read
- Zone > Zone Settings: Read
- Zone > DNS: Read

Keep the token out of files, repositories and command output. On macOS, store it
in the keychain once and read it per session:

```bash
security add-generic-password -U -a "$USER" -s cloudflare_api_token -w
CLOUDFLARE_API_TOKEN="$(security find-generic-password -a "$USER" -s cloudflare_api_token -w)"
```

Elsewhere, load `CLOUDFLARE_API_TOKEN` from your secret manager into a shell
variable (not exported, so child processes do not inherit it).

The helper passes the token header on stdin (`-H @-`), so the token never
appears in process arguments:

```bash
CF=https://api.cloudflare.com/client/v4
cf() { printf 'Authorization: Bearer %s\n' "$CLOUDFLARE_API_TOKEN" | curl -sS -H @- "$CF$1"; }
```

## Commands

Verify the token:

```bash
cf /user/tokens/verify | jq '{success, status: .result.status}'
```

List zones and their ids:

```bash
cf "/zones?per_page=50" | jq -r '.result[] | [.name, .id, .status] | @tsv'
```

Look up one zone id:

```bash
ZONE_ID="$(cf "/zones?name=example.com" | jq -r '.result[0].id')"
```

Security settings of a zone:

```bash
(
set -o pipefail
failed=0
for s in ssl always_use_https min_tls_version automatic_https_rewrites development_mode 0rtt tls_1_3 security_header; do
  cf "/zones/$ZONE_ID/settings/$s" | jq -er --arg s "$s" \
    'if .success and .result.id == $s then [.result.id, (.result.value | tostring)] | @tsv else error("lookup failed") end' \
    || { echo "FAILED $s" >&2; failed=1; }
done
[ "$failed" -eq 0 ]
)
```

DNS records with proxy status (`proxied: false` on a web record means traffic
bypasses Cloudflare):

```bash
cf "/zones/$ZONE_ID/dns_records?per_page=500" | jq -r '.result[] | [.type, .name, .content, (.proxied | tostring)] | @tsv'
```

Audit log for the last 48 hours (who, what, when):

```bash
ACCOUNT_ID="$(cf "/accounts?per_page=50" | jq -r '.result[0].id')"
SINCE="$(date -u -v-48H +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -d '48 hours ago' +%Y-%m-%dT%H:%M:%SZ)"
cf "/accounts/$ACCOUNT_ID/audit_logs?since=$SINCE&per_page=100" \
  | jq -r '.result[] | [.when, .actor.email, .action.type, .resource.type, (.newValue // "" | tostring)] | @tsv'
```

## Security target per zone

| Setting | Target | Why |
|---|---|---|
| `ssl` | `strict` | `flexible` sends traffic from Cloudflare to the origin unencrypted, the most common silent mistake |
| `always_use_https` | `on` | otherwise plain HTTP stays reachable |
| `min_tls_version` | `1.2` | older versions are considered broken |
| `automatic_https_rewrites` | `on` | prevents mixed content |
| `development_mode` | `off` | is often left on by accident and bypasses the cache |
| `0rtt` | `off` | 0-RTT data can be replayed |
| `tls_1_3` | `on` | modern transport security |
| `security_header` (HSTS) | enabled with a max-age | browsers stay on HTTPS |

Report every deviation as: zone, setting, measured value, target value, click
path (for example SSL/TLS > Overview > Full (strict)).

## Rules for agents

- Read only, as above. No write requests, even if the token would allow them.
- Every finding includes the zone, the measured value and the API call that
  produced it.
- Never print the token or put it in a URL.
