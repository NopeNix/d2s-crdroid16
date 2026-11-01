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

## Scope note

This file is **not** referenced by the release pipeline and Nopenix builds do
not bundle GApps. If a future maintainer decides to ship GApps in the image
itself, delete this doc and update `docs/ota.md` accordingly.
