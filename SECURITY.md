# Security

Some AYDO-Linux packages install helpers that run as root through `pkexec` or ask for `sudo`
during install. Please report problems with those, or anything else that could let one user
affect another or the system, privately.

## Reporting

- Members: open an issue in the affected repository with "Security:" at the start of the title,
  or contact an organization owner directly. The repositories are private, so the issue is only
  visible to members.
- Others: contact an organization owner through GitHub.

Include the package and version (`aydo-ext list`), your distro and what you found.
Please don't publish details until a fix is released.
