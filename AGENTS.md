# AGENTS.md — Web Development Services

## Purpose
Static client-facing showcase for web design/development services, demo sites, SMM/content samples and the SiteProof demonstration. Keep it separate from the engineering portfolio and from product source repositories.

## First reads
Read README.md, projects.json, index.html, project-specific README/docs, docs/performance-accessibility-quality-gates.md, test files and relevant GitHub workflows before editing.

## Structure
- projects/ contains independent demonstration sites. Read each project's own assets and scope before editing it.
- smm/ is the content/SMM portfolio.
- resume/ contains CV materials; do not casually rewrite personal claims.
- telegram-bots.html and website-development.html are service pages, not backend service implementations.
- SiteProof is a static/manual-first demonstration. It does not automatically contact a public website or send mail.

## Verification
This repository is mostly static HTML/CSS/JS. Use requirements-test.txt and the CI workflow as the source of truth for Python/Playwright setup. Do not invent a build system; open HTML directly or use a local static server as documented by README. Run the exact static validation and Playwright checks from CI.

## Quality and safety
- Keep project catalog IDs, paths and live demo links synchronized.
- Treat forms as demo-only unless a real backend is explicitly documented.
- Never add automatic public-site scanning, form submission, email sending or credential collection without a separate safety review.
- Use semantic HTML, unique page titles/descriptions, meaningful alt text, keyboard focus and responsive layouts.
- Keep claims about client work, conversion, SEO and performance evidence-based; demo projects remain labelled as concepts.
- Do not commit credentials, private customer files or generated test artifacts.
