# Security Policy

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.**

Use GitHub's private vulnerability reporting instead:

1. Open the repository's **Security** tab or go directly to
   [Report a vulnerability](https://github.com/iamteedoh/piSysStatus/security/advisories/new).
2. Provide the details requested below.

If private reporting is unavailable, contact the maintainer through the
[iamteedoh GitHub profile](https://github.com/iamteedoh).

## Triage expectations

This is a solo-maintained open-source project handled on a **best-effort**
basis. Valid security reports are prioritized as time permits. There is no paid
bug bounty program.

## What to include

- A clear description of the vulnerability and its potential impact
- Reproduction steps or a minimal proof of concept
- The affected release tag, commit SHA, OS/platform, and component
- A suggested remediation, if known

Never include live bearer tokens, passwords, SSH keys, kubeconfigs, private
hostnames, or unredacted personal data in a report.

## Security-sensitive areas

piSysStatus runs as a privileged system service on the host it monitors, so
the most sensitive surfaces are:

- `install.sh`, which runs `apt-get`, writes to `/etc/systemd/system/`, and
  reloads systemd via `sudo`
- `pi-status.service`, which runs the display loop as `root` for I2C access
- Subprocess execution in `pi_status.py` (the `vcgencmd` temperature fallback)
- Reads of `/sys/class/thermal` and the outbound UDP socket used to discover
  the local IP address
- Third-party dependency handling in `requirements.txt`

## Supported versions

Security fixes land on `main` and ship in the next tagged release. Please test
against the latest release or `main` before reporting a vulnerability.
