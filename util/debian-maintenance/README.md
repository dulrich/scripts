# util debian-maintenance

Interactive APT maintenance for Debian-family systems. It must run as root on a terminal; run unprefixed as a normal user it re-executes itself under `sudo`. `util debian-maintenance --help` prints the short usage.

## Steps

Each destructive step is simulated first and then asks for its own confirmation. A bare Enter takes the default named below; end of input always means no:

1. `apt-get update`, then upgrade (default yes) and full-upgrade (default yes when it removes nothing, else no).
2. Old-kernel cleanup. The keep-set protects it: the newest two installed kernels and the running kernel are always kept. (The boot-critical package guard, which refuses any removal that would take out what the system needs to boot, covers full-upgrade and autoremove.) Default yes.
3. Autoremove of packages no longer required, with their config files. Default no.
4. A sweep of `rc`-state kernel packages (old `linux-image-*` and `linux-modules-*` that were removed but not purged), purged behind a confirm. Only exact `rc` status is considered, never the running kernel. Default yes.
5. APT archive cleanup: a preview with `apt-get -s autoclean` and one confirm to run it (default yes), then a separate confirm for a full `apt-get clean` (default no).
6. Journal: prints `journalctl --disk-usage` and, behind its own confirm, vacuums archived journal files down to 200M. The confirm defaults to yes when the journal uses more than 200M, else to no. Skipped when `journalctl` is absent or its usage cannot be read.
7. A closing print-only NEXT STEPS block: when a reboot is pending (the reboot-required marker, or the running kernel is not the newest installed one) it prints the reasons and the command to re-run after rebooting, with the kernel purge predicted for that run; otherwise it says no reboot is pending. It never prompts or changes anything.

## `--yes`

`util debian-maintenance --yes` answers every prompt with its default, exactly as pressing Enter throughout would. It needs root but no terminal. Package configuration questions are not asked, and a config file you changed is kept. It never reboots. A closing SKIPPED block lists what it left for a manual run: a full-upgrade that would remove packages, autoremove candidates, and anything a safety guard refused.

## `--report`

`util debian-maintenance --report` is the read-only mode. It needs no root and no terminal, runs no `apt-get update` and changes nothing. It prints one JSON object on stdout and exits 0, with these top-level keys: `host`, `indexAgeSeconds` (age of the newest APT list file, or `-1`), `upgradable`, `securityUpgradable`, `autoremovable`, `rcKernels` and `rebootRequired`.

## Exit codes

- `0` success
- `1` not run as root, no interactive terminal (without `--yes`), or a step failed (a failing command's own exit status is passed through)
- `2` a usage error (one argument at most: `--yes` or `--report`)

## Requirements

`perl` with `JSON::PP`, both part of a standard Debian install, plus `apt`, `apt-get` and `dpkg`.
