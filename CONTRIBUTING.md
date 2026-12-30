# Contributing

Bug reports, fixes and better documentation are all welcome. This is a hobby project, so an answer can take a while.
Please follow the [code of conduct](https://github.com/SuperDiamondOS/.github/blob/master/CODE_OF_CONDUCT.md).

**Found a security problem?** Do not open an issue. Report it privately, as the security policy in the **Security** tab
of the repository says.

## Which repository?

| The problem or idea is about | Repository |
|---|---|
| the kernel, drivers, desktop, or anything that happens without an expansion | [SDOS](https://github.com/SuperDiamondOS/SDOS) |
| one expansion, such as Python, Java or Linux programs | its own, `src-expansion-...` |
| a program that behaves the same way on other systems | the project that makes this program |

If you are not sure, choose one; we can move it. Questions fit best into the
[discussions of SDOS](https://github.com/SuperDiamondOS/SDOS/discussions).

## Reporting a bug

Look through the issues of the repository first, then use the bug report form. The most useful things are the steps that
cause it, the commits of the expansion and of SDOS, the platform, and whether it was QEMU or a real computer. Remove
passwords and other private data from logs and pictures.

## Changing something

For anything large, open an issue first, so that nobody works for nothing. Small fixes can go straight to a pull request.

1. Fork the repository and make a branch from `master`.
2. Put your clone into `src_expansions/` of SDOS, in the folder that the README of the expansion names, and build it as
   that README says. The rest is in [BUILD.MD](https://github.com/SuperDiamondOS/SDOS/blob/master/BUILD.MD) of SDOS.
3. Make the change. Keep it to one topic, and write like the code around it.
4. Start SDOS with it, in QEMU or on a real computer, and try what you changed.
5. Open a pull request against `master` and fill in the template.

Do not commit what the build makes or downloads, disk images, or passwords and keys.

Changes to SDOS itself follow
[its own guide](https://github.com/SuperDiamondOS/SDOS/blob/master/CONTRIBUTING.md).

## Code from others

Only add code that you may add, with a license that fits the one of the repository. Code from other projects goes into
its own folder in `vendor/`, with a `vendor.json` and its license texts in `licenses/`. Never add proprietary files, such
as games, firmware, fonts or programs whose license does not allow it. Many expansions download the original when they are
built instead; keep it that way.

Your contribution is published under the license of the repository, see its `LICENSE`.
