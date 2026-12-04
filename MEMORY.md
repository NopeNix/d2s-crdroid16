# MEMORY.md — LLM learnings log (append-only, newest first)

> Rules: Every agent MUST append new gotchas/pitfalls/facts here (no permission needed for
> appending). Never delete or rewrite existing entries. Date-prefix each entry. Keep it short.
> Longer write-ups belong in `docs/` (ask permission for those).

- 2026-12-04 — 13.1 ACCEPTANCE GREEN (owner functional pass: calls incl. speakerphone, camera, S-Pen, outdoor GNSS, Play/GMS — all confirmed working). Agent read-only adb audit green: hardened props, LTE+WiFi, BT, sensors, cameras, audio HAL, GNSS bound, GMS location perms granted. Boot-log noise all benign: qualitrain cred-encrypted-storage crash x2 at boot (app bug), ONE GMS INTERACT_ACROSS_USERS system_server crash (GMS is Aurora user-app install, not priv-app — recovered), Maps bg ANR x2 at first-run init. GApps posture recorded in releases/nopenix-13.1-20261203-prod.md. 2026-12-04 full partition backup verified (gzip OK, 246GB userdata, 33-entry manifest). Fired one-shot cron removed.


- 2026-11-01 (7th) — PAYPAL VERSION LADDER MAPPED (all owner-provided APKMirror .apkm):
  10.19.0 → local crash (StrongBox NPE, see 5th/6th). 9.2.0 → app RUNS, real login form,
  but server gate: "this beta is not available for your account yet" (string NOT in APK —
  server feature-flag; documented community-wide since 2026-09-26, even on Play/certified
  devices). 8.107.0 (community-recommended last-stable) → boots WITHOUT AppVerifier crash
  but server kills it: "Something went wrong… Try logging in with your browser instead"
  (AppTerminationActivity). So: 10.x = client-side hardware check fails; ≤9.x = client
  fine but PayPal server refuses old versions for this account. Remaining paths:
  (a) browser login is the reliable fallback; (b) LSPosed/oslokrok to no-op AppVerifier
  on 10.x (needs Zygisk+LSPosed, owner decision); (c) wait out PayPal's rollout gate.
  Phone state after tests: 8.107.0 currently installed (can be swapped back to 9.2.0 —
  both .apkm still in /sdcard/Download + /tmp/ppapk/).
- 2026-11-01 (8th) — PAYPAL WORKING — ROOT CAUSE OF THE ZYGISK BIT (owner found it):
  with Zygisk ON, Magisk's denylist INJECTS Zygisk hooks into the denylisted app's
  process — that injection is exactly what PayPal's RASP anti-tamper detects → server
  rejects ("Something went wrong / use browser"). With Zygisk OFF, no in-process
  injection happens; PayPal's process is pristine → 8.107.0 PASSES and WORKS (login OK,
  zero crashes, owner-confirmed 2026-11-01). Working recipe: PayPal 8.107.0 sideloaded +
  Magisk Zygisk DISABLED + PayPal kept on denylist (entry is harmless without Zygisk).
  ⚠ Trade-off: Zygisk-off disables ALL Zygisk-based hiding (Shamiko, denylist) for other
  apps (N26 is on the denylist — owner must verify N26 still works). 10.x would STILL
  crash with Zygisk off (separate StrongBox hardware limit). Full write-up:
  docs/gapps.md "Case study: PayPal on Nopenix". Also: do NOT update PayPal via Play —
  re-sideload 8.107.0 instead.
- 2026-11-01 (6th) — PAYPAL SOLVED (downgrade): PayPal 9.2.0 (owner-provided APKMirror
  .apkm from /sdcard/Download; 10.19.0 did NOT work) installs + RUNS on prod build:
  login screen renders, pid alive 35s+, ZERO crash-buffer entries. So the 10.x
  AppVerifier crash was version-specific, NOT device-inherent. Root cause theory
  refined: 10.x requests StrongBox-backed keys; Exynos 9825 keymaster 4.0 TEE has no
  StrongBox SE (pm list features: no android.hardware.strongbox) → keystore2
  HARDWARE_TYPE_UNAVAILABLE → NPE instead of graceful fallback. 9.2.0 predates that
  path. MAINTENANCE: (1) installer=null, NOT a Play install → Play won't auto-update
  it, but Play MAY still nag; if it ever force-updates, expect crash-loop again.
  (2) Community intel: 10.x on custom ROMs = active battlefield (heise/XDA 2026);
  surgical fix exists = LSPosed/Vector module "oslokrok" (no-ops AppVerifier.run,
  supports 10.14-10.19, needs Zygisk+LSPosed). (3) frida probing on this phone is
  DANGEROUS: frida-server spawn/attach attempts caused repeated device reboots
  (agent-injection timeouts on d2s zygote) — do NOT retry frida on this device.
  frida-server binaries left in /data/local/tmp/ (inert). Aurora Store (com.aurora.store,
  installed via F-Droid APK) was used as Play-CDN source for 10.19.0; kept installed.
- 2026-11-01 (5th) — PAYPAL SIDELOAD: INSTALLED BUT CANNOT RUN (root cause proven).
  Play filters PayPal ("Your device isn't compatible" — verified via direct market://
  listing open, not just search). All major APK mirrors dead/blocked for PayPal:
  APKMirror + APKPure = Cloudflare 403 from this host's residential egress IP
  (redacted, still blocked), APKCombo domain NXDOMAIN, Uptodown turnstile flow broken (their loader
  crashes when ad-network scripts are refused — fundingchoices/ssm.codes blocked on
  this host), most mirrors now mark PayPal "external download" → Play (DMCA takedowns).
  WORKING SOURCE: Aurora Store (F-Droid APK, com.aurora.store_76.apk, anonymous
  session) downloaded PayPal 10.19.0 from Play's own CDN and installed it. RESULT:
  crash-loop at startup — `NullPointerException at com.paypal.oslo.core.startup.
  AppVerifier.run` — SAME crash with the owner's APKMirror .apkm (base+arm64+en+
  xxxhdpi splits, session install OK). AppVerifier = PayPal's obfuscated anti-tamper/
  integrity module (Lo/a reflective dispatch helper, string decryption via $$a/$$c,
  runtime probes); decompiled classes22.dex shows reflective env probes that throw
  when the device isn't recognized. NOT an APK-source problem — it's the ROM-level
  Play-Integrity limit (docs/daily-driver.md). Old crDroid 12.9 worked only because
  upstream bundled TrickyStore + PIF (docs/history.md). Aurora Store left installed;
  can be removed (pm uninstall com.aurora.store). Next options: older PayPal version
  via Aurora's version list, or owner decision on PIF/TrickyStore (currently out of
  scope per 2026-10-30).
- 2026-11-01 (4th) — GAPPS FIX COMPLETE: MindTheGapps 16.0.0-arm64-20261023_034858
- 2026-11-01 (4th) — GAPPS FIX COMPLETE: MindTheGapps 16.0.0-arm64-20261023_034858
  sideloaded from our Lineage recovery (agent-driven; `Total xfer: 1.00x`). GmsCore/
  GSF/Phonesky/Velvet/Wellbeing/PartnerSetup/Restore now in /product|/system_ext
  priv-app WITH privapp-permissions-mtg.xml + google-*.xml whitelists. Post-boot:
  Play MainActivity alive 18s+ (was 0.5s self-kill), gms.persistent stable, ZERO
  crash-buffer entries. NOTE: post-flash gms+vending resolve codePath to /data/app
  with SYSTEM+UPDATED_SYSTEM_APP flags — that is the CORRECT updated-system-app
  state (base in priv-app, staged data updates in /data); do not mistake it for the
  old bug (old bug had NO priv-app base at all). Earlier GApps attempt errored once
  (recovery showed `cp: Too many symbolic links`); same zip + procedure succeeded on
  retry — treat that error as transient/retryable.
- 2026-11-01 (3rd) — GAPS NEVER FLASHED / GMS CRASH-LOOP ROOT CAUSE (d2s prod
  build): Play Store + GMS were installed as USER apps in /data (com.android.vending
  + com.google.android.gms, flags=0, no SYSTEM/PRIVILEGED) — never as system priv-apps.
  Result: SecurityException crash loops (GMS "Missing permission to control media"
  416x + INTERACT_ACROSS_USERS ~100x; Play MANAGE_USERS SecurityException on create).
  No privapp-permissions whitelist for com.google.android.gms existed in any
  /etc/permissions dir; recovery logs showed the only sideload ever run was the
  Nopenix OTA — MindTheGapps was never applied. FIX: pm uninstall --user 0 of all
  /data user copies (gms, vending, gsf, googlequicksearchbox, partnersetup,
  apps.restore, expressive_gms, talkback, gearhead, tts, wellbeing) + Magisk
  denylist emptied (com.android.vending incl. isolated:/ns entries were denylisted
  = Play would break post-flash; `magisk --denylist ls` shows ns entries with
  trailing colon, rm with exact `ns pkg:` syntax). Then sideloaded MTG (see 4th).


- 2026-11-01 (3rd) — GAPS NEVER FLASHED / GMS CRASH-LOOP ROOT CAUSE (d2s prod
  build): Play Store + GMS were installed as USER apps in /data (com.android.vending
  + com.google.android.gms, flags=0, no SYSTEM/PRIVILEGED) — never as system priv-apps.
  Result: SecurityException crash loops (GMS "Missing permission to control media"
  416x + INTERACT_ACROSS_USERS ~100x; Play MANAGE_USERS SecurityException on create).
  No privapp-permissions whitelist for com.google.android.gms existed in any
  /etc/permissions dir; recovery logs showed the only sideload ever run was the
  Nopenix OTA — MindTheGapps was never applied. FIX: pm uninstall --user 0 of all
  /data user copies (gms, vending, gsf, googlequicksearchbox, partnersetup,
  apps.restore, expressive_gms, talkback, gearhead, tts, wellbeing) + Magisk
  denylist emptied (com.android.vending incl. isolated:/ns entries were denylisted
  = Play would break post-flash; `magisk --denylist ls` shows ns entries with
  trailing colon, rm with exact `ns pkg:` syntax). Then sideloaded MTG (see 4th).

- 2026-11-01 (4th) — GAPPS FIX COMPLETE: MindTheGapps 16.0.0-arm64-20261023_034858
  sideloaded from our Lineage recovery (agent-driven; `Total xfer: 1.00x`). GmsCore/
  GSF/Phonesky/Velvet/Wellbeing/PartnerSetup/Restore now in /product|/system_ext
  priv-app WITH privapp-permissions-mtg.xml + google-*.xml whitelists. Post-boot:
  Play MainActivity alive 18s+ (was 0.5s self-kill), gms.persistent stable, ZERO
  crash-buffer entries. NOTE: post-flash gms+vending resolve codePath to /data/app
  with SYSTEM+UPDATED_SYSTEM_APP flags — that is the CORRECT updated-system-app
  state (base in priv-app, staged data updates in /data); do not mistake it for the
  old bug (old bug had NO priv-app base at all). Earlier GApps attempt errored once
  (recovery showed `cp: Too many symbolic links`); same zip + procedure succeeded on
  retry — treat that error as transient/retryable.
