# Security policy

## Reporting a vulnerability

Please **do not open a public issue, discussion or pull request** for a security problem. Report it privately with
GitHub's Private Vulnerability Reporting:

1. Open the **Security** tab of the repository that has the problem.
2. Choose **Report a vulnerability**.

If that button is missing, or you do not know which repository it is, use the
[form of SDOS](https://github.com/SuperDiamondOS/SDOS/security/advisories/new) and name the repository there.

Only the maintainers and you can see the report. You need a GitHub account.

It helps to include:

- what an attacker can do, and what they need for it (a program, a file, a device, the network);
- the steps or a small program that shows it;
- the commits of this repository and of SDOS, the platform, and whether it was QEMU or a real computer;
- the crash screen or a log, if there is one. Remove passwords and other private data first.

SDOS is a hobby project, so there is no promised response time and no reward for reports. Please give us time to fix
the problem before you publish it.

If the problem is in code from another project and is there without SDOS too, please report it to that project.

## Supported versions

Only the newest state of the `master` branch gets fixes.
