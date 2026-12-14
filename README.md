# Wagtail Engineering

Wagtail page models, StreamField, workflows, and APIs — on top of full Django control.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** واگتال و جنگو: مدل صفحه، StreamField، گردش‌کار، دسترسی‌ها و API.

## Why this exists

Wagtail is an open-source CMS built on Django. It gives you a mature page tree, StreamField for flexible content, workflows, revisions, permissions, and a clean API — while letting you use the full Django ecosystem for everything else. It is the best choice for Python teams that need an editorial CMS without giving up control of the application layer.

## When to use it

- Building a Wagtail site, page model, StreamField block, or snippet.
- Adding editorial workflows, permissions, or multi-site.
- Building a headless API or integrating Wagtail into an existing Django app.
- Auditing security, performance, accessibility, or i18n.
- Choosing between Wagtail, Django admin, Craft, Statamic, and WordPress.
- Packaging a Wagtail site/starter for clients.

## What it covers

- Non-negotiables
- Stack baseline
- Build workflow
- Content modeling
- Auth, permissions, workflows
- Security
- Performance
- Internationalization and RTL
- Deployment and operations
- Headless / API
- Productization and marketplace notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Custom user model set before first migration.
- [ ] `DEBUG=False`, `SECRET_KEY` from env, `ALLOWED_HOSTS`, HTTPS/HSTS.
- [ ] `check --deploy` clean; CSP/security headers configured.
- [ ] 2FA/SSO for staff; permissions/workflows tested with real groups.
- [ ] Page models and StreamField blocks documented; migrations tested.
- [ ] Query optimization + cache + image renditions + search configured.
- [ ] Persian/RTL verified; dates/numbers/search normalized.
- [ ] Media/static on S3/Nginx; backups restore-tested.
- [ ] Gunicorn/Uvicorn + Nginx + health checks; queue workers supervised.
- [ ] API scoped; drafts/private content not exposed.
- [ ] Handoff docs and update procedure complete.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/wagtail-engineering.git ~/.agents/skills/wagtail-engineering

# Claude Code
git clone https://github.com/navidamirnejat-design/wagtail-engineering.git ~/.claude/skills/wagtail-engineering
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/wagtail-engineering pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک سایت Wagtail با مدل صفحه سفارشی بساز
- StreamField را برای این بلوک‌های محتوایی طراحی کن
- دسترسی‌ها و امنیت این پروژه Wagtail را بررسی کن

Or name it explicitly: *"Use the `wagtail-engineering` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`custom-cms-python-django`](https://github.com/navidamirnejat-design/custom-cms-python-django) — Custom CMS — Python / Django
- [`cms-engineering`](https://github.com/navidamirnejat-design/cms-engineering) — CMS Engineering

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
