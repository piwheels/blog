Yesterday evening I received two emails: first from [vigihq.com](https://vigihq.com/) and the second
from [Anthropic](https://anthropic.com) warning me of a number of malicious PyPI packages targeting
piwheels builders. Thanks to both for the detailed reports.

## Releases on 19 December: credential stealers

Packages `qorin-ui`, `qorin-widgets`, `quartz-tools` and `orbit-sync` ran on four of our builders:

  - Their `setup.py` searched for secrets: tokens, SSH keys, cloud credentials
  - They also added desktop autostart entries to persist
  - They found nothing worth taking, and the builders have no desktop session, so the autostart
    entries never ran

Six related packages (`cobalt-sync`, `driftlink`, `hexrelay`, `nexo-utils`, `nimbus-link` and
`pexalink`) came from the same campaign.

We don't store any credentials on the builder Pis.

## Releases on 21 December: remote access

Packages `ci-warden`, `buildforge-cli`, `deploykite` and `stagecraft-ci` all claimed to be
"Lightweight CI/CD pipeline helpers":

  - At build time, `setup.py` sent the attacker a check-in with the host, user, platform, Python
    version and working directory
  - If the reply started with `CMD:`, the payload ran it with `subprocess.run(..., shell=True)` and
    sent the output back. That gave the attacker a remote shell on the builder.
  - The payload had a sandbox check meant to avoid analysis environments, but it never flagged our
    builders, so even the first release (0.1.0) ran its payload
  - Version 0.1.1 went further and added a deliberate bypass: if the home directory contains
    "piwheels", always run. That means it was aimed at piwheels specifically.
  - Later versions added more bypasses, such as a `pip-wheel-` working-directory check, plus a
    Windows PowerShell variant.

The payload ran on four builders between 14:38 and 17:07 UTC. We can't tell whether the attacker
sent any commands, so we treated those builders as compromised.

## PyPI quarantine

In 2024, PyPI introduced [project quarantine](https://blog.pypi.org/posts/2024-12-30-quarantine/), a
holding state for projects PyPI suspects of being malicious. The project disappears from the simple
index, so `pip install` can't find it, and its files can't be downloaded through normal channels.

PyPI quarantined the 21 December packages between 17:03 and 17:06 UTC, but piwheels didn't know about
quarantine yet: we built another release at 17:07, and nothing removed the files we'd already built.

## Impact and response

A builder under the attacker's control could have tampered with wheels it built afterwards, so every
build those builders made after their first malicious run (around 600 versions) was deleted and has
been rebuilt.

All builders were reprovisioned, and the 14 packages were skipped and removed.

The attack was on piwheels itself rather than piwheels users. The payloads ran in `setup.py` at build
time, and the wheels themselves contained no malicious code, so anyone who installed one was not
affected. Our logs show 33 downloads of these files, and none came from pip: they were fetches by
crawlers, security scanners and cloud hosts, mostly within minutes of each build.

piwheels now follows PyPI's quarantine events, so in future, quarantined projects and releases will
be skipped and their files removed as soon as PyPI reports the quarantine. We also show a banner on
the project page:

<figure class="block-image">
<img src="images/quarantined-project.webp" />
<figcaption>Quarantined project on piwheels.org</figcaption>
</figure>

I have also introduced a delay for builds of brand new projects so PyPI's malware checks have a
chance to act first.

## Email address

It was noted in the two emails I received that the email address listed on the FAQ page did not work
— I had previously set up a forwarder for `ben@piwheels.org` but discontinued use of email on the
domain name. I have corrected this on the FAQ page and used my personal email address.

## Next steps

Following PyPI's quarantine status closes the gap that let us keep building and serving these
packages, but the underlying problem remains: building a package from source can mean running
arbitrary code, most commonly via `setup.py`. I'm looking at ways to limit what that code can do,
including blocking network access during builds and isolating each build.

piwheels is maintained by one person in their spare time, so last month I applied to Anthropic's
Claude for Open Source program for help with this work. <s>I haven't heard back yet.</s>

**Update: I have now been granted access to the Claude for Open Source Program. Thanks, Anthropic!**