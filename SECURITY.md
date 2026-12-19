# Security Policy

Report suspected vulnerabilities privately through GitHub's security reporting feature when enabled. Do not publish credentials, tokens, private client files, cookies or unredacted logs in public issues.

This repository contains static demo sites and client-facing concepts:
- Demo forms must not be presented as production submission endpoints unless a reviewed backend is actually deployed.
- SiteProof is a manual-first demo and must not silently scan public websites, submit external forms or send email.
- Never add credential capture, third-party tracking or remote scripts without explicit scope and a security review.
- Keep external links safe and iframe previews sandboxed.
