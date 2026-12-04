# Google Apps (MindTheGapps) on Nopenix — unofficial companion doc

> **Status:** NOT part of the official Nopenix release. crDroid upstream ships
> a GApps-free Lineage-style ROM; everything on this page is a manual,
> owner-initiated add-on. Maintained as a courtesy for users and agents working
> on this device. Last verified: 2026-11-01 (d2s prod build 13.0-20261031).

## TL;DR

- **Never install GMS/Play as user apps (APK sideload, "GMS installer", Aurora
  workarounds, etc.)** on this ROM — they will crash-loop forever. GMS *must*
  live in the priv-app partitions with its permission whitelists.
- Install via **recovery sideload of the matching MindTheGapps zip** (see below).
- **Every Nopenix OTA (Updater or sideload) REWRITES /product and /system_ext
  and therefore WIPES GApps.** After each OTA you must re-sideload the same
  MindTheGapps zip before Play/GMS work again. Budget ~5 minutes after every
  update.
- MindTheGapps zip used (current known-good): `MindTheGapps-16.0.0-arm64-20261023_034858.zip`
  from `github.com/MindTheGapps/16.0.0-arm64/releases`. Host copy lives in
  `/srv/android/`.

## The failure mode we hit (why this doc exists)

On 2026-11-01 the device ended up with `com.google.android.gms` (GMS) and
`com.android.vending` (Play Store) installed as **ordinary user apps in
`/data/app`** — flags `0x0`, no `SYSTEM`/`PRIVILEGED`, not in any priv-app
partition. Both crash-looped the moment anything privileged was touched:

```
E AndroidRuntime: java.lang.SecurityException: Missing permission to control media.
E AndroidRuntime:   at android.media.session.ISessionManager$Stub$Proxy.addSessionsListener
E AndroidRuntime:   ... (416 occurrences in ~20 min)
E AndroidRuntime: java.lang.SecurityException: Permission Denial: getCurrentUser()
E AndroidRuntime:   ... requires android.permission.INTERACT_ACROSS_USERS
E AndroidRuntime: java.lang.SecurityException: You either need MANAGE_USERS or
E AndroidRuntime:   CREATE_USERS permission to: query users   (Play Store, on app create)
```

650 fatal exceptions in 20 minutes; Play Store died within 0.5 s of every launch.

**Root cause (two layers):**

1. **Structural:** `INTERACT_ACROSS_USERS`, `MEDIA_CONTENT_CONTROL`, `MANAGE_USERS`,
   `REAL_GET_TASKS`, `WRITE_SECURE_SETTINGS`, … are `signature|privileged`
   permissions. The framework **only grants them to apps in a priv-app partition
   AND listed in a matching `privapp-permissions-*.xml` whitelist**. A /data app
   can *never* get them — no uninstall/reinstall/grant dance can fix it.
2. **Why it looked installed:** someone previously ran what *looked* like a
   GApps sideload (the owner believed MindTheGapps was installed). Recovery logs
   (`/cache/recovery/last_log*`) proved the only sideload ever executed was the
   Nopenix OTA. No GMS files existed in any priv-app partition and **no GMS
   privapp-permissions whitelist existed anywhere on the device**. The /data
   copies came from an APK-install path (installer app / restore), not from a
   flash.

**Diagnostic one-liners that identified it:**

```bash
# Where do the packages actually live? /data/app = WRONG; /product|/system_ext|/system priv-app = right
adb shell pm path com.google.android.gms | head -1
adb shell pm path com.android.vending | head -1

# Any GMS whitelist present at all? (empty = GApps were never flashed)
adb shell "grep -rl 'com.google.android.gms' /system/etc/permissions/ \
  /system_ext/etc/permissions/ /product/etc/permissions/ /vendor/etc/permissions/ 2>/dev/null"

# Priv-app contents (must show GmsCore / Phonesky after a good flash)
adb shell "ls /product/priv-app/ /system_ext/priv-app/"

# Crash buffer signature
adb shell logcat -d -b crash | grep -c SecurityException
```