- 2026-11-01 (2nd) — RELEASE MATRIX PROVEN + FORMAT LOCKED. Owner flashed the
  prod ROOTED OTA: zero errors, magiskd root, Magisk Installed, SELinux
  enforcing. GitHub Release body format is now FIXED ("exactly in this format"
  — owner's words): title with ts, ASB line, 4-row asset table (rootless OTA /
  ROOTED OTA / magisk zip / recovery), Updater paragraph, acceptance line.
  Template lives in docs/release.md step 4; never deviate. Release notes in
  releases/*.md mirror the same body.
- 2026-11-01 (RELEASE MATRIX LIVE: rootless + rooted OTA per line)
  - NEVER delete target-files `IMAGES/*.map` — ota_from_target_files
    GetSparseImage REQUIRES them (system/vendor/product maps; boot.img has none).
    Deleting them = hard assert (cost one 20-min ota build). Fixed + documented.
  - `scripts/magisk-patch-boot.sh` = THE canonical patch sequence (shared by
    make-magisk-zip.sh + make-rooted-ota.sh).
  - Channel JSONs were stale (20261030) while 20261031 releases existed —
    always append the CURRENT build's entries when publishing.
  - Rooted entries carry timestamp+60 until `crdroid.updater.allow_downgrading`
    ships in a build (d2s fork 7df95c5, both branches, pushed).
- 2026-11-01 (MAGISK ZIP FIRST INSTALL FAILED ON DEVICE — root cause + fix,
  commit c48bf95) — Sideloading v1 magisk zip aborted with "Installation
  aborted", device stayed in recovery. TWO bugs in the generated update-binary:
  (1) shebang `#!/sbin/sh` — our recovery ramdisk has NO /sbin/sh (only
  /system/bin/sh toybox); recovery execve()s the binary directly so a bad
  interpreter = ENOENT before any script line ran. (2) arg order: AOSP recovery
  calls `update-binary <api_version> <status_fd> <zip_path>` (install.cpp
  SetUpNonAbUpdateCommands) — old script read OOB=$1 ZIP=$2, so even with a
  valid shebang it would have failed unzip (fd number ≠ zip path). Both fixed;
  v2 zips rebuilt + re-signed with new sha256s (dev a17b2ba5…, prod 4e832e9e…),
  NOT yet re-published to GitHub. Also verified: recovery CAN see
  ro.nopenix.variant (it's in recovery prop.default = prod), so the variant
  guard works from recovery. Recovery debugging tip: prod recovery blocks
  /tmp/recovery.log + last_install from the shell domain (SELinux) and has no
  su/logcat/dmesg — inspect the recovery ramdisk on the host via
  `magiskboot cpio ramdisk.cpio exists <entry>` from the unpacked recovery.img
  instead (that's how /sbin/sh absence was proven).
- 2026-11-01 (magisk zip SHIPPED in both releases + script gotchas) — First
  Nopenix-magisk-v31.1-{dev,prod}-20261031-d2s.zip assets live on GitHub
  (tags nopenix-dev-13.0-20261031 / nopenix-13.0-20261031); signing cert
  fingerprint verified = releasekey (12:1C:87:C0…:AA). On-device sideload test
  still PENDING. Script fixes that bit hard: (1) magiskboot/magiskinit from the
  APK are **aarch64 ELF** — x86_64 build host needs qemu-user-static +
  binfmt_misc enabled (installed + `echo 1 > /proc/sys/fs/binfmt_misc/status`,
  sudo via LOCAL_ROOT_PW; registration qemu-aarch64 already present);
  (2) signapk.jar via plain `java -jar` dies twice: needs
  `-Djava.library.path=<SRC>/out/host/linux-x86/lib64` (conscrypt) AND
  `--min-sdk-version 26` (no AndroidManifest in a flashable zip — apksigner
  verify also can't handle it; verify via openssl on META-INF/CERT.RSA instead);
  (3) v31.x APK has NO assets/stub.xz (stub embedded in libmagisk.so) and no
  magisk64/32 split — single libmagisk.so. All fixed in
  scripts/make-magisk-zip.sh (commit ed74f56).
- 2026-11-01 (SIGNED MAGISK ZIP = OFFICIAL WORKSTREAM — owner-approved) —
  Root is now opt-in via `Nopenix-magisk-<tag>-<variant>-<date>-d2s.zip`,
  sideloadable from OUR recovery (signed with releasekey; both lines share
  keys → flashable on dev AND prod). Spec:
  docs/proposals/2026-11-01-signed-magisk-zip.md. Key decisions: prod stays
  rootless at build time (2026-10-30 intact); zip NEVER referenced in
  ota/*.json (release-asset only); zip aborts on foreign ROMs, warns on prod;
  flashing on prod = owner's manual choice. Wired into scripts/nopenix-build.sh
  (runs per variant, stages next to OTA); new scripts/make-magisk-zip.sh.
  Magisk pinned v31.1, APK sha256 89cefac0…26ac6e7 (verified 2026-11-01);
  v31.x layout: single libmagisk.so (no magisk64/32 split), stub embedded.
  ⚠ EVERY Nopenix OTA removes root (OTA ships unpatched boot.img) — re-sideload
  matching magisk zip after each update, documented in docs/release.md.
- 2026-11-01 (owner rules: destructive-op gate + build-always-serve-selectively)
  — OWNER-APPROVED. (1) NEW STANDING RULE (AGENTS.md rule 9): device-destructive
  ops (wipe userdata, format data, etc.) are NEVER pre-authorized by any doc or
  default; each occurrence needs explicit owner confirmation in-session + a fresh
  backup recorded in MEMORY.md first. docs/dev-prod.md "wipe default" is a
  recommendation only. In-place OTA/sideload needs no gate (doesn't touch userdata).
  (2) "Build always, serve selectively": every green run builds AND releases BOTH
  lines + recoveries (never build-on-demand rescue), but only prod.json is served;
  dev.json entries only temporarily during debugging episodes. Retention floor:
  last 2–3 prod builds + recoveries on GitHub, never auto-deleted. Owner's fear:
  LLM silently wiping data on a dev↔prod switch — now blocked by rule. Owner's
  only backup is still the 12.9 TWRP backup; current prod state NOT backed up yet
  (flag for next flash/backup session). Owner rejected combined dev+prod updater
  chooser (userdebug one tap from banking data).
- 2026-10-31 (UNIFIED BUILD PIPELINE LIVE — runner + canonical script) —
  `scripts/nopenix-build.sh` is THE entry point for both hand-runs and the
  self-hosted Actions runner (label `d2s`, service
  `nopenix-runner.service`, linger on; runner dir
  `/srv/android/actions-runner`). Triggers: workflow_dispatch + `build/*`
  tags only — NEVER pull_request (keys on host). Gotchas that bit today:
  (1) AOSP `envsetup.sh` reads `$TOP` before defining it → source it with
  `set +u` or the script dies instantly;
  (2) `vendor/lineage/vars/aosp_target_release` has a comment line — raw
  `cat` feeds `lunch` garbage; parse with
  `sed -n "s/^aosp_target_release=//p"`;
  (3) the runner's PATH resolves `python3` to `/usr/bin/python3` which has
  NO protobuf/six — releasetools needs a stable venv, now at
  `/srv/android/venv-releasetools` (protobuf 7.36.2 + six, with
  `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python` already exported);
  (4) staging/copy paths must be anchored at `$SRC` — relative `out/…`
  resolves against the caller's cwd, not the build tree;
  (5) first full prod+dev run via Actions: GREEN (prod TF 2h24m, sign ~30m).
  Artifacts always stage to `/srv/android/ota61/staging/<variant>/` with
  SHA256SUMS; publish stays a human step.


- 2026-10-30/31 (PROD OTA EXERCISE COMPLETE) — First prod in-place OTA
  SUCCEEDED: phone offered new build via TEMP dev.json entry, installed via
  Updater, rebooted clean. On-device verified: ts 1793395784, variant=prod,
  /vendor/overlay Updater RRO bakes ota/prod.json (MIGRATION COMPLETE — phone
  is now a permanent prod-channel device), 0 crashes/ANRs/tombstones/avc,
  SELinux enforcing, LTE IN_SERVICE Telekom, audio routing healthy. Temp
  dev.json entry REMOVED (hub pushed). Remaining prod DoD: Magisk install +
  Zygisk denylist + owner banking/functional pass (esp. call audio / ABOX
  watch item). NOTE for any future channel migration: phone only re-reads its
  baked URL after an OTA or reflash — one labeled transition entry on the OLD
  channel pointing at the new build is the clean migration path (proven).

- 2026-10-30 (channel fix shipped; phone transition staged) — SECOND prod
  build (ts 1793395784, sha e0e7b924...bf993, 1514693730B) built+signed with
  channel fix; verify-ota-channel.sh passed on signed TF (prod URL baked).
  Published: release assets clobbered, prod.json entry updated, TEMP dev.json
  transition entry added (phone polls dev.json until it runs this build).
  NEW LESSONS: (1) Updater override URL lives in the VENDOR auto-RRO; the
  PRODUCT Updater RRO may carry NO url — a check script must union URLs
  across ALL Updater RROs (nondeterministic find|head -1 caused a false
  CHANNEL_CHECK_FAILED inside run-sign-prod.sh). (2) grep no-match exit +
  pipefail can kill a check script before it prints FAIL — always `|| true`.
  (3) DEVICE_PACKAGE_OVERLAYS dirs MUST mirror the package source path or
  aapt2 silently drops the override (first rebuild had empty RRO, caught by
  the check). (4) incremental rebuild after overlay-only change: ~19m build,
  ~21m sign. NEXT: owner installs via Updater (dev.json offer), confirms,
  then REMOVE dev.json transition entry + tick release-note DoD boxes.

- 2026-10-30 (channel fix LANDED) — d2s fork ab7eb7c: Updater overlay now
  channel-specific dirs (overlay/updater/{dev,prod}/values/strings.xml) picked
  by DEVICE_PACKAGE_OVERLAYS in nopenix.mk (dead NOPENIX_OTA_URI removed).
  Hub: scripts/verify-ota-channel.sh added + wired as run-sign-prod.sh stage 5
  (tested: catches the old TF, passes dev). Temp dev.json/prod.json hacks
  REVERTED (honest ts 1793366117 live again). Prod rebuild launched w/ fix —
  expect signed RRO to bake prod.json; CHANNEL_CHECK must say OK before publish.
- 2026-10-30 (ROOT CAUSE: prod phone polls dev.json) — Updater never saw the
  prod.json ts bump. nopenix.mk computes NOPENIX_OTA_URI per variant but the
  var is NEVER CONSUMED (only feeds a $(warning)); the overlay strings.xml is
  hardcoded to dev.json, so EVERY build (incl. prod 20261030) bakes dev.json
  into the Updater RRO. Proven: strings on prod signed-TF
  VENDOR/overlay/Updater__aosp_d2s__auto_generated_rro_vendor.apk -> dev.json.
  Clean fix (proposed): channel-specific overlay dirs + ifeq selection in
  nopenix.mk; add signed-TF RRO-URL check to pre-publish verification.
  TRANSITION gotcha: phone keeps polling dev.json until it runs a fixed build,
  so migrating THIS phone to prod channel needs one recovery flash or one
  labeled dev.json transition entry.

- 2026-10-30 (prod PUBLISHED, OTA test prep) — Prod release PUBLISHED early
  (owner decision, DoD still open): GitHub release nopenix-13.0-20261030 (zip
  1514692112B + recovery.img 67633152B, both verified byte-exact via API),
  ota/prod.json appended + hub main pushed 0b3dbc3. Verified the phone path:
  raw prod.json serves the entry; releases/latest/download 302->302->200 with
  content-length == entry size. GOTCHA: phone already runs THIS build
  (ts 1793366117) — Updater only offers entries with a NEWER timestamp, so
  prod.json as-is shows "up to date". To exercise prod OTA install now:
  temporarily bump ts in prod.json (same zip reinstalls in place, data kept),
  then restore honest ts. Remember Magisk re-patch after any prod OTA reboot.

- 2026-10-30 (audio detour CLOSED) — OWNER CONFIRMED AUDIO WORKS on
  nopenix-dev-13.0-20261030 (in-place Updater OTA install). Root cause + fix
  fully validated on device. Audio blocker CLEARED for both lines → prod line
  may resume per handover-12 §3 (rebuild prod with the fix, dev→prod flash,
  Magisk, subsystem+banking checklist, then publish prod.json).
- 2026-10-30 (prod session #2) — PROD FLASHED AND BOOTED (first prod ever):
  rebuilt with audio fix (2h22m), signed (~30min, stage-4 typo FIXED first),
  verified (prod props + audio HAL 32/64-bit in signed TF), staged
  ota61/nopenix-13.0-20261030-d2s.zip sha256 b8dd62f6...24511 ts 1793366117,
  FLASHED: adb reboot recovery -> /data wiped (OWNER AUTHORIZED — see standing
  rule above) -> 4x400MB chunks md5-verified @46MB/s -> assembled sha256 match
  -> update-binary script succeeded (sys/vendor/product/odm/vbmeta) -> cleanup
  -> reboot. GOTCHAS: (1) `adb reboot` from recovery LOOPS BACK to recovery —
  let owner pick "Reboot system now" from the menu. (2) recovery itself asks
  owner to confirm data deletion = second consent gate, good. (3) do NOT call
  `adb root` twice in recovery: second root-restart kills adbd, device drops
  off adb until owner interacts. (4) first prod boot CLEAN: 0 crashes/ANRs/
  tombstones, SELinux enforcing, 2 avc denials both from agent shell. (5)
  WATCH ITEM: `audio_hw_proxy: cannot find ABOX Spk AmpL Power Mixer Control`
  — media routes fine, verify speakerphone/in-call audio; investigate in
  exynos9820-common if call audio broken. Prod DoD gate OPEN: Magisk Direct
  Install + Zygisk denylist + banking tests pending; prod.json entry + release
  note READY (handover-14 §3). Docs: handover-14 + releases/nopenix-13.0-20261030-prod.md.
- 2026-10-30 (audio detour, FIX SHIPPED) — Audio-fix dev release PUBLISHED:
  nopenix-dev-13.0-20261030 (ts 1793348962, SPL 2026-10-01, sha256 c2ac045f...,
  1522236417 bytes) + ota/dev.json + release note (releases/nopenix-13.0-20261030-dev.md),
  hub main pushed 7d26c34. Signed TF verified: audio.primary.universal9825.so +
  libaudio-ril.so + libaudioproxy.so in vendor/lib64, links confirmed in soong ninja
  (PROXY_LIBRARY worked). ro.build.type=user + ro.debuggable=1 on the signed dev zip
  is NORMAL (matches round-3b phone baseline). Common-tree fork push required remote
  re-set to SSH again (embedded PAT 403) — fix: git remote set-url github
  git@github.com:NopeNix/<repo>.git. PENDING: owner installs OTA via Updater
  (in-place exercise) and CONFIRMS AUDIO; if green, prod line resumes (rebuild prod
  with the fix, then flash/Magisk/checklist per handover-12 §3).
- 2026-10-30 (audio detour, diagnosis complete) — AUDIO ROOT CAUSE: SLSI primary HAL
  never built. Phone+build ship only AOSP audio.primary.default.so; audio.primary.universal9825.so
  missing because hardware/samsung_slsi-linaro/exynos/libaudio/{audiohal,audiohal_comv1} declare
  their own soong_namespace{} and are NOT in PRODUCT_SOONG_NAMESPACES (same class as gralloc3 bug).
  Proof: out/soong/.intermediates/hardware/samsung_slsi-linaro/exynos/ has no libaudio dir;
  gralloc.universal9825.so built OK. Generic default HAL opens PCM0p and writes frames
  (AudioFlinger: 12.7M frames, hw status 0) but does zero Samsung routing (no mixer_paths,
  no ABox/madera setup) → silence. KNOWN-GOOD FIX (LineageOS lineage-23.2 d2s official):
  (1) common.mk PRODUCT_SOONG_NAMESPACES += hardware/samsung_slsi-linaro/exynos/libaudio/audiohal
  (2) BoardConfigCommon.mk: $(call soong_config_set,exynos_audio,PROXY_LIBRARY,//device/samsung/exynos9820-common:libaudioproxy)
      and $(call soong_config_set,exynos_audio,PREDEFINED_LOW_CAPTURE_DURATION,20) —
      BOARD_LOW_LATENCY_CAPTURE_DURATION:=20 is set upstream but never wired into soong.
  libaudioproxy (device tree audio/proxy) already builds fine. FIX NOT YET APPLIED.
- 2026-10-28 (session 10 final) — GNSS OUTDOOR CONFIRMED by owner. DEV LINE
- 2026-10-29 (prod session #1 final) — AUDIO BROKEN on phone (owner-reported,
  dev round-3b). DETOUR: separate audio-fix agent dispatched. Prod flash/publish
  ON HOLD (audio is in the prod DoD subsystem checklist). Handover-12 written:
  docs/flash-day-handover-12.md — full prod-session state, artifact paths,
  gotchas, audio-context section (which trees/blobs to check, adb root how-to
  on the current dev build). Next main-line session: READ HANDOVER-12 FIRST.
- 2026-10-29 (prod session #1 cont.) — FIRST PROD BUILD COMPLETE: build 2h41m
  (full re-analysis from userdebug→user switch), sign ~80min. Verified signed
  TF: ro.build.type=user, ro.secure=1, ro.debuggable=0, ro.adb.secure=1,
  ro.nopenix.variant=prod, init.debug.rc ABSENT. Artifacts:
  out/signed-target-files.zip (HYPHEN = prod signed TF),
  out/Nopenix-signed-ota.zip (prod OTA, ts 1793268774, SPL 2026-10-01, SDK 36,
  sha256 67e11cfc..., size 1514295255), staged as
  /srv/android/ota61/nopenix-13.0-20261029-d2s.zip. NOT published (prod DoD
  gate: subsystem+banking tests first). GOTCHAS: (1) run-sign-prod.sh stage-4
  had a HYPHEN/UNDERSCORE filename typo (signed-target-files.zip vs
  signed-target_files.zip) — recovery.img got extracted from the STALE dev
  zip; caught because the "signed" zip still said variant=dev. ALWAYS check
  the mtimes + variant props of BOTH the TF and signed output before trusting
  stage outputs. Stage 3 (ota zip) was actually correct (hyphen input).
  (2) dev round-4-recovery: out/signed-target_files.zip (underscore) on disk
  is the STALE DEV signed zip — do not trust it for prod. (3) old fork remote
  URL had embedded dead fine-grained PAT → 403 on push; hub pushes work via
  SSH — switch fork remotes to git@github.com:. Fork branch
  nopenix/dev-fixes-16.0 pushed (161e3ea + 7e6128c); hub main pushed
  (45bc454 prod.json seed, aa4e5fa docs).
- 2026-10-28 (session 10 final) — GNSS OUTDOOR CONFIRMED by owner. DEV LINE
- 2026-10-29 (prod session #1) — PROD LINE STARTED (user flavor decided). Done:
  (a) device fork nopenix/dev-fixes-16.0 commit 161e3ea gates flash-day debug
  knobs to dev (init.debug.rc copy, ro.debuggable, BUILD_BROKEN_DUP_SYSPROP all
  ifneq($(NOPENIX_VARIANT),prod)); (b) /srv/android/run-tf-prod.sh wrapper:
  user flavor, WITH_SU=false, NOPENIX_VARIANT=prod, no WITH_ADB_INSECURE,
  logs to /srv/android/tf-prod.log; (c) hub ota/prod.json seeded EMPTY
  {"response":[]} + README note (commit 45bc454, unpushed); (d) docs: build-guide
  §5a prod deltas, dev-prod Magisk procedure (non-A/B: after every prod OTA
  reboot, Magisk app Direct Install re-patch restores root; APK + denylist live
  in /data and survive OTA; userdata wipe = reinstall APK first), ota.md stale
  nested-files note removed (script was fixed 870c591) — commit aa4e5fa, unpushed.
  KEY: build/soong gen_build_prop.py flash-day patch is ALREADY variant-aware
  (gated on BuildBrokenDupSysprop) → prod/user emits ro.secure=1, ro.adb.secure=1,
  ro.debuggable=0 correctly. First prod build launched 10:12 UTC (pid via
  run-tf-prod.sh; ~5.5h expected, ccache warm). Fork commits NOT pushed yet
  (repo rule 6: user OK required for fork pushes).
- 2026-10-28 (session 10 final) — GNSS OUTDOOR CONFIRMED by owner. DEV LINE
  DEFINITION OF DONE: MET (boot+debug knobs, full subsystem checklist incl. GNSS,
  in-place Updater OTA, root). Dev line COMPLETE; prod line work may now start
  per docs/dev-prod.md (hardening, Magisk wiring, prod channel, banking-app tests).
- 2026-10-28 (session 10 cont.) — UPDATER IN-PLACE OTA EXERCISE COMPLETE: dev DoD met.
  User ran Updater app end-to-end (find -> download -> install -> reboot); install_old_timestamp
  recorded, bootreason reboot,ota, all subsystems green post-update. GOTCHAS: (1) pipeline-r3b.sh
  used zip file mtime as JSON timestamp -> dev.json said 1793221972 while true build ts was
  1793200269 (ro.build.date.utc); worked only because both > old ts. FIXED: pipeline now reads
  post-timestamp from signed META-INF metadata; dev.json corrected. RULE: JSON timestamp must
  ALWAYS be post-timestamp from signed metadata (= ro.build.date.utc), never file mtime.
  (2) same-day rebuilds collide on release tag/filename (date-derived); --clobber replaces the
  asset silently - verify upload byte-accuracy after clobber (tail compare). For future rounds
  use versioned filenames (e.g. 20261028-2) or include hour in tag when rebuilding same day.
  (3) Updater DB row status=2=installed; prefs install_old_timestamp/install_again are the
  authoritative proof of an in-place exercise.
- 2026-10-28 (session 10) — ROUND 3 already built+flashed by undocumented Oct 27-28
  session (discovered via log timestamps); this session verified device (SPL 2026-10-01,
  adb root uid 0, BT/WiFi/LTE green) and PUBLISHED: release nopenix-dev-13.0-20261028
  (1.5GB zip upload needs detached setsid + poll + --draft=false; interactive gh release
  create hangs and half-uploads), ota/dev.json updated, release notes added. Updater
  fetches dev.json and correctly says "not newer" (phone IS round 3) — chain proven,
  in-place install still pending, options A/B/C in handover-10 (user must pick).
  ota-json.sh now reads post-timestamp/SPL/SDK from signed META-INF metadata
  (round-2 zip had NO SYSTEM/etc/prop.default — payloads are .dat.br).
- 2026-10-28 (session 10) — ota-json.sh FIXED to emit crDroid flat {response:[...]} format (old nested files[] array was rejected by the on-device Updater; dev.json had been hand-edited). Script now also emits os_sdk_level from SYSTEM/etc/prop.default and defaults buildtype to Nightly. Verified with a synthetic zip. Committed 870c591 + pushed to main alongside the docs sweep (ba02f95). Round-3 publish can use the script directly.
- 2026-10-26 (docs session) — Docs sweep to match handover-9 reality. Fixed stale
  claims across ota.md/branding.md/dev-prod.md/ROADMAP/AGENTS/README/release.md:
  updater URL = `updater_server_url` resource overlay (NOT lineage.updater.uri prop),
  JSON = flat `{"response":[...]}` (NOT nested files[]), Updater matches timestamp +
  os_sdk_level. handover-8 marked SUPERSEDED. GOTCHA: `scripts/ota-json.sh` still
  emits the OLD nested format — must be updated before next release (flagged in
  ota.md + release.md; `ota/dev.json` was hand-edited to the correct format).

- 2026-10-26 — SESSION #8 (dev line round 2 COMPLETE; handover-9 pending). v13.0-dev
  built, signed, flashed, verified: adb root=uid0 (WITH_SU=true needed: crDroid adbd
  uses adbroot_service binder, adb_root+su only packaged if WITH_SU=true; also
  /data/adbroot/enabled must contain "1" — create via `su 0 sh -c 'mkdir -p
  /data/adbroot; echo 1 > /data/adbroot/enabled'` once), branding (variant=dev,
  13.0, display v13.0-20261026, ro.lineage.build.version=23.2), BT/LTE/WiFi green.
  KEY DISCOVERIES: (1) crDroid 16 Updater does NOT read lineage.updater.uri prop —
  override updater_server_url string via device overlay dir
  overlay/packages/apps/Updater/app/src/main/res/values/strings.xml (auto-RRO to
  vendor/overlay/Updater__*rro_vendor.apk, RRO lands in VENDOR because
  DEVICE_PACKAGE_OVERLAYS). (2) Updater JSON = {"response":[{maintainer,oem,device,
  filename,download,timestamp,md5?,sha256,size,version,buildtype,os_patch_level,
  os_sdk_level,...}]} — FLAT fields, NOT nested files[]; bare array also rejected.
  (3) raw.githubusercontent.com CDN caches ~5min after push. (4) Updater matches by
  timestamp+sdk, NOT version field. (5) version.mk CR_VERSION := -> ?= lets device
  tree override crDroid version everywhere (patch carried in hub patches/).
  (6) init.debug.rc logcat->/cache/bootlog.txt FILLED 564MB cache partition ->
  OTA updater ENOSPC; capped at 50MB via head -c now. FLASH METHOD (proven 2x,
  agent-driven, no user menu steps): adb reboot recovery; `adb root` in recovery
  (works: uid0); mount -t f2fs /dev/block/sda32 /data; split zip 400MB chunks;
  push+md5 each; cat chunks > /data/otaNN.zip; md5 vs host; unzip update-binary to
  /tmp; `setsid sh -c 'nohup /tmp/META-INF/com/google/android/update-binary 3 1
  /data/otaNN.zip 3>/tmp/upd.log 1>/tmp/out 2>/tmp/err &'` (ELF, NOT sh script;
  fd3=progress); wait for 'script succeeded'; reboot. Old-flows superceded.
- 2026-10-26 — SESSION #7 (handover #7: docs/flash-day-handover-7.md — READ THAT).
  v13 built+signed+FLASHED, all partitions md5-verified. Rebooted 08:25 UTC into system —
  **adb does NOT connect**: phone shows 18d1:4ee7 (serial RF8MC0SAXCJ), ffs interface
  advertised (class 255), NO kernel driver bound, adb devices empty 25+ min; USB
  unbind/rebind + root-usbreset did not help; phone screen NEVER CHECKED. Suspect:
  FUNCTIONFS_BIND pattern again → system-side adbd still broken → system_server hang
  may persist; the VINTF/touch-HAL fix is in v13 so a same-symptom hang kills that
  theory. Reboot mechanics gotchas: (1) `m target-files-package` deletes its own TF zip
  output after packaging → sign script's glob fails; rerun `m target-files-package`
  (~17 min) with SELINUX_IGNORE_NEVERALLOWS=true or sepolicy neverallow kills it.
  (2) sign_target_files_apks is ~75-90 min at ~1MB/s — DON'T kill thinking it's hung.
  (3) /tmp is 5.3GB tmpfs; ENOSPC at FinalizeMetadata; tempfile IGNORES TMPDIR if dir
  missing → mkdir -p /srv/android/tmp first. (4) PartitionMapFromTargetFiles is locally
  patched to read out/tf-dir → if deleted, stage-3 KeyErrors 'system'; re-unzip
  signed TF. (5) build_super_image needs toybox: PATH += prebuilts/build-tools/linux-x86/bin.
  (6) dd chunk loop hex-parsed chunk numbers 10-15 → 2.4GB gap; caught by full
  read-back md5; write explicit decimal offsets. (7) Terminal backgrounding only works
  as `setsid wrapper.sh < /dev/null &`; heredocs corrupt; think+terminal in one message
  can silently drop the terminal call.

- 2026-10-25 — SESSION #6 (post first-boot). Subsystem verification on device v12:
  sensors OK (full list), camera OK (5 cams), audio HAL OK, GNSS OK, S-Pen input dev OK,
  mobile data OK. BLUETOOTH BROKEN: android.hardware.bluetooth@1.0-impl dlopens libbt-vendor.so
  which is NOT in our vendor image (official v12.9 HAS /vendor/lib64/libbt-vendor.so — verified
  in official vendor.new.dat). Root cause: our fork of exynos9820-common is based on an older
  Lineage branch; upstream lineage-23.2 common.mk has $(call soong_config_set,brcm_libbt,
  custom_bt_config,//$(COMMON_PATH):vnd_exynos9820.txt) + libbt-vendor:64 in PRODUCT_PACKAGES,
  and bluetooth/Android.bp (filegroup vnd_exynos9820.txt -> libbt_vndcfg.txt). FIX APPLIED
  LOCAL-ONLY: added bluetooth/Android.bp + soong_config_set + libbt-vendor:64 in common.mk.
  Also: adb root NEVER works despite ro.debuggable=1 because adbd caches its debuggable check
  at early start (packages/modules/adb/daemon/main.cpp: ANDROID_DEBUGGABLE ||
  __android_log_is_debuggable() evaluated before system/build.prop lands). FIX APPLIED
  LOCAL-ONLY: gen_build_prop.py now skips ro.secure=1 when BuildBrokenDupSysprop is set
  (device must be rebuilt for both fixes to land).
  INCIDENT: phone dropped off USB completely right after `adb root` attempt (adbd restart +
  USB gadget unbind glitched VM passthrough?) — device NOT reappearing in lsusb; asked user
  to replug. HOST RISK: 'Broadcast ... system will reboot now!' seen 18:34 UTC (root wall
  msg); host still up at 19:00 UTC, no shutdown process — verify host survival next session.
  file_editor tool BROKEN this session (drops text params) — use terminal sed instead.

- 2026-10-25 — CONTEXT-RUN-OUT: v13 build running (build13.log, launched ~19:24 UTC after
  host reboot). Soong full analysis (50 min, cached now) + kati PASSED the libbt-vendor
  module check (fix = PRODUCT_SOONG_NAMESPACES += hardware/broadcom/libbt in exynos9820-common
  common.mk, line ~321; fork had dropped it — that's why soong never built the namespace).
  Also confirm previous-build parity: working v12 was TARGET_BUILD_VARIANT=userdebug
  (rebuild13-debuggable.log), same as v13. NEXT: when build finishes, sign with
  /srv/android/sign-target.sh (artifacts to /srv/android/flash-day/), then flash per
  handover-4 recipe. On device verify: BT turns on (svc bluetooth enable, no
  "unable to open libbt-vendor.so" in logcat), adb root gives uid 0 (ro.secure=0 now
  emitted), then finish handover-5 checklist (audio sound test, GNSS fix, camera open,
  setup wizard). Phone was OFF-USB at 19:08 (lost right after adb root attempt); user asked
  to replug — check `lsusb | grep 04e8` first. Full session detail:
  docs/flash-day-handover-6.md + MEMORY entry same date.

- 2026-10-24 — **FIRST FULL BOOT SUCCESS. Handover #5 (docs/flash-day-handover-5.md) — READ THAT.**
  Phone boots to home screen with adb, WiFi, LTE (Telekom.de, fraenk SIM LOADED), and cbd+rild
  running (Option-B cpboot_v3 WORKS on device, baseband N975FXXS9HWH6, SHANNON5000).
  Two root causes fixed in v12 build: (1) crDroid's SPOOF_SAFETYNET init feature overrides
  device.mk ro.debuggable=1 at runtime → adb unauthorized; disable it in device tree init.
  (2) d2s manifest.xml declared IKeyDisabler/IAdaptiveBacklight HALs whose sysfs nodes don't
  exist → PhoneWindowManager blocks in waitForDeclaredService → system_server hang. Remove
  unsupported HAL interfaces from manifest.xml. Flash recipe unchanged (handover #4).
  Device tree fixes are LOCAL-ONLY in /srv/android/nopenix-d2s — do not push yet.
- 2026-10-22 — HANDOVER #3 written: docs/flash-day-handover-3.md (READ THIS ONE).
  Full rebuild with Lineage kernel 693d1da93597 SUCCEEDED. New artifacts staged in
  /srv/android/flash-day/: Nopenix-signed-ota.zip md5 f2813d9b8c6ffc6e18984f5617ea0699
  (boot kernel 4.14.356-openela-rc1-g693d1da93597), Nopenix-recovery-signed.img md5
  00e4b9c73424c7ceabdb7bae06efed7a, vbmeta-signed.img (flags=3, rollback 1775001600).
  cbd modem daemon built and included (vendor/bin/cbd). Phone is in DOWNLOAD MODE;
  heimdall detect works but flash handshake FAILS (libusb timeout on interface 1,
  tried verbose/debug, modprobe cdc_acm, retries — consistent). Likely USB passthrough
  regression. NEXT: re-enter download mode fresh, or have user run heimdall on HOST
  PC to bypass passthrough, or dd vbmeta from TWRP if reachable. Then boot Lineage
  recovery, sideload OTA (NOT from TWRP). Full details in handover-3.md.
- 2026-10-22 — HANDOVER #2 (docs/flash-day-handover-2.md): session was context-bound.
  Verified current artifacts: Nopenix-signed-ota.zip md5 5e284e13..., recovery img md5
  07c9e60e... (OLDER handovers/MEMORY entries cite 82f4477c/a9be748e — those are pre-
  SPL-fix artifacts, do not confuse). Phone was NOT connected: adb empty, lsusb no 04e8,
  heimdall print-pit failed 3x (no device). NOTHING was changed this session. Next LLM:
  ask user to replug phone → TWRP (verify /data still formatted) → heimdall-flash OUR
  recovery → sideload in OUR Lineage recovery (user TWRP lacks retrofit dyn-partitions
  support). Then follow handover doc steps 4–6.
  2026-10-20 — FLASH-DAY STATUS
- 2026-10-21 — BOOTLOOP #3 ROOT CAUSE (bpfloader-failed): After SPL fix + format data + successful
  sideload (16:04, our Lineage recovery, exit 0), phone STILL bootloops: init reboots with
  'reboot,bpfloader-failed'. netbpfload loads 9 tethering maps OK, then FAILS loading program
  schedcls_tether_downstream6_ether with EPERM and NO avc denials. On-device reproduction via
  custom static aarch64 bpf harness (/tmp/bpf_test*.c, cross-compiled with
  aarch64-linux-gnu-gcc) captured the verifier log: "invalid bpf_context access off=176 size=4".
  CHAIN: (1) kernel = 4.14.355-openela (Phoenix merge, ae1152aa0a33) whose kernel/sys.c newuname()
  FAKE-unames "5.4.186" for comm bpfloader/netbpfload/netd (Lineage policy since 2024, commit
  04ab1a48); (2) netbpfload therefore selects the 5_4-variant tether progs; (3) 25Q4 Connectivity
  (May-2025+ commits 954bc98a22/5d79fdffd3/84c89b1498) made the 5_4 progs access skb->gso_segs(164)
  and skb->gso_size(176); (4) the 4.14 kernel's UAPI __sk_buff is only 168 bytes (no
  tstamp/wire_len/gso fields) so verifier rejects off>=168. ro.build.type=user also suppresses the
  verifier log dump (isUser() check in loadCodeSections). /metadata = omr partition (fstab).
  Wiped stale /metadata/vold metadata-encryption key (created 2026-10-18 by 202609-SPL build,
  unwrappable after SPL downgrade) → fixed the keymaster INVALID_KEY_BLOB bootloop #2.
  adb root WORKS in our recovery (uid 0 u:r:su:s0). Fix being developed: verify official 12.9's
  offload.o (downloading from sourceforge) to determine whether official predated gso commits.

- 2026-10-21 — BOOTLOOP #3 REAL FIX: kernel tree was pinned to the WRONG SOURCE. The official
  crDroid d2s v12.9 (20260426) kernel is **4.14.356-openela-rc1-g693d1da93597** from
  **LineageOS/android_kernel_samsung_exynos9820** commit 693d1da93597 (NOT the crdroidandroid
  fork we pinned, which is stuck at 4.14.355 ae1152aa0a33 = Dec 2024; crdroidandroid's 16.0
  kernel branch never got the later Lineage commits). Official's tethering offload.o is
  byte-identical to ours (md5 f39685c7...) — so the programs were never the difference; the
  KERNEL was. Lineage's 693d1da93597 kernel adds to UAPI __sk_buff: tstamp/wire_len/gso_segs/
  gso_size fields (matching the bionic layout the APEX progs compile against) + verifier
  convert_ctx_access cases for them (bpf_convert_shinfo_access) — making the 5_4-variant progs
  verify cleanly on the fake-5.4 uname. FIX APPLIED: fetched 693d1da93597 from LineageOS repo
  into the kernel tree (fast-forward descendant, 1937 commits ahead, 0 behind), checked out
  branch official-v129, reverted the temporary device.mk ro.bpf.kver_override experiment, and
  kicked off full rebuild (brunch d2s, log: /srv/android/nopenix-rebuild.log). After build:
  sign via /srv/android/sign-target.sh, flash boot via heimdall or re-sideload OTA.
  Gotchas: SourceForge download needs curl -L + resume (-C -) for 1.5GB; sdat2img transfer-list
  format = "new <argcount>,s1,e1,s2,e2..." where argcount IS the count of following numbers
  (pairs of start,end blocks); system.img from .new.dat+transfer.list extracts via debugfs.


- 2026-10-21 — MODEM FIX IMPLEMENTED (Option B, user-approved): added
  `soong_config_set(cbd,protocol,sipc)` + `soong_config_set_bool(cbd,use_legacy_sipc_ioctl,true)`
  to exynos9820-common BoardConfigCommon.mk and `cbd` to RIL PRODUCT_PACKAGES in
  common.mk (AOSP working tree /srv/android/nopenix-d2s). Source-built cbd comes from
  hardware/samsung_slsi-linaro/exynos/cpboot_v3 (Apache-2.0), ABI-verified against our
  4.14 kernel (all ioctls+structs match; see rea/STATUS.md). NOT yet rebuilt/flash-tested.
  Fork has other uncommitted changes from earlier sessions — do NOT commit those with
  modem work.

- 2026-10-21 — MODEM/RE SESSION (`rea/` workspace): all Samsung modem RE work lives in
  `rea/` (README.md = entry point, STATUS.md = handoff). Root cause of missing modem:
  **`/vendor/bin/cbd` (cpboot-daemon) is missing from the image** — proprietary-files.txt
  lists `-vendor/bin/cbd` but TheMuppets 23.2 tree dropped that blob (22.2+). Two fixes:
  (A) restore blob from rea/bin/blobs/cbd (TheMuppets lineage-22.1, sha b3303b91...) or
  (B, recommended) build open-source `cpboot_v3` exactly as upstream Lineage 23.2
  exynos9820-common does (2 soong_config lines in BoardConfigCommon.mk + `cbd` in
  PRODUCT_PACKAGES). Full ABI verification (ioctls, structs, TOC parse) done — see
  `rea/docs/cbd-ioctls-and-flow.md`, `rea/STATUS.md`. Kernel side has NO gap
  (s5000ap + shmem + modem_v1 compiled, System.map verified). All libsec-ril deps
  present (25/25). Modem = Shannon S5000AP, baseband N975FXXS9HWHA (already in OTA).
  DO NOT touch build tree for this without user approval.

- 2026-10-20 — FLASH-DAY STATUS (end of session, READ THIS FIRST): Phone = user's
  personal daily driver SM-N975F (d2s), serial RF8MC0SAXCJ. Sequence so far: (1) built
  signed OTA + recovery, (2) user flashed our recovery — WORKED, (3) sideloaded our
  signed OTA — BOOTLOOP, (4) root cause IDENTIFIED from last_kmsg: 'reboot,netbpfload-missing'
  — netbpfload binary lives in com.android.tethering APEX (capex present in build) but
  apexd FAILED to decompress apexes into /data/apex/* because /data still held crDroid
  12.9's OLD encrypted userdata (FBE keys mismatch with our 16.0 build). NOT a kernel or
  vendor issue. (5) FIX APPLIED: TWRP 'twrp format data' executed successfully over adb,
  (6) user was rebooting recovery to remount /data when USB dropped (phone physically
  dropped, cable disconnected). NEXT SESSION MUST: adb connect, confirm recovery/TWRP,
  then adb sideload /srv/android/flash-day/Nopenix-signed-ota.zip (md5 82f4477c...),
  then reboot and watch first boot. If still bootloops: pull /proc/last_kmsg + pstore,
  check netbpfload/apexd again. Fallback: TWRP restore of user's 12.9 backup.
- 2026-10-20 — TWRP is on the phone now (user installed it; shows as omni_d2s, kernel
  4.14.113-g55f042627, TWRP 'twrp' CLI works over adb: 'twrp format data' etc). TWRP
  recovery identifies as 'recovery' in adb devices. heimdall NOT usable simultaneously
  (device must be in download mode for heimdall, recovery for adb).
- 2026-10-20 — Flash-day artifacts live in /srv/android/flash-day/: Nopenix-signed-ota.zip
  (1.52GB, md5 82f4477ce628df6e553544e48c868270), Nopenix-recovery-signed.img (67MB, md5
  a9be748e6dedf7e7822d0e4ffb9b176c), pit/d2s.pit (device partition table backup - KEEP!).
  User's TWRP backup of 12.9 exists on their side (they confirmed making it).
- 2026-10-20 — adb/heimdall installed on host: apt adb fastboot heimdall-flash; udev rule
  /etc/udev/rules.d/51-android.rules for vendor 04e8+18d1. USB passthrough to this KVM
  guest WORKS (user physical cable -> host -> guest). Phone appears as 04e8:6860 (MTP/adb)
  or 04e8:685d (download mode). Sometimes needs cable replug to re-enumerate.
- 2026-10-20 — Stock firmware download attempts ALL BLOCKED from this datacenter IP:
  samfw.com (403), sourceforge (403), samsung FOTA fota-cloud-dn.ospserver.net (403),
  samsung-firmware.org (DNS fail). Samsung FUS API (neofussvr.sslcs.cdngc.net) WORKS for
  nonce+inform but returns Status 401 (auth rejected) on NF_DownloadBinaryInform —
  Frija-style auth (plain nonce + make_signature + logic_check) tried ~8 variants incl.
  correct SESSION cookie; likely requires IMEI-registered device_id or newer FUS protocol.
  NOT NEEDED anyway: our own signed OTA zip IS the base image (contains full
  system/vendor/product .new.dat.br images). TWRP format data + sideload = clean install.
- 2026-10-20 — nanosamfw tool cloned to /tmp/nanosamfw (python FUS client), patched
  fus/crypto.py (Cryptodome instead of Crypto, latin-1 nonce fallback, safe derive_key).
  /usr/bin/python3 has pycryptodome/tqdm/requests via apt python3-* packages. Default
  'python3' is a uv venv WITHOUT these - use /usr/bin/python3 for FUS work.
- 2026-10-20 — SPL MISMATCH ROOT CAUSE (post-format bootloop): TEE keymaster refused
  to unwrap FBE key: key_os_patchlevel(202609) > TEE _os_patchlevel(202604) — the
  bootloader/TEE reports the ROOT OF TRUST from the last STOCK firmware (SPL 2026-04,
  One UI 5.1 base) and REJECTS any keymaster operation with a HIGHER patch level.
  Fix: rebuilt with RELEASE_PLATFORM_SECURITY_PATCH=2026-04-01 (patched
  vendor/lineage/release/flag_values/bp4a/RELEASE_PLATFORM_SECURITY_PATCH.textproto,
  which crDroid had set to 2026-09-01). Verified: out build.prop now shows
  security_patch=2026-04-01. NOTE: with SPL 202604 the ROM CLAIMS an older SPL than
  our actual patch set — acceptable for a test device, flag for future review (the
  ASB content in our tree is still newer; only the DECLARED SPL is downleveled).
- 2026-10-20 — Second sideload FAILED with 'updater process ended with 1: the current
  recovery does not support dynamic partitions'. Analysis: d2s PIT has NO super
  partition (SYSTEM/VENDOR/PRODUCT are real partitions) — the ROM uses the RETROFIT
  dynamic partitions path. The OTA updater-script calls two custom edify functions:
  exynos9820.retrofit_dynamic_partitions() (device-specific, defined in
  device/samsung/exynos9820-common/recovery/recovery_updater.cpp, baked into the
  OTA's update-binary via TARGET_RECOVERY_UPDATER_LIBS) and update_dynamic_partitions()
  (built into Lineage recovery + modern TWRP). The custom fn IS embedded in our OTA's
  update-binary (verified: strings shows exynos9820.retrofit_dynamic_partitions). The
  failure likely came from the USER'S TWRP build lacking retrofit support, or from
  running sideload in a recovery that doesn't execute the embedded update-binary
  extensions. NEXT: confirm which recovery showed the error, and/or sideload in OUR
  Lineage recovery (which we built WITH the extension). If our recovery also fails,
  check that librecovery_updater_exynos9820 was actually linked into the OTA
  update-binary (obj/PACKAGING/target_files_intermediates/*/OTA/ bin dir).

