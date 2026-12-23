# Changelog

Notable changes to this setup, in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
format. A version is a dated tag (`vYYYY.MM.DD`) marking a state that was
applied to the laptop and verified with `verify-setup`; there are no GitHub
releases, and `main` is what a fresh install runs.

## [Unreleased]

### Added

- `system/99-panic.conf`: hard and soft lockups panic, and the machine reboots
  10 s later with the crash log in EFI pstore; `verify-setup` checks the
  settings, the pstore backend and that no crash report is waiting.
- The libvirt `default` storage pool is created at `/var/lib/libvirt/images`,
  so `verify-setup` passes right after a fresh setup instead of waiting for the
  first virt-manager start.
- `system/containerd-config.toml` turns off containerd's Kubernetes CRI plugin,
  whose stream server listened on a random 127.0.0.1 port; with docker.io
  installed, the Docker files are redeployed on every re-run, also without
  `--groups all`.

### Changed

- snapd's experimental AppArmor prompting is turned off until Ubuntu ships a
  kernel without the use-after-free in its notification listener.
- `.gitattributes` keeps every file LF, also in Windows checkouts; CI runs on
  pushes to `main` and on every pull request, so no commit is checked twice,
  and a newer push to a pull request cancels its older run.
- The private-address check in `validate.yml` covers every file except the
  Markdown docs instead of five extensions, so `configs/ssh/config` is checked.
- The README says to install Homebrew first and to run `setup-github.sh` at
  the end.
- Neovim 0.12 and tree-sitter-cli come from Homebrew: the 26zl/nvim config
  needs 0.12 and apt ships 0.11. `verify-setup` checks the Neovim version,
  setup restores the plugins from `lazy-lock.json`, `update.sh` refreshes the
  Kali image, and Caffeine v61 and Nordzy-cursors v2.5.0 are the new pins.

### Fixed

- `setup-github.sh`, which `apply-user.sh` runs on every re-run, no longer
  overwrites a git name or email that is already set with the GitHub login.
- The TOML, JSON and shell syntax checks in `validate.yml` failed silently: a
  failing check in an `&&` list does not stop `set -e`, so a broken file passed
  unless it was the last one. Each result is tested now, and the loops read
  `find` and `packages/apt.txt` line by line instead of word-splitting them.
- The daily ClamAV signature update is retried every ten minutes, up to four
  runs in all, when it runs before the network is up; `verify-setup` checks
  that the signatures are less than three days old.
- `ubuntu-setup.sh --help` prints its usage and stops; it ran the user half for
  real after `apply-system.sh` had printed its help. Both help texts list
  `--no-snapshot`. `update.sh` and `setup-github.sh` refuse options instead of
  ignoring them, so `--dry-run` no longer starts a real upgrade or GitHub login.
- The system half's dry run no longer creates root's `~/.gnupg`.
- The Neovim version check in the user half and the libvirt group check in
  `new-windows-vm.sh` no longer fail when `grep -q` exits before the command
  feeding it; under `pipefail` that SIGPIPE turned a match into a failure.
- `apply-system.sh` adds `discard` to every crypttab entry that lacks it,
  `update.sh` keeps going when the vscode_config pull fails, `verify.sh` no
  longer reports "no pending updates" when fwupdmgr is missing, and the fish
  config passes pattern and string to `string match` in the right order.
- The Windows-disk and dual-boot steps look for the BitLocker volume on
  internal disks only. With a BitLocker To Go stick plugged in during setup,
  the stick was hidden, the RTC set to local time, and os-prober and GRUB's
  NVRAM updates turned off as if Windows were installed; on a dual-boot machine
  the stick could be hidden instead of the Windows disk. `verify-setup` skips
  such a stick too.
- `kali --help` and `kali -h` print the usage and exit 0 before anything else;
  `--help` created `~/pentest` and exited 2.

### Security

- The Chrome signing key is refused when its file carries a primary key besides
  the pinned one: apt trusts every key in a `Signed-By` file, so an added key
  could have signed the Chrome repository.

## [v2026.10.03] - 2026-10-03

Production review: unattended upgrades also run on battery, script fixes
across both halves, CI hardening (timeouts, read-only tokens, https-only key
fetches), and atuin, carapace, Caffeine, raise-on-click for notifications,
eight dock favourites and per-host ssh includes added.

## [v2026.09.27] - 2026-09-27

First tagged state, applied to the ThinkPad E14 Gen 7 and verified: the
system and user halves, `verify-setup`, `sysinfo`, the Kali container, the
hardening files and the Nord dotfiles.

[Unreleased]: https://github.com/26zl/ubuntu_setup/compare/v2026.10.03...HEAD
[v2026.10.03]: https://github.com/26zl/ubuntu_setup/compare/v2026.09.27...v2026.10.03
[v2026.09.27]: https://github.com/26zl/ubuntu_setup/releases/tag/v2026.09.27
