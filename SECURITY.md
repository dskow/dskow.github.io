# Security Policy

This repository holds the source for a personal blog: a static
[Jekyll](https://jekyllrb.com/) site published with GitHub Pages at
<https://dskow.github.io>. One person maintains it in their spare time.
There are no user accounts, no server-side code and no database, but
reports about anything that could put visitors or the repository at risk
are welcome.

## Supported Versions

The site is published straight from the default branch. It has no
releases or versioned builds, so only what is currently live is
supported.

| Version                                  | Supported          |
| ---------------------------------------- | ------------------ |
| `master` branch / the live site          | :white_check_mark: |
| Older commits, forks, mirrors and copies | :x:                |

If you find an issue in an old commit, please check whether it still
exists on `master` before you report it.

## Reporting a Vulnerability

**Please do not open a public issue, pull request or discussion for a
security problem.**

Report it privately through GitHub:

1. Go to the [Security tab](https://github.com/dskow/dskow.github.io/security)
   of this repository.
2. Click **Report a vulnerability**.
3. Fill in the form.

If that option isn't available to you, contact the maintainer through the
email link in the site footer and put `SECURITY` in the subject line.

Please include:

- The affected page, file or URL
- What kind of issue it is (for example DOM-based XSS, an exposed secret
  or an unsafe workflow)
- Steps to reproduce it, or a proof of concept
- What an attacker could do with it, and any preconditions
- Whether you want to be credited, and under what name

## What to Expect

This is a one-person, best-effort project, so these are targets rather
than guarantees:

| Step                    | Target                                            |
| ----------------------- | ------------------------------------------------- |
| Acknowledge your report | Within 7 days                                     |
| Initial assessment      | Within 14 days                                    |
| Status updates          | At least every 14 days until it's resolved        |
| Fix or mitigation       | Depends on severity; critical issues come first   |

**If the report is accepted,** the fix goes to `master` and reaches the
live site on the next GitHub Pages build. A vulnerable page may be taken
offline until a proper fix is ready. Where it makes sense, a GitHub
Security Advisory will be published after the fix, crediting you if you
want credit.

**If the report is declined,** you'll get a short explanation, for
example that the issue is out of scope, can't be reproduced or has no
real security impact. If you disagree, reply with more detail and the
report will be looked at again.

There is no bug bounty or paid reward for reports.

## Scope

**In scope:**

- The HTML, Liquid templates, layouts, includes and styles in this
  repository
- The client-side JavaScript and interactive pages hosted here (for
  example `gridlock.html`, `ludus-logicae.html` and `engine-test.js`)
- Secrets, tokens or credentials committed to the repository or its
  history
- GitHub Actions workflows or other repository configuration in this
  repository
- Dependencies in `Gemfile` / `Gemfile.lock`, when the vulnerability
  actually affects the built site

**Out of scope:**

- GitHub Pages, GitHub.com and their infrastructure. Report those to
  [GitHub's bug bounty program](https://bounty.github.com/).
- Vulnerabilities in Jekyll or in the upstream theme itself. Report those
  to the upstream project; you're welcome to send a note here as well.
- Any site or domain not served from this repository
- HTTP response headers, TLS settings and other server configuration
  that GitHub Pages controls and a site owner can't change
- Clickjacking on pages that have no state-changing actions
- Denial of service, load testing and spam
- Social engineering or phishing of the maintainer or GitHub staff
- Output from automated scanners without a demonstrated, exploitable
  impact
- Outdated dependencies with no exploitable path in the published site

## Safe Harbor

Good-faith security research that follows this policy is welcome. If you:

- Test only against this repository and the published site
- Don't degrade the site for other visitors and don't run high-volume
  automated scans
- Don't access, change or keep data that isn't yours
- Give reasonable time for a fix before disclosing publicly

then your research won't lead to any complaint or legal action from the
maintainer. If something isn't clear, ask through the reporting channel
before you go further.

## Coordinated Disclosure

Please wait until a fix is live, or 90 days have passed since your
report, before disclosing the issue publicly, whichever comes first. If
more time is needed, the maintainer will ask you for it and explain why.
