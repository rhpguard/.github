## RHP Guard — a shield for site owners, a wall for attackers

Most WordPress break-ins end the same way: an attacker uploads a `.php` file and the server runs it. Since October 2026 there are also critical flaws in the PHP interpreter itself (CVE-2026-109618, CVE-2026-109619) that fire before any site code runs. No security plugin can stop them, because plugins live inside PHP.

**Our answer:** we audit and clean the site, then move it to **RustyPress** — a compiled Rust program that serves the same site **with no PHP interpreter on the server**. Look, URLs, content, media and the dashboard stay. An uploaded `.php` file has nothing to run it.

### What we do

| | |
|---|---|
| 🔎 **Audit** | Read-only review of a copy of the files and the database. Every file compared with the official release of WordPress, plugins and themes. Administrator accounts, sessions, application passwords, weak passwords, outdated plugins, scripts in content. Clear findings — we never claim a site is "clean", because nobody honest can guarantee that. |
| 🛡️ **Migration to RustyPress** | Your WordPress site as a Rust program, with no PHP and no Zend Engine on the server. Writing posts, uploading images and editing in Divi work as before. New code (plugins, updates) goes through a check and a rebuild — it never reaches the server through the back door. |
| 🚨 **Guard** *(pilot)* | Changes caught the moment they are written: a new administrator, key settings changed, an injected script — with an alert for the owner. |

Built in from day one: **upload quarantine** (a file whose content does not match its extension, or that contains code, never reaches the site) and a **login brute-force brake** (wp-login and XML-RPC).

### Measured, not promised (November 2026)

| What we checked | Result |
|---|---|
| Real business site in a pilot (WordPress + Divi) | **16 of 17** URLs byte-identical to PHP 8.5 |
| Image upload in the dashboard (thumbnails) | **27 of 27** files identical to PHP |
| Divi Visual Builder | opens and saves exactly as in PHP |
| WebP images | **224/224** lossy and **47/47** lossless files identical to PHP 8.5 |
| PHP processes on the server | **0** |
| Page served from the program's cache | about **0.4 ms** |

Pages computed live are still slower than in PHP today. We are working on it, and we always measure your site before you decide. Full log: [STATUS.md](https://github.com/rhpguard/rhpguard/blob/main/STATUS.md).

### How it works for a site owner

1. Order an **audit** at [rhpguard.io](https://rhpguard.io/en-audit).
2. Get a report: what we checked, what we found, what can be migrated and what cannot yet.
3. Decide on the migration. You approve the switch; the previous version stays available to roll back.

### What we do not promise

We do not promise "100% security". We remove a whole class of attacks (PHP code execution on the server) and show you what migration does not fix: weak passwords, outdated plugins, flaws in WordPress's own logic.

### Links

[rhpguard.io](https://rhpguard.io/en) · [Audit](https://rhpguard.io/en-audit) · [RustyPress](https://rhpguard.io/en-rustypress) · [Pricing](https://rhpguard.io/en-pricing) · [Demo](https://rhpguard.io/en-demo) · [FAQ](https://github.com/rhpguard/rhpguard/blob/main/FAQ.md) · [Report a vulnerability](https://github.com/rhpguard/rhpguard/blob/main/SECURITY.md) · help@rhpguard.io

Closed source. RHP Guard and RustyPress are owned by ATRUOS sp. z o.o. (Poland).
