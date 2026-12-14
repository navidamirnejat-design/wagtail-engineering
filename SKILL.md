---
name: wagtail-engineering
description: "Build, secure, deploy, and extend sites and editorial products on Wagtail (Python/Django). Use when asked to build a Wagtail site, page model, StreamField block, snippet, workflow, API, multi-site setup, or to review one for security, permissions, performance, accessibility, Persian/RTL, or marketplace packaging. Also use when comparing Wagtail with Django admin, Craft, Statamic, WordPress, or a custom CMS. Persian triggers: «واگتال»، «سایت با Wagtail»، «جنگو سی‌ام‌اس»، «مدل صفحه واگتال»، «استریم‌فیلد»، «امنیت واگتال»، «واگتال فارسی»."
---

# Wagtail Engineering

Wagtail is an open-source CMS built on Django. It gives you a mature page tree, StreamField for flexible content, workflows, revisions, permissions, and a clean API — while letting you use the full Django ecosystem for everything else. It is the best choice for Python teams that need an editorial CMS without giving up control of the application layer.

**Current baseline (verify):** Wagtail 8.1.x, Django 6.1 (also 5.2 LTS), Python 3.11+. Wagtail's admin is translated into many languages, including Persian.

## When to use this skill

- Building a Wagtail site, page model, StreamField block, or snippet.
- Adding editorial workflows, permissions, or multi-site.
- Building a headless API or integrating Wagtail into an existing Django app.
- Auditing security, performance, accessibility, or i18n.
- Choosing between Wagtail, Django admin, Craft, Statamic, and WordPress.
- Packaging a Wagtail site/starter for clients.

## Non-negotiables

1. **Use a custom user model from day one.** Retrofitting `AUTH_USER_MODEL` is painful.
2. **`DEBUG=False`, real `SECRET_KEY`, `ALLOWED_HOSTS`, HTTPS in production.**
3. **Django's auth is the foundation; do not invent your own.** Add 2FA via `django-otp`/`wagtail-2fa` or SSO.
4. **Page permissions propagate down the tree.** Model them deliberately; test with real groups.
5. **Rich text and StreamField output must be sanitized.** `|safe` is a security decision.
6. **Uploads are validated and non-executable.** Serve media from object storage or a hardened web server.
7. **Every page type has a template and a migration path.** StreamField schema changes need data migrations.
8. **The page tree is not a database.** Keep depth reasonable; use snippets/relations for reusable data.
9. **Cache + image renditions are performance features, not afterthoughts.**
10. **Backups include the database and media; restore is tested.**

---

## Stack baseline

| Layer | Default | Notes |
|---|---|---|
| Language | Python 3.12/3.13 | 3.11 minimum |
| Framework | Django 6.1 or 5.2 LTS | Check Wagtail compatibility |
| CMS | Wagtail 8.1.x | Pin the minor version |
| Database | PostgreSQL 16/17 | SQLite for dev only |
| Cache/queue | Redis + Celery (optional) | Cache is required at scale |
| Search | Postgres full-text or Elasticsearch/OpenSearch | Built-in for small sites |
| App server | Gunicorn or Uvicorn | Behind Nginx |
| Static/media | WhiteNoise + S3/R2, or Nginx | Never serve media from Django in production |

### Project structure

```
mysite/
├── manage.py
├── mysite/
│   ├── settings/
│   │   ├── base.py
│   │   ├── dev.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── home/
│   ├── models.py
│   ├── blocks.py
│   ├── templates/
│   └── migrations/
├── search/
├── media/
├── static/
├── requirements.txt
└── .env.example
```

---

## Build workflow

1. **Content model** — page types, StreamField blocks, snippets, taxonomies, workflows, user groups.
2. **Scaffold** — `wagtail start mysite`, create apps, set `AUTH_USER_MODEL`, configure DB/Redis.
3. **Page models** — fields, panels, `parent_page_types`/`subpage_types`, `max_count`, slugs.
4. **StreamField** — block types and templates; keep blocks small and reusable.
5. **Snippets** — reusable content not in the page tree (authors, categories, settings).
6. **Templates** — base layout, page templates, `include_block`, RTL, accessibility.
7. **Workflows/permissions** — groups, page permissions, moderation, publishing.
8. **API/headless** — v2/v3 API or custom DRF/Ninja endpoints.
9. **Security/performance pass** — `check --deploy`, cache, renditions, indexes.
10. **Deploy** — migrations, collectstatic, update_index, health checks, backups.

### Useful commands

```bash
pip install wagtail
wagtail start mysite
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
python manage.py makemigrations
python manage.py migrate
python manage.py collectstatic
python manage.py check --deploy
python manage.py update_index
python manage.py wagtail_update_image_renditions
```

---

## Content modeling

### Page model