## Recovery from the broken state (what we did, 2026-11-01)

Order matters — clean first, then flash:

1. **Uninstall all /data user copies** (all returned `Success`):
   ```bash
   for p in com.google.android.gms com.android.vending com.google.android.gsf \
            com.google.android.googlequicksearchbox com.google.android.partnersetup \
            com.google.android.apps.restore \
            com.google.android.pixel.setupwizard.overlay.expressive_gms \
            com.google.android.marvin.talkback \
            com.google.android.projection.gearhead \
            com.google.android.tts com.google.android.apps.wellbeing; do
     adb shell pm uninstall --user 0 $p
   done
   ```
   (`pm uninstall --user 0` on a real system app only removes the staged update;
   on these /data copies it removed them cleanly. `com.google.android.gsf`
   returned Success too.)
2. **Empty the Magisk denylist** — Play was denylisted (`com.android.vending`
   including `isolated:`/namespace entries), which breaks Play even after a
   correct flash:
   ```bash
   adb shell su -c 'magisk --denylist ls'        # see what's there
   adb shell su -c 'magisk --denylist rm <ns> <pkg>'   # repeat until ls is empty
   ```
   Gotcha: namespace entries show as `isolated|com.android.vending:` with a
   **trailing colon** — remove them with the exact `ns pkg:` syntax (quote it).
3. **Sideload MindTheGapps** (procedure below).
4. **Verify** (checklist at the bottom).

## Install / re-install procedure (after every OTA)

1. Get the zip: **MindTheGapps for Android 16.0, arm64**, matching your ROM
   generation. Known-good for the current builds:
   `MindTheGapps-16.0.0-arm64-20261023_034858.zip`
   (release page: `github.com/MindTheGapps/16.0.0-arm64/releases`; host copy in
   `/srv/android/`).
2. `adb reboot recovery`
3. Accept the USB-debugging RSA prompt if the phone asks (adb in recovery shows
   `unauthorized` until accepted — this is normal on this device).
4. In recovery: **Apply update → Apply from ADB**, then on the host:
   `adb sideload MindTheGapps-16.0.0-arm64-<build>.zip`
5. Expect `Total xfer: 1.00x` and a clean completion screen.
6. Reboot to system **from the recovery menu** (`adb reboot` from recovery loops
   back into recovery on this device — known quirk, see handover-14 §5).
7. First boot after a GApps flash runs dex-optimization — give it a few minutes
   before testing Play.

Note: one earlier attempt errored in recovery (`cp: … Too many symbolic links`)
but the **same zip with the same procedure succeeded on retry** — treat that
error as transient/retryable, not fatal.

## Post-flash verification checklist

```bash
# 1. All GApps in priv-app (GmsCore + Phonesky are the critical two)
adb shell "ls /product/priv-app/ | grep -iE 'gms|phonesky'"
adb shell "ls /system_ext/priv-app/ | grep -iE 'gms|googleservices'"

# 2. Whitelists present
adb shell "ls /product/etc/permissions/ | grep -iE 'mtg|google'"

# 3. Package flags: expect SYSTEM + UPDATED_SYSTEM_APP (this is CORRECT:
#    base in priv-app, any later Play self-update stages into /data on top;
#    do not confuse with the broken /data-only state — that one had NO
#    priv-app base at all)
adb shell "dumpsys package com.google.android.gms | grep pkgFlags"
adb shell "dumpsys package com.android.vending | grep pkgFlags"

# 4. Play launches and STAYS alive (broken state: died in ~0.5 s)
adb shell am start -n com.android.vending/com.google.android.finsky.activities.MainActivity
sleep 20 && adb shell pidof com.android.vending   # must print a PID

# 5. Crash buffer quiet
adb shell "logcat -d -b crash -t 200 | grep -c FATAL"   # expect 0
```

Verified result after the 2026-11-01 fix: all checks green, `gms.persistent`
stable, 0 crash entries.

