# Commentail documentation

English · [Русский](Home-ru)

**Self-hosted comments for Wagtail CMS.** Add moderated discussions to Wagtail
Pages and registered Django models using your site's accounts, templates and styles.

> **1.4.1 Stable:** Wagtail 7.4.3+ / Django 5.2 or 6.0; Wagtail 8.0 / Django 5.2, 6.0 or 6.1; Python 3.12–3.14; file SQLite and PostgreSQL 16.
> Published 0.1.0 retains Wagtail >=7.4.3,<7.5 and Django 5.2 support.

Protect guest comments with local form checks, attempt budgets and review signals
for repeated text and link bursts. Google reCAPTCHA v2 and Yandex SmartCaptcha
are opt-in; arithmetic remains the default. Configure Django email delivery and
one background schedule through the command or your existing task queue.
Version 1.4.0 adds
[independent Commentail email settings and a test-mail command](Email-configuration),
plus [early guest rejection with rule reasons and CSV support](Rules-and-CSV).
Patch 1.4.1 corrects the PyPI description with no runtime change.
See the [current release notes](Release-1.4.1) and [1.4.0 upgrade procedure](Release-1.4.0).
Upgrading from 1.3.0 or earlier also requires the
[1.3.1 irreversible migration procedure](Release-1.3.1).

**Preparing 1.5.0:** [visual editing and Markdown](Comment-editor),
independent guest/account modes and prevention of new self-replies.
[Changes and upgrade notes](Release-1.5.0). The package is not published yet.

## Step-by-step course

The [Commentail course](https://hardcodd.net/en/blog/?series=commentail-tutorials)
covers installation, email delivery, CAPTCHA, customization and production setup
with practical examples. Start with a practice site or choose the topic you need.

[English course](https://hardcodd.net/en/blog/?series=commentail-tutorials) ·
[Курс на русском](https://hardcodd.net/blog/?series=commentail-tutorials)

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
| Give Commentail a separate backend or sender (1.4.0) | [Email configuration](Email-configuration) |
| Match the host theme | [Styling](Styling) |
| Replace markup and email layouts | [Templates](Templates) |
| Show recent comments with custom markup | [Recent comments](Recent-comments) |
| Describe published comments to search engines | [Structured data](Structured-data) |
| Supply avatars, names or CAPTCHA | [Callbacks](Callbacks) |
| Add comments to other Django models | [Object adapters](Object-adapters) |
| Understand access and stored data | [Security and privacy](Security-and-privacy) |
| Prepare a deployment | [Deployment](Deployment) |
| Understand query costs and run load checks | [Performance](Performance) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |
| Run the example and tests | [Example and testing](Example-and-testing) |
| Read the current release scope and upgrade steps | [Release 1.4.0](Release-1.4.0) |
| Understand the stable contract | [Stability](Stability) |
| Compare versions | [Changelog](Changelog) |
| See planned work | [Roadmap](Roadmap) |
| Read the initial release scope | [Release 0.1.0](Release-0.1.0) |
| Support development | [Support](Support) |

## Recommended first run

1. Complete Installation on a test site.
2. Start with **Review all**, the default moderation policy.
3. Configure [email delivery and its background schedule](Email-and-worker) before
   enabling guests. Choose a real delivery backend and one background schedule.
4. Exercise publication, a reply and an eligible edit.
5. Adapt the theme and assign site-scoped moderator rights.

Plain text or opt-in formatting, server-rendered HTML and progressive JavaScript keep integration
independent of a frontend framework. English, Russian, German, French, Spanish
and Brazilian Portuguese are available across the UI, moderation and emails;
see [Languages](Configuration#languages).
No external comments platform, Redis, Celery or CDN is required.

---

[Documentation home](Home) · [Installation →](Installation)