```python
from django.db import models
from wagtail.admin.panels import FieldPanel, MultiFieldPanel
from wagtail.fields import StreamField
from wagtail.models import Page
from .blocks import BodyBlock


class ArticlePage(Page):
    subtitle = models.CharField(max_length=255, blank=True)
    cover = models.ForeignKey(
        "wagtailimages.Image",
        null=True,
        blank=True,
        on_delete=models.SET_NULL,
        related_name="+",
    )
    body = StreamField(BodyBlock(), use_json_field=True)

    parent_page_types = ["home.HomePage"]
    subpage_types = []
    max_count = None

    content_panels = Page.content_panels + [
        FieldPanel("subtitle"),
        FieldPanel("cover"),
        FieldPanel("body"),
    ]

    promote_panels = Page.promote_panels
    settings_panels = Page.settings_panels
```

### StreamField blocks

```python
from wagtail import blocks
from wagtail.images.blocks import ImageChooserBlock


class HeadingBlock(blocks.StructBlock):
    text = blocks.CharBlock(max_length=200)
    level = blocks.ChoiceBlock(choices=[("h2", "H2"), ("h3", "H3")], default="h2")


class RichTextBlock(blocks.RichTextBlock):
    class Meta:
        template = "blocks/rich_text.html"


class BodyBlock(blocks.StreamBlock):
    heading = HeadingBlock()
    paragraph = RichTextBlock()
    image = ImageChooserBlock()
```

Render with `{% include_block block %}`; give every block a template or a sensible default. Do not render raw block HTML without sanitization.

### Modeling rules

1. **Pages are for routable content.** Snippets for reusable non-routable data (authors, categories, global settings).
2. **`parent_page_types`/`subpage_types`** prevent editors from creating nonsense structures.
3. **`max_count`** for singletons (homepage, contact page).
4. **StreamField for flexible content**, not for every field. Fixed fields are easier to query and validate.
5. **Use `use_json_field=True`** (default in modern Wagtail) and plan migrations for block changes.
6. **Keep page depth < 5–6** for performance and editor sanity.
7. **Use `Page.content_panels` + `promote_panels` + `settings_panels`** consistently.
8. **Preview modes** for editors; test them with real data.
9. **Workflows** for approval; permissions for who can publish.
10. **API fields** explicitly; never expose the whole model by default.

---

## Auth, permissions, workflows

- Django auth: users, groups, permissions. Wagtail extends it with page permissions, collection permissions, and workflow.
- **Page permissions propagate down the tree.** A group with edit access to a parent can edit descendants unless overridden.
- **Collection permissions** control images/documents by collection.
- **Workflow**: submit for moderation, approve/reject, publish. Configure per page type.
- **Locking**: editors can lock pages; respect it in custom actions.
- **Custom user model**: set `AUTH_USER_MODEL` before the first migration.
- **2FA**: not built-in. Use `django-otp` + `wagtail-2fa` or an SSO proxy; enforce for staff.
- **SSO**: `django-allauth`/OIDC/SAML; map groups to Wagtail groups carefully.
- **API auth**: session for same-origin; token/API key for headless; scope and rate-limit.

Permission check example:

```python
from wagtail.models import Page

page = Page.objects.get(id=page_id)
if not page.permissions_for_user(request.user).can_edit():
    raise PermissionDenied
```

```python
if not request.user.has_perm("home.change_articlepage"):
    raise PermissionDenied
```

---

## Security

### Django production settings

```python
DEBUG = False
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
ALLOWED_HOSTS = ["example.com", "www.example.com"]
CSRF_TRUSTED_ORIGINS = ["https://example.com"]
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
CSRF_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_REFERRER_POLICY = "strict-origin-when-cross-origin"
X_FRAME_OPTIONS = "DENY"
```

- Run `python manage.py check --deploy` in CI; fix warnings.
- Set `WAGTAILADMIN_BASE_URL` so emails/notifications link correctly.
- Change the admin URL from `/admin/` if it reduces noise, but do not treat obscurity as security.
- Put `/admin/` behind VPN/IP allowlist for sensitive sites.
- **Sessions**: database/cache backend, rotate on login, expire idle admins.
- **Password validators**: length, common password, numeric, similarity; add breach checks if available.
- **Rate limiting**: `django-axes` or proxy-level limits for login and password reset.
- **CSRF**: Django middleware on; templates use `{% csrf_token %}`.
- **XSS**: Django templates autoescape; audit `|safe`, `mark_safe`, rich text, and StreamField HTML. Sanitize with `nh3`/`bleach` where needed.
- **Uploads**: validate extension/MIME/size; use `ImageField`/`Document`; serve media from S3/R2 or Nginx with no execution; scan if public uploads.
- **SSRF**: any remote image/import feature needs allowlists and private-IP blocking.
- **Secrets**: environment variables, not settings.py; rotate `SECRET_KEY` only with a session/data plan.
- **Admin exposure**: `django-admin-honeypot` is not a substitute for auth; use 2FA/SSO.
- **CSP**: `django-csp` with a nonce-based policy; avoid `unsafe-inline`.
- **Headers**: HSTS, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `frame-ancestors`.

### Wagtail-specific

- Private pages: use page privacy (`set_privacy`) and test anonymous access.
- API: v2 exposes only `api_fields`; v3 adds schema discovery. Review what is exposed.
- Image/document URLs: Wagtail's rendition URLs are public if media is public; use protected serving for private assets.
- Form builder: CSRF + spam protection; do not expose submissions.
- Audit log: Wagtail records admin actions; ship it off-box and review.

