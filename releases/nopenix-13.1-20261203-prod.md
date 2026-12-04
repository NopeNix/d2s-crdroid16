# Release: nopenix-13.1-20261203 (PROD)

> First real OTA cycle (November 2026 ASB). Sync of crDroid 16.0 → 13.1,
> SPL **2026-11-01**. Both flavors (rootless + ROOTED) served via
> `ota/prod.json`; dev line published as rescue kit only.

## Build facts

| Field | Value |
|---|---|
| Zip | `nopenix-13.1-20261203-d2s.zip` |
| Size | 1,519,912,943 bytes |
| SHA-256 | `a145f1c4e89df2d8ed8fbd5233efb50f4c163454866c503484c79073812e489e` |
| Post-timestamp | `1796332393` |
| SPL / SDK | 2026-11-01 / 36 |
| Buildtype | Release (prod channel) |
| Variant | `ro.nopenix.variant=prod` |
| Version | `ro.nopenix.version=13.1` |
| Magisk zip | `Nopenix-magisk-v31.1-prod-20261203-d2s.zip` (sha256 `54273bc5284ead3952a83e653aa1d49c9f6d6e50ef88b0f43ff2657256aa3135`) |
| Rooted OTA | `nopenix-13.1-20261203-d2s-ROOTED.zip` (sha256 `e3632ab7263266e3991df39a6493feb81cb19a6bc9f436d2c08c8ba358d773bb`) |

## Security content

November 2026 ASB (216 CVEs): Framework RCE CVE-2026-58868 (zero-click),
System RCEs CVE-2026-58876 / CVE-2026-58936, and ~70 Framework/System
EoP/ID/DoS — all patched. Kernel tier (2026-11-05) NOT patched: upstream
crDroid exynos9820 kernel has had no ASB backport since Dec 2024; BT
CVE-2026-89774 (8.8) + CVE-2026-53256 (8.0) and the compiled-in
FUSE/dmabuf/f2fs/binder/Mali items remain. See MEMORY 2026-12-03 for the
full per-CVE applicability assessment. Backport = follow-up, not a blocker.

## Pipeline fixes (this cycle)

The overnight build exposed 3 latent strict-mode bugs in the post-sign
stages (fixed + committed 2b281ea): subshell-local `$SIGNED` in
nopenix-build.sh, undefined `$HUB_DIR` + boot.img staging in
make-magisk-zip.sh, and OUTDIR mkdir ordering. A SIGHUP killed the first
13.1 rebuild (ninja `signal: hangup`); relaunched with `setsid`. The
channel gate caught a `--sign-only` prod run that would have signed the
dev TF as prod — correctly refused. Full rebuild completed clean.

## Acceptance

⚠ On-device acceptance tests for the ROOTED zip: PENDING.
Back up before first install.