## What GApps get you — and what you still don't get

- **You get:** Play Store, Play services (GMS), Google account sign-in, Play
  app updates, Google services integration.
- **You still do NOT get:** Google Play Integrity / device attestation. The
  unlocked bootloader + our own signing keys make it unpassable (see
  `docs/daily-driver.md` "Known limits"). Banking apps that *enforce* integrity
  may still refuse — that is a ROM-level limit, not a GApps problem.
- **Magisk denylist caution:** denylisting `com.android.vending` breaks Play
  itself. If you need Play to see a clean environment, re-evaluate whether the
  entry is really needed before re-adding it.

## Case study: PayPal on Nopenix (2026-11-01, fully diagnosed)

PayPal is the strictest app tested on this ROM so far — its anti-tamper
("RASP" / `com.paypal.oslo.core.startup.AppVerifier`) combines an on-device
check with server-side version gating. What we learned, version by version
(all sideloaded from APKMirror `.apkm` bundles, base + arm64 + en + xxxhdpi
splits via `pm install-create`/`install-write`/`install-commit`):

| PayPal version | Client-side | Server-side |
|---|---|---|
| 10.19.0 | ❌ Crash-loop at startup: `NullPointerException at com.paypal.oslo.core.startup.AppVerifier.run` | never reached |
| 9.2.0 | ✅ Runs, real login form | ❌ "this beta is not available for your account yet" (server gate) |
| 8.107.0 + Zygisk ON | ✅ Runs | ❌ "Something went wrong… try your browser" (`AppTerminationActivity`) |
| **8.107.0 + Zygisk OFF, PayPal on denylist** | ✅ Runs | ✅ **WORKS — login + app functional** |

**Why 10.x crashes locally (proven via logcat + static analysis):** 10.x
requests a **StrongBox-backed** key pair (`setIsStrongBoxBacked(true)`).
The Exynos 9825 has only the old `android.hardware.keymaster@4.0` TEE — no
StrongBox secure element (`pm list features` shows no
`android.hardware.strongbox`). keystore2 answers
`Error::Km(r#HARDWARE_TYPE_UNAVAILABLE)` (keystore code -68), the app gets
`StrongBoxUnavailableException`, and its obfuscated verifier NPEs instead of
falling back. This is a **hardware generation limit**, not a ROM bug — no
ROM fix exists. Old crDroid 12.9 only "worked" because upstream bundled
TrickyStore + Play Integrity Fix (see `docs/history.md`), which faked the
keystore layer.

**Why 8.107 with Zygisk ON failed but Zygisk OFF works (the important one):**

- With **Zygisk enabled**, Magisk's denylist *injects Zygisk hooks into the
  denylisted app's process* to hide root. That injection is exactly what
  PayPal's anti-tamper detects (in-process hooks/injected libs) → server
  rejects the app.
- With **Zygisk disabled**, Magisk injects nothing into app processes.
  PayPal's process is pristine → anti-tamper passes → server accepts.
- Keeping the denylist entry is harmless in this mode (no in-process hook
  anymore) and keeps whatever unmounting behavior remains.

⚠️ **Trade-off:** disabling Zygisk also disables all Zygisk-dependent hiding
(Shamiko, denylist enforcement) for *other* apps — e.g. banking apps on the
denylist lose their Zygisk-based hiding. Verify those apps still work after
switching. And 10.x would still crash even with Zygisk off (the StrongBox
requirement is separate), so the working setup is 8.107/9.2-era PayPal only.

**Server-side gates are real:** the "beta not available" string does not
exist in any PayPal APK — it is a server feature-flag. PayPal has been
A/B-gating old versions since ~2026-09-26 (documented even on certified
Play devices). Version 8.107.0 is the community-verified last stable that
still passes both checks; 9.2.0 runs but is server-gated per account.

**Operational notes:**
- Sideloaded PayPal installs with `installerPackageName=null` → Play will
  not auto-update it. Do NOT "update" it via Play or a newer APK: 10.x
  crash-loops on this hardware. If it ever gets updated, re-sideload 8.107.0.
