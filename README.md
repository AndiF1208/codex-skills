# Codex Skills: App Store Connect, Cloudflare and Web Security

[![CI](https://github.com/AndiF1208/codex-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/AndiF1208/codex-skills/actions/workflows/ci.yml)

Ready-to-use **skills for the OpenAI Codex CLI** that cover three recurring
DevOps jobs: submitting iOS and macOS apps to App Store Connect without
rejections, inspecting a Cloudflare account read-only, and auditing your own
websites for common security gaps.

Each skill is one `SKILL.md` file with copy-paste commands (`curl`, `jq`, `dig`,
`openssl`, `xcodebuild`). There are no dependencies and no background services.
The skills work in Codex and in any other agent that reads the `SKILL.md`
format.

## Skills

| Skill | What it does | Use it when |
|---|---|---|
| [`asc-submit`](skills/asc-submit/SKILL.md) | Step-by-step App Store Connect API runbook: build upload, export compliance, In-App Purchase and subscription completeness, review screenshots, review submission | You submit or resubmit an app, attach IAPs or subscriptions, or fix an App Review rejection |
| [`cloudflare`](skills/cloudflare/SKILL.md) | Read-only Cloudflare API checks: token, zones, security settings against a target table, DNS records with proxy status, audit log | You ask about SSL/TLS mode, HSTS, orange-cloud status, DNS, or who changed what |
| [`web-security-audit`](skills/web-security-audit/SKILL.md) | Read-only external audit: origin IP bypass, origin leaks, dangling CNAME takeover, exposed `.git` and `.env`, certificate expiry, HSTS, CSP, SPF, DMARC, CAA, drift against a baseline | After DNS, CDN or server changes, before a launch, or for a security check |

## Install

Codex loads user skills from `~/.agents/skills` and repository skills from
`.agents/skills` in your project.

All skills for your user:

```bash
git clone https://github.com/AndiF1208/codex-skills.git
mkdir -p ~/.agents/skills
cp -R codex-skills/skills/* ~/.agents/skills/
```

One skill for one repository:

```bash
mkdir -p .agents/skills
cp -R codex-skills/skills/web-security-audit .agents/skills/
```

Restart Codex. It then picks a skill on its own when your request matches the
skill's description, or you can name it directly, for example: "use the
web-security-audit skill on example.com".

## Safety model

- `cloudflare` and `web-security-audit` are **read only**. They send GET
  requests and DNS queries and never change configuration. Fixes are reported
  with the exact click path, and you apply them.
- `asc-submit` writes to App Store Connect, because submitting is its purpose.
  It checks the full cart before it submits and stops on the first error.
- No credentials are stored in the skills. API keys and tokens come from
  environment variables or the OS keychain and are never printed.
- Only audit domains you own or are allowed to test.

## FAQ

### What are Codex skills?

A skill is a folder with a `SKILL.md` file. Its YAML front matter holds a
`name` and a `description`, and the body holds instructions. Codex reads the
descriptions and loads a skill's instructions when a task matches it.

### How do I avoid the App Store Guideline 2.1(b) In-App Purchase rejection?

Before you submit, every In-App Purchase and subscription of the app must be in
the review submission or already in review or on sale. The `asc-submit` skill
lists all products first and stops if one is missing metadata.

### Why does App Store Connect report IMAGE_INCORRECT_DIMENSIONS for a correctly sized screenshot?

The screenshot was posted to the 1024x1024 promotional image slot instead of the
review screenshot slot. Upload it with the `inAppPurchaseAppStoreReviewScreenshots`
or `subscriptionAppStoreReviewScreenshots` endpoint instead.

### Why does my In-App Purchase stay in MISSING_METADATA?

Most often the availability (territories) was never created. Subscriptions also
need a description and a price in every territory, not just one country.

### How do I check whether my origin server can bypass Cloudflare?

Request the site directly from the origin IP with the right host name:
`curl -skI --resolve example.com:443:<origin-ip> https://example.com/`. If the
real site answers, the WAF can be bypassed. The `web-security-audit` skill runs
this and eight more checks.

### Which Cloudflare API token permissions are needed?

Read permissions only: Account Settings, Audit Logs, Zone, Zone Settings and DNS.
The `cloudflare` skill uses GET requests and never needs write access.

### Do these skills work without Codex?

Yes. They are plain Markdown runbooks. You can follow them by hand or use them
with any agent that supports the `SKILL.md` format.

## Contributing

Issues and pull requests are welcome, especially for new App Store Connect
error codes and additional security checks.

## License

[MIT](LICENSE)