---

## Performance

1. **Query optimization**: `Page.objects.live().public().specific()`; `select_related`/`prefetch_related`; avoid `specific()` in loops without prefetch.
2. **Page tree**: keep depth reasonable; use `path`/`depth` indexes; avoid huge sibling lists.
3. **Cache**: `cache_page`, template fragment cache, Redis; cache navigation and settings.
4. **Images**: renditions at upload or on demand; pre-generate common sizes; WebP/AVIF; CDN.
5. **Search**: Postgres full-text for small sites; Elasticsearch/OpenSearch for large; update the index on publish.
6. **Static files**: WhiteNoise or Nginx/S3; hashed filenames; Brotli/gzip.
7. **Media**: S3/R2 + CDN; never serve large files through Django.
8. **Database**: indexes on slug, path, first_published_at, custom filter fields; connection pooling (PgBouncer) at scale.
9. **Background jobs**: Celery for emails, imports, image processing, index updates.
10. **Revisions**: prune old revisions; they grow with every save.

Measure: TTFB, query count per page, cache hit ratio, rendition generation, search latency.

---

## Internationalization and RTL

- Wagtail uses Django's `Locale` model and `TranslatableMixin` for pages/snippets.
- Enable `WAGTAIL_I18N_ENABLED = True`, configure `LANGUAGES`, `WAGTAIL_CONTENT_LANGUAGES`.
- Use `wagtail-localize` for translation workflows; machine translation is optional and reviewable.
- Language switcher: `page.get_translations()` / `get_translation(locale)`.
- Set `hreflang` and canonical per locale.
- Persian/RTL: `lang="fa" dir="rtl"`, Vazirmatn, logical CSS, Shamsi dates, Persian digits, normalized search (ی/ک).
- Wagtail admin supports Persian (`fa`) — verify coverage for the version you pin.
- Store UTC; convert for display. Use a tested Jalali library.

---

## Deployment and operations

### Standard deploy

```bash
pip install -r requirements.txt
python manage.py migrate --noinput
python manage.py collectstatic --noinput
python manage.py update_index
python manage.py check --deploy
```

- Gunicorn/Uvicorn behind Nginx; set `--workers` from CPU/RAM; enable keep-alive.
- Static: WhiteNoise or Nginx/S3; media: S3/R2 or Nginx.
- Postgres backups (WAL/pg_dump) + media backups; restore tested.
- Redis for cache/sessions (and Celery broker if used).
- Celery worker + beat for async tasks; health checks.
- Logging: structured JSON, Sentry, access logs, slow query log.
- Zero-downtime: release directory + symlink; run migrations before switch; keep previous release.
- Health checks: `/health/` for app, DB, cache, storage.
- Security headers at Nginx/CDN; TLS; HSTS.

### Upgrade procedure

1. Read Wagtail/Django release notes and deprecations.
2. Back up DB + media.
3. Update in staging; run migrations, `check --deploy`, tests.
4. Smoke-test admin, pages, API, search, forms.
5. Deploy; run migrations/collectstatic/update_index; clear cache.

---

## Headless / API

- Wagtail API v2: read-only, exposes `api_fields`; enable per page type.
- API v3: schema discovery, pages, images, documents; check auth and exposure.
- For write APIs, use Django REST Framework or Django Ninja with explicit serializers/permissions.
- Never expose drafts/private pages; filter by `live()` and `public()`.
- Rate-limit public endpoints; cache GET responses.
- Use token auth for server-to-server; do not put admin sessions in a SPA.

---

## Productization and marketplace notes

- **License**: BSD-3-Clause, free. No per-site fee; you own hosting/support.
- **What sells**: Wagtail starter kits, industry sites, editorial tools, and Django-based SaaS. The Iranian buyer pool for Python scripts is smaller than PHP, but competition is lower.
- **Packaging**: installer/fixture, demo content, docs, `.env.example`, Docker option, upgrade path.
- **Support**: Python hosting is less common on Iranian shared hosts; recommend a VPS/Docker and document it.
- **Client handoff**: admin guide, roles, backup/restore, update procedure.

---

## Common pitfalls

1. `DEBUG=True` in production (secrets, SQL, stack traces).
2. No custom user model, then needing one later.
3. StreamField schema changes without data migrations.
4. Page tree too deep/wide → slow admin and menus.
5. N+1 queries from `specific()`/relations in loops.
6. No 2FA on `/admin/`; no rate limiting on login.
7. `|safe`/`mark_safe` on editor HTML → XSS.
8. Media served from Django in production.
9. Image renditions generated on every request; no cache.
10. Revisions table growing unbounded.
11. API exposing drafts/private pages.
12. Celery/queue not running for imports/emails.

---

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

## References

- Wagtail 8.x docs: page models, StreamField, snippets, permissions, workflows, i18n, performance, API v3, deployment, audit log.
- Django 6.1/5.2 docs: auth, security, cache, sessions, `check --deploy`.
- `wagtail-localize`, `django-otp`, `wagtail-2fa`, `django-csp`, `django-axes`.
- OWASP Top 10 / ASVS; WCAG 2.2.