- The only known path to 10.x on this hardware is the LSPosed/Vector module
  **oslokrok** (no-ops `AppVerifier.run()`; supports 10.14–10.19) — but it
  requires Zygisk, which re-introduces the injection PayPal detects, so it
  conflicts with the working 8.107 setup above.
- Do NOT use frida on this device for probing: frida-server spawn/attach
  repeatedly **rebooted the phone** (agent-injection timeouts on the d2s
  zygote, 2026-11-01). Static analysis on the host is the safe method.
- Aurora Store (F-Droid) is installed as a fallback source for Play-gated
  apps; it fetched 10.19.0 from Play's own CDN when mirrors were blocked.

## Case study: GMS location broken after GApps flash (2026-11-13, fixed)

**Symptom:** Traccar (`org.traccar.client`) and UrbanSportsClub
(`com.urbansportsclub`) could not get a GPS fix. Worked fine before.

**Diagnosis chain (all read-only):**
- Platform GNSS was healthy the whole time: `dumpsys location` KPI showed
  8631 fixes / 8 days, TTFF ~21 s, CN0 ~37.5, GPS+BeiDou+Galileo+L5
  (BCM4775). Waze, which requests the platform `gps` provider *directly*,
  kept working — this alone ruled out hardware/HAL/driver.
- Both broken apps (and `com.xiaomi.wearable`, which also silently suffered:
  11 h47 m active fused requests → 0 locations) route through **GMS
  FusedLocationProviderClient**. Their requests appear in `dumpsys location`
  as `gms[fused_location_provider]` with the app in the WorkSource, and the
  event log showed the classic churn loop: register → deregister →
  re-register every few seconds, then `ProviderRequest[OFF]`.
- The network provider showed `enabled=false allowed=false` with
  `identity=10255/com.google.android.gms[network_location_provider]`.
- Root cause: **`com.google.android.gms` itself had NO location runtime
  permissions** — `ACCESS_FINE/COARSE/BACKGROUND_LOCATION` all
  `granted=false` with no `USER_SET` flag (never granted, never prompted
  after the 2026-11-01 MindTheGapps sideload), and uid appops
  `COARSE/FINE_LOCATION=ignore`. Without them GMS cannot run NLP and its
  FLP fails on every request.

**Gotchas:**
- The Settings permission page for Google Play services shows "Google Play
  Services is your location service" and bounces you to Location settings —
  a UI dead end; the grant never gets applied that way on this ROM.
- `pm grant` + force-stop of GMS is enough; **no reboot, no wipe needed**.
  GMS respawns itself within ~10 s of force-stop.

**Fix (owner-approved, applied 2026-11-13):**
```bash
adb shell pm grant com.google.android.gms android.permission.ACCESS_FINE_LOCATION
adb shell pm grant com.google.android.gms android.permission.ACCESS_COARSE_LOCATION
adb shell pm grant com.google.android.gms android.permission.ACCESS_BACKGROUND_LOCATION
adb shell am force-stop com.google.android.gms   # GMS auto-respawns; makes it re-read perms
```
**Verified via `dumpsys location` event log:** `gps provider received
location` → `delivered to gms[fused_location_provider]` with
`WorkSource{org.traccar.client}`; fused provider got a fresh fix and
Traccar's `MONITOR_HIGH_POWER_LOCATION` appop started counting. Churn loop
gone.

**Post-flash maintenance rule (add to any future GApps flash checklist):**
After sideloading MindTheGapps (or any GMS refresh), grant GMS its location
permissions as a routine step — its consent prompt does not reliably appear
on this build, and every FLP-based app (which is almost everything) breaks
silently until it is granted.

## Scope note

This file is **not** referenced by the release pipeline and Nopenix builds do
not bundle GApps. If a future maintainer decides to ship GApps in the image
itself, delete this doc and update `docs/ota.md` accordingly.
