# Trollminus Installer (fork of EliasGabr/Dopamine-iPhone11)

Branch `trollminus`. iPhone 11 (iPhone12,1) / iOS 27.2.1 (24B156), Terminus kernel R/W unchanged.
Dopamine's package-manager step is gone: **no Sileo, no Zebra** — the installer deploys the patched
TrollStore.app into `/var/jb/Applications` and that's it.

## What changed vs upstream

- **Brand/UI**: display name `Trollminus Installer`, bundle id `com.trollminus.installer`, new app icon,
  "TROLLMINUS" header wordmark, default theme `Trollminus` (dark indigo/cyan, `Background_Trollminus.jpg`),
  reworded buttons/logs (en + tr strings).
- **Removed**: `sileo.deb`, `zebra.deb`, `sileo-persona-fixed.bin.zst`, `giveMeRoot-sileo-fixed.bin.zst`,
  every Sileo repair/cache/keyring step in `DOBootstrapper.finalizeBootstrap`, `PkgManagers.plist` now lists
  TrollStore only, Settings "Reinstall Package Managers" → "Reinstall TrollStore" (direct redeploy, no picker).
- **New**: `Jailbreak/DOTrollminusDeployer.{h,m}`
  1. extract bundled `TrollStore.tar` (libarchive) to a staging dir
  2. as root + unsandboxed: `mkdir -p /var/jb/Applications`, move `TrollStore.app` in, chown 501:501, fix modes,
     write `TrollStore.app.trollminus` marker = `_TrollStore`
  3. `jb_trustcache_add_directory(/var/jb/Applications/TrollStore.app, recursive)` → every Mach-O in it gets
     its cdhash in the jailbreak trustcache (no CoreTrust needed)
  4. `uicache -a` (3 retries) → icon registered through the rootless lsd hooks
- **jbctl**: `jbctl internal exec_root <path> [args...]` — steals launchd ucred and `execve`s the given binary.
  The patched TrollStore uses this as the root-helper bridge when persona-99 spawn fails on iOS 27.
- **Build**: `.github/workflows/build.yml` checks out `<owner>/TrollStore@trollminus`, builds `make_trollminus`,
  drops `TrollStore.tar` into `Application/Dopamine/Resources/`, builds the IPA with the same
  theos + Xcode 26.3 + iPhoneOS16.5.sdk pipeline, ships it as **`Trollminus Installer.ipa`**.

## Build / ship

```sh
export GITHUB_TOKEN=ghp_...            # PAT with repo scope
./scripts/fork_and_push.sh             # forks opa334/TrollStore + EliasGabr/Dopamine-iPhone11 under your account, pushes trollminus
# then: GitHub → your Dopamine-iPhone11 fork → Actions → "Build Trollminus Installer" → Run workflow
# artifact: Trollminus-Installer → "Trollminus Installer.ipa"
```

Fork names can be overridden when running the workflow: set repo vars/inputs `trollstore_repo` and `trollstore_ref`.

## 2026-12-29 — SPTM bypass hardening for iPhone12,1 (24B156)

- momentarius now validates the two GPU-firmware patch sites (exact instruction words) before it writes the hook.
- After the GPU lands the PTE, the CPU retires the stale TLB entry and verifies the self-reference mapping before reading orig_pte (prevents a zero PTE from becoming an invalid window PTE).
- Window pool raised to 48 (96 candidates, RLIMIT_NOFILE 2048); TLB eviction does 3 passes.
- momentarius deinit restores the self-reference PTE as well as every window PTE (verified), and evicts the TLB.
- momentarius debug lines are also appended to Documents/momentarius.log (fsync per line) so a panic leaves the last stage on disk.

## 2026-12-29 — crash trace after "Building Phys R/W Primitive"

- DOJailbreaker writes every jailbreak stage to Documents/jb-trace.log (write+fsync per line): gatherSystemInformation, doExploitation, buildPhysRWPrimitive result, cleanUpExploits (DOExploitManager + IOSurface_map_cleanup), elevatePrivileges step by step, and every step after it, plus process footprint.
- Installs SIGSEGV/SIGBUS/SIGILL/SIGABRT/SIGTRAP/SIGFPE/SIGSYS and NSException handlers that dump signal, fault address, pc/lr and a symbolised backtrace to the same log before the process dies.
- physrw_pte.c writes the handoff steps and return codes to Documents/physrw.log and reads back the two new MAGIC_PT entries after the self-map write (returns -12 if the CPU cannot see them).

