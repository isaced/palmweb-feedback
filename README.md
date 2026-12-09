# PalmWeb Feedback

**English** | [简体中文](./README.zh-CN.md)

Issue tracker for **PalmWeb** — domain and site assets in one calm place.

PalmWeb is an iPhone and iPad app that tracks domain expiry, DNS, certificates
and email authentication for the domains and sites you own. Eleven lookups open
without setup, 22 agent-readiness checks explain what AI crawlers can find, and
the checks run on your device: no account, no ad SDK, no cross-app tracking.

- **Website**: https://palmweb.isaced.com
- **App Store**: https://apps.apple.com/app/id840781631
- **Support & FAQ**: https://palmweb.isaced.com/support
- **Privacy policy**: https://palmweb.isaced.com/privacy

## Report a bug or request a feature

Open an issue: **https://github.com/isaced/palmweb-feedback/issues/new**

Before filing, check the [support page](https://palmweb.isaced.com/support) —
it covers the app's deliberate boundaries (why a domain can be "possibly
available" without a price, why Ping can show loss on a live site, why only the
certificate the host returns is inspected, and why a missing DKIM selector is
not proof of misconfiguration).

A useful report includes:

- The domain, hostname or IP you were checking (public data only).
- Which check or screen it was: registration, DNS, propagation, SSL, email
  authentication, ping, traceroute, IP, share preview or agent readiness.
- The time of the check and your time zone.
- What you expected, and what the app showed instead.
- App version, device and iOS version; a screenshot helps.
- Whether the interface was English or Chinese.

Please do **not** include credentials, API keys, private keys, or anything you
are not authorised to share. Reports about domains you do not own may not be
actionable.

## What belongs elsewhere

- **Refunds and billing**: handled by Apple — use *Report a Problem* on your
  App Store receipt. https://reportaproblem.apple.com
- **Domain registration, renewal or DNS edits**: PalmWeb is read-only and does
  not sell or change domains.
- **Security issues**: please report privately to the maintainer instead of
  opening a public issue.
