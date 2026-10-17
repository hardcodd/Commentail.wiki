# Commentail documentation

**Self-hosted comments for Wagtail CMS.** Add moderated discussions to Wagtail
Pages and registered Django models using your site's accounts, templates and styles.

> **0.1.0 compatibility:** Wagtail >=7.4.3,<7.5 · Django 5.2 · Python 3.12–3.14.
> Wagtail 8.0 is outside this release. PyPI publication is pending.

## Find your guide

| Your task | Guide |
| --- | --- |
| Connect a Wagtail site | [Installation](Installation) |
| Choose site/page behavior and Python options | [Configuration](Configuration) |
| Review messages and delegate access | [Moderation](Moderation) |
| Maintain word rules in bulk | [Rules and CSV](Rules-and-CSV) |
| Understand guest verification | [Guest comments](Guest-comments) |
| Understand threads and edit restrictions | [Replies and editing](Replies-and-editing) |
| Deliver email and schedule cleanup | [Email and worker](Email-and-worker) |
| Match the host theme | [Styling](Styling) |
| Replace markup and email layouts | [Templates](Templates) |
| Describe published comments to search engines | [Structured data](Structured-data) |
| Supply avatars, names or CAPTCHA | [Callbacks](Callbacks) |
| Add comments to other Django models | [Object adapters](Object-adapters) |
| Understand access and stored data | [Security and privacy](Security-and-privacy) |
| Prepare a deployment | [Deployment](Deployment) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |
| Run the example and tests | [Example and testing](Example-and-testing) |
| Read release scope | [Release 0.1.0](Release-0.1.0) |
| Support development | [Support](Support) |

## Recommended first run

1. Complete Installation on a test site.
2. Start with **Review all**, the default moderation policy.
3. Configure SMTP and schedule the worker before enabling guests.
4. Exercise publication, a reply and an eligible edit.
5. Adapt the theme and assign site-scoped moderator rights.

Plain text, server-rendered HTML and progressive JavaScript keep integration
independent of a frontend framework. English and Russian UI are included.
No external comments platform, Redis, Celery or CDN is required.

---

[Documentation home](Home) · [Installation →](Installation)
