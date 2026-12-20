# Security Policy

BeduSec treats security reports with high priority in line with our ethos: *Viviamo per il rispetto*.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `main` (latest) | Yes |
| Tagged releases (latest minor) | Yes |
| Older commits / archived forks | No |

## Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues or pull requests.**

Please report vulnerabilities privately using one of these channels:

1. **GitHub Private Vulnerability Reporting** (preferred): Open the **Security** tab on [`BeduSec/MAGO`](https://github.com/BeduSec/MAGO/security/advisories/new) and submit a draft advisory.
2. **Organization Maintainers:** Reach out privately to the `@BeduSec` maintainers if advisory submission is unavailable.

Please include:

- Affected component (Go proxy, WAF engine, rate limiter, Redis store, or `tools/rulesgen`)
- Minimal reproduction steps, policy sample, or proof of concept
- Expected vs. actual security behavior and estimated impact
- Environment details (Go version, OS/arch, deployment mode)

## Disclosure Expectations

- Initial acknowledgment target: within **72 hours**
- Status update & triage assessment: within **7 days**
- Coordinated public disclosure after a verified fix is available

## Hardening Recommendations

- Always configure a strong, unique `MAGO_ADMIN_TOKEN` outside local development.
- Terminate TLS at your ingress or load balancer before routing traffic to MAGO.
- Validate new WAF policies with `MAGO_WAF_DRY_RUN=true` before enabling enforcement.
- Restrict network access to `/metrics` and admin endpoints.