- 2026-10-20 — SPL MISMATCH ROOT CAUSE (post-format bootloop): TEE keymaster refused
  to unwrap FBE key: key_os_patchlevel(202609) > TEE _os_patchlevel(202604) - the
  bootloader/TEE reports the ROOT OF TRUST from the last STOCK firmware (SPL 2026-04,
  One UI 5.1 base) and REJECTS any keymaster operation with a HIGHER patch level.
  Fix: rebuilt with RELEASE_PLATFORM_SECURITY_PATCH=2026-04-01 (patched
  vendor/lineage/release/flag_values/bp4a/RELEASE_PLATFORM_SECURITY_PATCH.textproto,
  which crDroid had set to 2026-09-01). Verified: out build.prop now shows
  security_patch=2026-04-01. NOTE: with SPL 202604 the ROM CLAIMS an older SPL than
  our actual patch set - acceptable for a test device, flag for future review (the
  ASB content in our tree is still newer; only the DECLARED SPL is downleveled).
- 2026-10-20 - Second sideload FAILED with 'updater process ended with 1: the current
  recovery does not support dynamic partitions'. Analysis: d2s PIT has NO super
  partition (SYSTEM/VENDOR/PRODUCT are real partitions) - the ROM uses the RETROFIT
  dynamic partitions path. The OTA updater-script calls two custom edify functions:
  exynos9820.retrofit_dynamic_partitions() (device-specific, defined in
  device/samsung/exynos9820-common/recovery/recovery_updater.cpp, baked into the
  OTA's update-binary via TARGET_RECOVERY_UPDATER_LIBS) and update_dynamic_partitions()
  (built into Lineage recovery + modern TWRP). The custom fn IS embedded in our OTA's
  update-binary (verified: strings shows exynos9820.retrofit_dynamic_partitions). The
  failure likely came from the USER'S TWRP build lacking retrofit support, or from
  running sideload in a recovery that doesn't execute the embedded update-binary
  extensions. NEXT: confirm which recovery showed the error, and/or sideload in OUR
  Lineage recovery (which we built WITH the extension). If our recovery also fails,
  check that librecovery_updater_exynos9820 was actually linked into the OTA
  update-binary.

- 2026-10-14 — SIGNED ARTIFACTS DONE (Phase 2 core): out/Nopenix-signed-ota.zip
  (1.52 GB, md5 82f4477c...) + out/Nopenix-recovery-signed.img (67 MB, md5 a9be748e...),
  both signed with ~/.android-certs (10 RSA2048 certs, subject CN=Nopenix Release,
  sha256 fp 12:1C:87:C0...26:AA, valid to 2056). Verified: otacert subject == our

- 2026-10-14 — SIGNED ARTIFACTS DONE (Phase 2 core): out/Nopenix-signed-ota.zip
  (1.52 GB, md5 82f4477c...) + out/Nopenix-recovery-signed.img (67 MB, md5 a9be748e...),
  both signed with ~/.android-certs (10 RSA2048 certs, subject CN=Nopenix Release,
  sha256 fp 12:1C:87:C0...26:AA, valid to 2056). Verified: otacert subject == our
  releasekey cert; ~every APK re-signed with releasekey; white Nopenix logo verified
  inside recovery ramdisk (res/images/logo_image.png, 1024x640 grayscale, white fill,
  transparent bg). NOTE for recovery: logo_image.png in Lineage recovery is rendered
  on black bg in charge/splash mode.
- 2026-10-14 — Signing toolchain gotchas (all unblocked, fixes are build-local):
  sign_target_files_apks needs (a) TOP env + lunch lineage_d2s-bp4a-userdebug,
  (b) SELINUX_IGNORE_NEVERALLOWS=true (neverallow system_server sys_module from
  exynos9820-common system_server.te), (c) PYTHONPATH += external/avb,
  system/apex/apexer, system/update_engine/scripts, (d)
  PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python (host protobuf 5.x vs old generated
  pb2), (e) regenerated ota_metadata_pb2.py with protoc 3.21 (upstream pb2 used
  legacy descriptor API → map<string,string> property_files assignment crashed),
  (f) upstream common.py PartitionMapFromTargetFiles crashes when input is a
  ZipFile/zip path (expects extracted dir) — patched to resolve against out/tf-dir;
  sign script unzips target_files to out/tf-dir first. Script: /srv/android/sign-target.sh.
- 2026-10-14 — Recovery logo custom: replaced logo_image.png in bootable/recovery
  res-{mdpi..xxxhdpi}/images with user SVG rendered white (ImageMagick: -fill white
  -colorize 100, resize 70% of canvas height, gravity center). d2s is header v1 boot
  image: ramdisk at page+ksz (page=2048, from header offsets 8/16), gzip+cpio unpack.

- 2026-10-13 — FIRST NOPENIX BUILD SUCCEEDED on the build host (/srv/android, 500G ext4 at
  /dev/vda raw, 31G RAM + 24G swap at /srv/android/swapfile needed for soong OOM).
  Product: crDroidAndroid-16.0-20261013-d2s-v12.12.zip (1.52 GB) + recovery.img (67 MB).
  Full chain: lunch lineage_d2s-bp4a-userdebug (crDroid's aosp_target_release=bp4a — NOT
  ap3a! ap3a => SDK35 => missing sdk:36 variants => uprobestats crtbegin failures).
- 2026-10-13 — Dep-repo era pins are MANDATORY: lineage-23.2 branch HEADs move; the d2s
  trees (Jan 2025) need Apr-2026 dep state. Pins live in build host
  .repo/local_manifests/pin-hw.xml (capture to manifests/ later): hw/samsung 7eda6c8,
  hw/lineage/interfaces e59aaa7, hw/lineage/compat 98b61d0, slsi_sepolicy 49927582,
  slsi config fa6c5de, exynos 7cbe68f, exynos5 7a7c982, graphics dece8a0,
  interfaces aa39734, openmax 15ab308.
- 2026-10-13 — Local build fixes applied (build-local, should become fork PRs):
  (1) exynos9820-common: usage_64bit soong_config_set→set_bool; common.mk/common_pie_launched.mk
  stale @1.0 HIDL module names → AIDL names (livedisplay-service.samsung-exynos,
  powershare-service.samsung, touch-service.samsung), audio.primary.exynos9820→
  audio.primary.universal9825 (slsi name-substitution by TARGET_BOARD_PLATFORM),
  fastcharge@1.0 dropped (sunset upstream), gralloc.exynos9820/libbt-vendor dropped;
  manifest.xml HIDL lineage HALs → AIDL entries; sepolicy/vendor: removed spen type/attr/
  service/file_context dups now provided by pinned slsi sepolicy (kept cpdebug_efs_file —
  slsi does NOT declare it); (2) hw/samsung Android.bp soong_namespace imports += vendor
  samsung namespaces (keymaster blob visibility); (3) vendor Android.bps: check_elf_files:
  false on prebuilts (era-mismatched blobs fail strict check); (4) vendor/lineage
  config/common.mk: removed '-prebuilts/misc/protobuf_vendorcompat' from
  PRODUCT_SOURCE_ROOT_DIRS (libsec-ril needs libprotobuf-cpp-full-3.9.1-vendorcompat);
  added audio.primary.universal9825 to EPE allowlist; (5) vendor/lineage/tools/
  clean_headers.sh: rm generated linux/sched{.h,/types.h} (bionic sched_param redefinition);
  (6) .repo/repo/manifest_xml.py: manifest -r tolerant of phantom platform/* projects
  (emits zero SHA) — build-manifest.xml informational only.
- 2026-10-13 — repo/build gotchas: `repo sync` w/o --no-clone-bundle downloads FULL
  bundles (~60GB clang) ignoring clone-depth! Always: `repo sync -c --force-sync
  --no-clone-bundle --no-tags`. repo only applies clone-depth to NEW clones; use
  slim-project.sh (/srv/android, shallow-replaces pack by SHA) to slim fat packs whose
  worktree is valid. soong_build needs >31G RAM => swap required. `repo manifest -r` /
  repo status can show phantom platform/* projects after local-manifest overrides —
  harmless with the patched manifest_xml.py.
- 2026-10-13 — bacon zip is signed with AOSP testkey by default (zip-signed flow);
  proper release = sign_target_files_apks with ~/.android-certs (10 Nopenix RSA2048
  certs generated, no passphrases, subject CN=Nopenix Release) — Phase 2.

- 2026-09-03 — Blob check DONE (Phase 1): TheMuppets lineage-23.2 blobs are complete for
  the 16.0 device trees. Proprietary-files.txt lists 6 "missing" entries but none are
  needed: the 5 d2s 32-bit vendor/lib libs (libTOFProc_interface, libbauthserver,
  libbauthtzcommon, libdatazip, libiu456_datapath_processor) were deliberately deleted
  in TheMuppets b98d195 "Regenerate for elfchecks" (Android.bp ships arm64 src only);
  `cbd` was dropped from the blob repo in 9064571 "Build cbd from source" — Lineage
  universal9820-common (lineage-23.0) builds cbd as a source module
  (PRODUCT_PACKAGES += cbd in common.mk). Caution: the crDroid 16.0 exynos9820-common
  tree does NOT contain that cbd source module (no PRODUCT_PACKAGES entry, no
  Android.bp module) — prebuilt cbd from NopeNix common 13.0 may be required if RIL
  fails. Verdict: don't fall back to crDroid 13.0/14.0 blobs (21-entry gap incl. the
  whole kang'd AIDL RIL stack); keep TheMuppets.
- 2026-09-03 — Forks are verbatim copies of upstream: NopeNix/android_device_samsung_d2s@16.0
  and _exynos9820-common@16.0 proprietary-files.txt are byte-identical to
  crdroidandroid 16.0. All 8 hardware deps in nopenix.xml exist at lineage-23.2 on
  LineageOS (raw-file 404s on empty repos are normal; use the git-trees API to probe).
- 2026-09-03 — This sandbox cannot host a build: 29 GB disk (6.8 GB free), 15 GB RAM.
  repo sync + brunch d2s must run on the user's 250 GB+/32 GB host per build-guide.md.

- 2026-10-04 — The official d2s maintainer is Pedro Araujo "deuspivete" (not FreeRunner2017 —
  FreeRunner is a different Note10-series maintainer from earlier ROMs). deuspivete's local
  manifest / exact build recipe was never published; OTA JSON in crdroidandroid/android_vendor_crDroidOTA
  (branch 16.0, `d2s.json`) links the three device repos but not blobs.
- 2026-10-04 — crdroidandroid proprietary blob repos (proprietary_vendor_samsung_d2s &
  _exynos9820-common) only have branches 13.0/14.0, far behind the Lineage-23.2 base of
  crDroid 16. TheMuppets has lineage-23.2 blobs for both → default blob source (decided).
- 2026-10-04 — GitHub-hosted runners cannot build this ROM (~84 GB disk, ~7 GB RAM, 6 h job
  limit vs 150+ GB / 16+ GB RAM needs). Builds happen locally; releases pushed manually.
- 2026-10-04 — Updater app (crDroid/Lineage) matches OTA JSON `version` against
  `ro.lineage.build.version` — do NOT rename PRODUCT_NAME away from `lineage_d2s` or OTA
  version matching breaks. Brand via props/display strings instead (see docs/branding.md).
- 2026-10-04 — First Nopenix build cannot be OTA'd directly from official crDroid 12.9:
  official recovery trusts crDroid release keys only. Path = flash our recovery + sideload
  once manually; afterwards Updater works (see docs/ota.md).
- 2026-10-04 — VoLTE/VoWiFi are known-broken on the exynos9820 family in all these ROMs;
  do not treat as a regression we introduced.
- 2026-10-04 — Beware confusion: `a10` / A10s (SM-A107F) are DIFFERENT Samsung devices.
  crDroid's `d2s` = Galaxy Note10+ (SM-N975F). Some XDA threads mix these; trust the OTA JSON
  and device repos, not thread titles.
- 2026-10-22 — Bootloop #4 root cause: userdata partition had NO valid fs (no f2fs magic @1024,
  no ext4 @1080 — leftover encrypted garbage from TWRP-era wipes). vold never mounts /data
  (fs_mgr skips: invalid f2fs magic), apexd fails "Failed to open decompression destination
  /data/apex/decompressed/com.android.tethering@...apex: No such file or directory" →
  tethering APEX never activates → netbpfload missing BPF progs → exit 1 → init
  reboot_on_failure 'reboot,netbpfload-missing'. Diagnosis chain: last_kmsg (pstore
  dmesg-ramoops-0.enc.z is encrypted, but /proc/last_kmsg readable in recovery) shows
  apexd+init msgs. FIX: from Lineage recovery (adb root works):
  `make_f2fs -g android /dev/block/by-name/userdata 60062720` (vold was never triggered
  because fstab rec has no force_format; system's mount_with_alternatives only warns).
  Verified magic + `mount -t f2fs -o ro`. LESSON: after TWRP `format data`, ALWAYS verify
  fs magic at offset 1024 (f2fs) before first system boot; TWRP format may leave
  garbage if interrupted (this box: TWRP "format data completed" 2026-10-20 but USB
  dropped mid-session — partition was never actually fully formatted).
- 2026-10-22 — heimdall handshake failure after long Download-Mode idle: control xfer OK
  (detect works) but bulk xfer fails ("Failed to send handshake"). Fix = fresh Download
  Mode re-entry (user replug). Then flash succeeds. usbreset via sysfs does NOT help.
  Keep artifacts staged in /srv/android/flash-day/ (md5s in handover-3 are current).
- 2026-10-22 — Flash-day session 3 (rounds 6-8): (1) gralloc sepolicy fix (allow
  hal_graphics_allocator_default → graphics_device dir/file/chr_file in
  device/samsung/exynos9820-common/sepolicy/vendor/hal_graphics_allocator_default.te)
  removed ALL avc denials but SF STILL SIGABRT-loops → root cause still unknown,
  need logcat. (2) Sideload OTA of 8aed06b3 build failed 3× DIFFERENTLY: 2×
  "Error in /sideload/package.zip (killed by signal 7)" deterministic time_total=31
  (both times in post-panic recovery), 1× adb connection drop mid-transfer. The
  successful installs earlier were from fresh recovery boots. (3) BCB route
  (--update_package=/data/ota.zip) works but recovery serves /data packages via
  FUSE as /sideload/package.zip, then setup_install_mounts() fails
  "Failed to unmount /data: Device or resource busy" (fuse daemon holds fd) →
  /data-hosted OTA via BCB is a dead end on this recovery. /cache too small
  (600MB) for 1.5GB zip. (4) WORKING FLASH PATH: chunked adb push (split -b 400M;
  single pushes >~800MB collapse to ~1MB/s on this KVM passthrough; chunks run
  100-1000MB/s each!) → `cat /data/chunk-* > /dev/block/by-name/system` + md5sum
  verify block device vs host file. Flashed boot/dtbo/vbmeta/super all verified.
  super.img built locally: build_super_image.py out/signed-target_files.zip →
  sparse 2.95GB → simg2img → 6.5GB raw; lpdump confirmed layout matches device
  (single-slot Samsung: partitions named system/vendor/product/odm/system_ext,
  no _a suffix). (5) fastbootd from VM unusable: Samsung gadget advertises
  bInterfaceProtocol=1 (AOSP fastboot wants 3) — patched host fastboot.cpp to
  accept protocol 1 & rebuilt (out/host/linux-x86/bin/fastboot); still flaky:
  gadget re-enumerates every command, then USB dropped off bus entirely.
  (6) adb server respawns (watchers/canvas) and re-claims USB device via usbfs,
  starving fastboot — kill adb server right before fastboot. (7) init.debug.rc
  round 1: logcat -f /dev/kmsg crashed instantly ("Connection reset by peer");
  adbd never seen. Round 2 = `logcat | tee /dev/kmsg` + explicit `start adbd`.
  (8) Lineage userdebug: ro.adb.secure=1 + ro.debuggable=0 UNLESS
  WITH_ADB_INSECURE=true at build time. (9) /data is PLAINTEXT raw f2fs (no
  metadata encryption active — /metadata/vold exists but empty-ish); pushed
  files read back md5-clean; FBE-looking dirs exist under /data/misc (per-dir
  policies) but /data root is unpolicied → staging files readable across
  recovery reboots.
- 2026-10-23 — Bootloop #7 (bootanimation loop) root cause: missing libshim_camera.so. The
  libexynoscamera3 blob (TheMuppets 23.2) links against libshim_camera expecting BOTH the
  old GraphicBufferMapper::unlock(const native_handle*) symbol AND exynos::Fence class
  symbols (_ZN7exynos55FenceC1Ei, C1Eunique_fd, 4waitEi + vtable). The in-tree shim
  (device/samsung/exynos9820-common/shims/libcamera) only provides unlock; exynos9825.mk
  (which d2s inherits) does NOT add libshim_camera to PRODUCT_PACKAGES (only the -r
  variant does). Camera HAL dlopen fails → vendor.camera.provider SIGSEGV (fault addr 0x10)
  → kernel panic. FIX: (1) extended shims/libcamera/GraphicBufferMapper.cpp with a faithful
  exynos::Fence class (ABI from disassembling deuspivete's official v12.9 libshim_camera.so:
  layout vptr+int+int fd, vtable 2 slots (dtor, deleting dtor), wait()=sync_wait+close+return
  -errno, fd=-1 → return 0); added libbase to shim shared_libs; (2) added libshim_camera
  to exynos9825.mk. KEY EVIDENCE PATH: logcat→kmsg streamer (init.debug.rc tee /dev/kmsg)
  FINALLY captured the dlopen failure line. Official v12.9 vendor mount workflow: brotli -d
  vendor.new.dat.br, apply transfer.list 'new' ranges to flat img, mount -t erofs,loop —
  worked for direct comparison (md5 libGLES_mali identical, so blob set matches).
- 2026-10-23 — gralloc.universal9825.so (SLSI gralloc3 legacy hw module) was missing from
  our build → mali "Invalid handle" → skia EGL_BAD_ALLOC (0x300c) → RenderEngine SIGABRT
  loop (bootloop #6). TWO fixes: (1) PRODUCT_PACKAGES += gralloc.universal9825 in
  exynos9820-common/common.mk Display section; (2) CRITICAL: the slsi gralloc3
  Android.bp declares its OWN soong_namespace, so soong never parsed it — must add
  PRODUCT_SOONG_NAMESPACES += hardware/samsung_slsi-linaro/exynos/gralloc/gralloc3.
  (gralloc4 has no namespace block → parsed under parent ns → worked). Verified against
  official v12.9 vendor image which contains gralloc.universal9825.so (89.5KB).
  After fix: phone BOOTS ANDROID (MTP enumeration, boot animation renders!).
- 2026-10-23 (later) — Camera shim FIX #1 FAILED silently: I wrote the Fence shim in
  namespace `exynos` but the blob needs `exynos5` (_ZN7exynos55FenceC1Ei = exynos5::Fence).
  Lesson: VERIFY exported symbol names against the blob's UND list BEFORE building
  (readelf --dyn-syms on the .so, decode the mangled name). The shim now exports the right
  names after renaming namespace exynos → exynos5 (verified with a test compile:
  _ZN7exynos55FenceC1Ei + _ZN7exynos55Fence4waitEi produced). Bootloop #8 (bootanimation
  loop persists) root cause was this same dlopen failure repeating.
  Rebuild in flight: rebuild-shim2.log / sign10.log.
- 2026-10-23 (afternoon) — Flash-state verification workflow that saved us: dd + md5 per
  400MB chunk BEFORE writing to super; then read-back verify region-by-region. Confirmed
  the 13:30 dd flash DID land the exynos5Fence shim (erofs mount of raw vendor region
  extracted from sda25: sector 4689920, 393000 sectors). The user's "still looping"
  report came BEFORE the new flash was applied — phone hadn't booted the new build yet.
  ALSO: /proc/last_kmsg only updates after panic/reboot from a FAILED boot; the 11:29
  kmsg was stale. AVB check: dev vbmeta boot hash (49917952 bytes, salt b65c5b...) =
  sha256(salt+boot[:49917952]) ✓ — boot image valid for its vbmeta.
- 2026-10-23 (evening) — Bootloop #9 (bootanimation loop, gralloc+camera shim build):
  camera dlopen FIXED (no dlopen errors in 19:23 boot kmsg!). New failure: system_server
  hangs >33min in early boot (last progress marker SystemServerTiming: StartDreamManagFull
  19:18:01), Watchdog fires WAITED_UNTIL_PRE_WATCHDOG, dumps native stacks via
  tombstoned intercept (in-memory, LOST on reboot — not written to /data due to
  'skipping tombstone file creation due to intercept'). Watchdog MAIN thread itself
  spams 82x 'Waited one second for vendor.lineage.touch.IKeyDisabler/default' — touch
  HAL (vendor.lineage.touch-service.samsung) never registers in servicemanager. Also:
  adbd in system gets 'FUNCTIONFS_BIND timed out' → USB adb never enumerates in system
  boot (configfs/UDC wiring issue; recovery adb works fine). Kernel panic at end was
  USER force-reset (VOL_DOWN+POWER at 19:23:21, hard_reset_hook in interrupt — benign).
  NEXT: build with WITH_ADB_INSECURE=true (ro.adb.secure=0, ro.debuggable=1) → when hang
  hits, adb root works in system → capture /data/tombstones + full java stack of
  system_server. ALSO fix init.debug.rc UDC write ordering + verify touch HAL start
  (it needs /sys/class/sec/sec_touchkey nodes — check sec_ts driver state at that point).
  Build in flight: rebuild-insec.log / sign11.log.
- 2026-10-23 (night) — Handover #4 written: docs/flash-day-handover-4.md (also at
  /srv/android/flash-day/HANDOVER-4.md). READ THAT FIRST. State: v4 build (exynos5
  camera shim) on flash; phone boots but system_server hangs at StartDreamManager,
  Watchdog fires, stacks lost (tombstoned intercept). Touch HAL never registers
  (82x IKeyDisabler waits). adbd in system: FUNCTIONFS_BIND timeout (USB adb broken in
  system, works in recovery). NEXT: rebuild w/ ro.debuggable=1 (device.mk patched,
  NOT built), then capture tombstones/java stacks via adb in system. Flash recipe +
  all gotchas in handover-4. v4 md5s: OTA b5e02f17, recovery 9c277226.
- 2026-10-26 (later) — **v13 CONFIRMED WORKING. Setup wizard completed, system fully
  alive.** The handover-7 "adb does not connect" mystery: adbd was fine all along — the
  phone just needed the RSA authorization prompt accepted (setup wizard + unauthorized
  state hid it). `adb devices` showed unauthorized after user re-enabled ADB; accepting
  the prompt fixed everything. Subsystem verification: BT **ON since boot, 0 crashes**
  (libbt-vendor glue fix WORKS); LTE Telekom IN_SERVICE voice+data+SMS; WiFi ok; speaker
  audio ok; full sensor list ok; S-Pen (sec_e-pen) ok; camera 5 devices enumerated; GNSS
  service up (no fix tested — needs outdoor). NOTE: ro.secure=1 on phone + no
  ro.lineage.build.version + display version still says "v12.12-20261025". Root cause
  of ro.secure=1: gen_build_prop.py fix IS in tree (soong/scripts/, gated on
  config["BuildBrokenDupSysprop"]) but that flag was NOT set in the v13 build config —
  adb root therefore still uid=2000. Not blocking; only needed for future diagnosis.
  User-facing tests pending (BT pairing, audio sound, camera photo, GNSS outdoor fix),
  then: push device-tree fixes to NopeNix forks, then OTA release packaging.
- 2026-10-26 — USER DECISION: target = DAILY DRIVER image (banking, real data). Codified
  in docs/daily-driver.md; AGENTS.md header + rule 8, README, ROADMAP, release/ota/
  build-guide/signing/branding updated. Hard requirements: current ASB patch level
  (monthly cadence) + non-debug release builds (no adb-root, no dup-sysprop hacks,
  no Magisk/root). Known limit: unlocked BL + own keys = no Play Integrity; banking
  apps enforcing integrity may fail — test owner's real apps per release and record
  in releases/. Debug builds are bring-up only, never released.

- 2026-10-26 (2nd) — POLICY: two build lines, docs/dev-prod.md is authoritative
  (supersedes the same-morning "no Magisk" stance, which the owner reversed). DEV =
  userdebug + BUILD_BROKEN_DUP_SYSPROP, open playground, CURRENT MAIN GOAL; dev
  publishes to ota/dev.json (nightly) by design — OTA debugging happens on dev.
  PROD = hardened + Magisk root by design (Zygisk denylist for banking; owner's
  proven crDroid-12.9-era posture), SELinux enforcing, owner encrypts. Both lines
  share one signing key set (dev/prod separation is channel+discipline, not crypto).
  Prod OTA rewrites boot -> Magisk re-patch before reboot every time. Single phone:
  default discipline = wipe userdata entering dev and again returning to prod.
  Sequencing: dev Definition of done FIRST, prod only after. Next-session task
  list: docs/flash-day-handover-8.md (branding/variant props -> dev build with
  knobs ON -> flash -> verify -> dev OTA channel -> fork pushes -> GNSS test).
  Key mechanism detail: BUILD_BROKEN_DUP_SYSPROP feeds gen_build_prop.py's
  config["BuildBrokenDupSysprop"] via build/make/core/soong_config.mk:303; the
  local patch is in build/soong/scripts/gen_build_prop.py:350-357 (NOT our fork —
  must be carried as a documented local patch, else a fresh sync loses it).
- 2026-10-26 — **PERMANENT POLICY (user): every future build MUST integrate the latest
  available Android ASB + latest patches of all other components we can get.** Apply to
  both build lines, every build, from now on. Next build should start with
  `repo sync` of crDroid 16.0 upstream to pick up new SPL (current base: 2026-04-01).
- 2026-10-30 (prod flash session) — STANDING RULE from owner: ALWAYS ask
  permission before wiping /data, every time, even when policy says wipe
  (e.g. dev->prod transition). Owner confirmed wipe OK for THIS transition
  only. Never format /data without an explicit fresh OK in that session.
- 2026-11-13 — GPS "no signal" in Traccar + UrbanSportsClub ROOT CAUSE (investigation only, no changes made): com.google.android.gms has runtime ACCESS_FINE/COARSE/BACKGROUND_LOCATION all granted=false with NO USER_SET flag, and uid appops COARSE/FINE_LOCATION=ignore. Consequence: GMS NetworkLocationProvider shows enabled=false/allowed=false and its FusedLocationProvider churns requests (register/deregister loops in dumpsys location event log, 11-11 18:38) then goes OFF — every app using FusedLocationProviderClient (traccar 10363, urbansportsclub 10371, xiaomi.wearable 10367: 11h47m active fused, 0 locations) gets NOTHING. Platform gps provider itself is HEALTHY: Waze (direct HIGH_ACCURACY request) got 4328 locations; GNSS KPI: 8631 fixes over 8d, TTFF ~21s, CN0 ~37.5, GPS+BEIDOU+GALILEO+L5 (BCM4775). Likely fallout of the 2026-11-01 GApps re-flash (MindTheGapps): GMS location consent never completed on the fresh install. RESOLVED same day (owner approved): pm grant com.google.android.gms {ACCESS_FINE,ACCESS_COARSE,ACCESS_BACKGROUND}_LOCATION + am force-stop com.google.android.gms (safe, auto-respawns). Verified via dumpsys location event log: 15:34:34 gps provider received location → delivered to fused_location_provider with WorkSource{traccar}, fused last-location fresh, Traccar MONITOR_HIGH_POWER_LOCATION counting (11s). FLP churn loop GONE. Lesson: after any MindTheGapps flash, GMS location consent never completes → pm-grant gms location perms post-flash as routine step. UI hint: the Settings permission page shows "Google Play Services is your location service" — a red herring, grants must go to gms itself.

- 2026-12-01 (OTA battle plan, step 0/1) — FIRST REAL OTA CYCLE (13.1/Nov ASB).
  Step 0 (breaking-changes): crDroid 13.1 = Nov 2026 ASB (216 CVEs incl.
  zero-click RCE CVE-2026-58868) via manifest forks + lineage-23.2 merges;
  kernel IDENTICAL to upstream (Dec 2024 base, no Nov kernel backports — known gap).
  No partition/vbmeta/format changes found -> no soft-brick vectors from upstream.
  Step 1 sync ran: hit vendor/lineage checkout collision (local staged mods);
  resolved via stash->sync->pop; upstream CR_VERSION bumped 12.13->12.14,
  took upstream value + kept `?=` (nopenix.mk CR_VERSION:=13.0 still wins).
  SPL VERIFIED post-sync: RELEASE_PLATFORM_SECURITY_PATCH=2026-11-01
  (vendor/lineage/release/flag_values/bp4a/*.textproto). Local patches intact:
  gen_build_prop (build/soong), d2s fork 5 commits, exynos9820-common audio HAL,
  vendor/lineage common.mk/version.mk/clean_headers. Keys: releasekey
  fingerprint 12:1C:87:...:AA verified. Ready for owner go (Step 2).

- 2026-12-02 (21:15 UTC) — OVERNIGHT BUILD PLAN: owner chose "wait in this
  session until 03:00 UTC, then fire build" (worst case = no-op). Fallback
  guard at /srv/android/nopenix-overnight-guard.sh (cron 03:05 UTC Dec 3):
  if build lock free -> detached `nopenix-build.sh --variant both` to
  /srv/android/logs/nopenix-build-overnight.log; if lock held -> no-op.
  Build expected to finish ~07:00-09:00 UTC. Steps 4-9 follow in the morning.

- 2026-12-03 (08:05 UTC) — PIPELINE REFACTOR BUGS FOUND+FIXED (2x nounset aborts).
  (1) nopenix-build.sh: `$SIGNED`/`$OTA` were `local` inside the sign
  subshell; post-sign stages (magisk/rooted/staging) referenced them
  unbound under `set -u` -> abort at "magisk zip start" AFTER sign+OTA+channel
  check all succeeded (dev artifacts in out/ were complete). Fixed: subshell
  assigns globals + post-sign block re-derives SIGNED/OTA/REC. (2)
  make-magisk-zip.sh: `$HUB_DIR` used at line 77 but NEVER defined (the
  make-rooted-ota.sh port didn't carry the def) -> abort after boot patch.
  ALSO latent since 2026-11-01: helper magisk-patch-boot.sh expects
  boot.img in WORK ROOT; make-magisk-zip.sh extracted to IMAGES/ and passed
  $WORK -> "no boot.img" (rooted-ota does `cp tf/IMAGES/boot.img boot.img`;
  magisk-zip didn't). All three fixed; magisk zip isolated-tested OK
  (19.5MB, sha 971eab48...). LESSON: scripts/*.sh share one strict-mode
  surface — test each stage standalone before a full pipeline run.

- 2026-12-03 (~08:35 UTC) — THIRD SCRIPT BUG (magisk-zip OUTDIR order).
  make-magisk-zip.sh did `mkdir -p "$OUTDIR"` AFTER signapk wrote into
  OUTDIR (line 144 vs 139) -> ENOENT when pipeline passed non-existent
  staging-magisk-work. Moved mkdir before ZIPOUT. Note: isolated tests MUST
  reproduce pipeline conditions (no pre-created outdir) or they lie.
  Also pre-flighted make-rooted-ota.sh (15-20 min, works; needs ABSOLUTE TF
  path — it cd's into $WORK). All post-sign stages now isolated-tested.
  Dev rooted OTA (test): Nopenix-dev-13.0-20261203-d2s-ROOTED.zip sha
  19688d88... (1.53GB). Earlier finding: make-magisk-zip HUB_DIR + boot.img
  staging bugs (same batch). Full --sign-only pipeline resumed 08:32.

- 2026-12-03 (~13:20 UTC) — NOV 2026 ASB FULL APPLICABILITY vs d2s build.
  Userspace (216-CVE bulletin: Framework RCE CVE-2026-58868 9.8-class,
  System RCEs, ~70 Framework EoP/ID/DoS): ALL PATCHED by this build
  (SPL 2026-11-01). Kernel tier (-05, unpatched — no upstream backport):
  BT CVE-2026-89774 (8.8) + CVE-2026-53256 (8.0) APPLICABLE (BCM43XX,
  BT=y, AV:A proximity-bounded); HID CVE-2026-80604 (8.8) low (paired
  device needed); FUSE CVE-2026-58829 + dmabuf -58825/26/27/28 + f2fs
  CVE-2025-38627/CVE-2026-46242 + binder CVE-2026-23184 + networking
  CVE-2026-43284 APPLICABLE (all compiled in). pKVM (59044/45/48,
  58824/44/47, 59042/43/46/47) N/A on 4.14. NFC CVE-2026-64011 N/A
  (no NFC HW, CONFIG_NFC off). TLS CVE-2026-23240/31533 N/A (CONFIG_TLS
  off). Mali CVE-2026-9040/11891 APPLICABLE (BIFROST R32P1=y — Mali-G76
  in Exynos 9825). MTK modem/vendor, Unisoc, Qualcomm, PowerVR: ALL N/A
  (Exynos SoC). Mitigations on: PAN, KASLR, seccomp, userspace BPF gate.
  Verdict: userspace fully covered; kernel gap = BT + Mali + a few
  compiled-in subsystems, proximity/paired-device bounded. Backport
  follow-up scoped later; does not block 13.1.
