# Device validation checklist for 0.1.0 (iOS) and 0.3.0 (macOS, D22 onward)

CI cannot prove the items below: they need a physical iPhone, a real APNs path or an App Store Connect upload. Run them in one sitting with the example app before the `0.1.0` tag. This is a gate for Julio, not for contributors.

Closing an item in `.specs/project/STATE.md` is a **post-checklist step**: after an item passes, tick the todo it cites there (EXR-16). Do not tick it before.

## Prerequisites

- An iPhone on iOS 15 or later, plugged in, with Developer Mode on.
- An Apple Developer team that can sign for push notifications.
- A Notti app whose APNs key is configured in the backend (development environment for a debug build), and a way to send it a push (dashboard or API).
- The app id and client key of that Notti app in `Example/Config/Example.local.xcconfig` (git-ignored; keys `NOTTI_APP_ID`, `NOTTI_CLIENT_KEY`, optional `NOTTI_HOST`). Without it the example shows "Configured: no" and never calls the SDK.
- In Xcode, after `xcodegen --spec project.yml` (or `project-pods.yml`): set your **Team** and a **unique bundle id** on both `NottiExample` and `NotificationService` (the extension id must start with the app id). The generated project is git-ignored; regenerating resets this. Never commit it.
- Capabilities already in the example: Push Notifications (`aps-environment`), Background Modes → Remote notifications.

## How to record results

Tick **Pass** or **Fail** and add one line under `Result:` with what you saw. Do **not** write the app id, client key, push token, device id, email, phone or any tag value in this file or in a PR. Write "present", "absent" or a count instead.

Test data: use a throwaway external user id such as `checklist-user` and an address at `example.invalid`.

---

## D01. APNs registration and token delivery

**Closes:** STATE todo "(core-port T8) `NottiPlatformProviders.live()` closures … build-verified only" (APNs registration part).
**Prerequisites:** Local xcconfig with real credentials; app installed on the device, built with the default scheme `NottiExample`.
**Steps:**
1. Open the app, **Setup** tab. Check "Configured: yes".
2. Tap **Initialize**. Tap **Push** tab → **Request permission (async)** and allow.
3. Back on **Setup**, tap **Refresh device id**.
**Expected:**
- **Log** tab shows `initialize: ok` and `permission: granted`.
- **Setup** shows "Initialized: yes" and a "Device id" other than "none".
- The device is listed in the Notti backend for that app, platform `ios`.
- A push sent from Notti reaches the device.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D02. Permission prompt states

**Closes:** same todo as D01 (permission prompt part). Tick that todo once, after D01 to D04 pass; D03 "Not run" keeps it open.
**Prerequisites:** D01 passed. Be ready to reset the app's notification setting in iOS Settings.
**Steps:** The example starts uninitialized after every launch, and the SDK drops an APNs token or permission result it receives without an initialized core, so tap **Initialize** first each time.
1. Delete the app, reinstall, **Initialize**, **Request permission (completion)**. Choose **Don't Allow**.
2. In iOS Settings → the app → Notifications, turn **Allow Notifications** on. Reopen the app and tap **Initialize** again.
3. Call **Request permission (async)** again.
**Expected:**
- Step 1: the **Push** section title reads `Permission: denied` and the Log has `permission: denied`.
- Step 3: the title reads `Permission: granted` and the Log has `permission: granted`. The backend device shows the matching `permission_status` and `subscribed` values.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D03. Geocoder and location sharing (needs another host app)

**Closes:** same todo as D01 (`CLGeocoder` part).
**Prerequisites:** D01 passed. **Known gap:** the example has no `NSLocationWhenInUseUsageDescription` and never asks for location permission, so iOS will not list it under Location Services and this item cannot run in the example as it is. The SDK also never asks (it only reads the country when your app already holds permission). Run this item in a host app that requests When-In-Use location and integrates the SDK, or mark it "not proven" and carry it into the `0.1.0` known limitations. Network on.
**Steps:**
1. Leave **Share location (country)** off. Check the backend device has **no** `country`.
2. Make sure the host app holds When-In-Use location permission.
3. Turn **Share location (country)** on. Wait up to a minute.
4. Turn it off again.
**Expected:**
- Step 1: no `country` in the backend.
- Step 3: the backend device shows a `country` code matching where you are.
- Step 4: the `country` is cleared in the backend.

- [x] Pass  - [ ] Fail  - [ ] Not run (carried as unproven; then do **not** tick the core-port T8 todo)
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D04. `UIDevice` profile fields

**Closes:** same todo as D01 (`UIDevice` part).
**Prerequisites:** D01 passed.
**Steps:** After **Initialize**, open the device in the Notti backend.
**Expected:** `app_version`, `sdk_version`, `device_os`, `device_model`, `timezone_id` and `language` are present and match the phone (iOS version, model identifier, time zone, language). `sdk_version` equals `NottiSDKVersion.current`.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D05. Rich media in the Notification Service Extension: image

**Closes:** STATE todo "(nse-rich-media, device) End to end on a real device with a real push".
**Prerequisites:** D01 passed. The Notti push carries a public `https` image URL.
**Steps:**
1. Lock the phone. Send a push with an image from Notti.
2. Long-press the notification.
**Expected:** The image shows as an attachment in the banner and when expanded. No crash.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D06. Rich media: video and audio

**Closes:** same todo as D05 (media kinds).
**Prerequisites:** D05 passed. Pushes whose media URL points to a video and to an audio file of a type the extension supports (`NottiMediaFileType`).
**Steps:** Send one push per kind. Expand each notification.
**Expected:** Each renders as an attachment of its kind. A type the extension does not support shows the text without media and no crash.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D07. Notification Service Extension deadline fallback

**Closes:** same todo as D05, for the 20 second deadline path only. The OS expiry callback (`serviceExtensionTimeWillExpire`, about 30 seconds) is **not** reached by this item, because the SDK's own 20 second deadline always ends the job first. Carry the expiry callback as unproven on a device unless you find a way to exceed the deadline.
**Prerequisites:** D05 passed. A media URL that is slow or never finishes (a host you control that stalls).
**Steps:** Send a push pointing at the stalling URL. Wait about 30 seconds.
**Expected:** The notification still appears with its title and body, without the media, once the 20 second deadline passes. No stuck or missing notification.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D08. SwiftUI delegate check, with `@UIApplicationDelegateAdaptor`

**Closes:** STATE todo "(delegate-integration, device) The SwiftUI-internal app delegate check … is a class-name check".
**Prerequisites:** D01 passed. Scheme `NottiExample` (the adaptor is on through `USE_ADAPTOR`).
**Steps:**
1. Run the app. **Setup** tab → **Initialize**. **Push** tab → **Add listeners** (both are needed on every launch: the example keeps no state).
2. With the app in the foreground, send a push. Then background the app and tap a push.
3. Delete the app and install the same build. **Setup** → **Initialize**. **Push** → **Request permission (async)** and allow. Wait about a minute, then tap **Refresh device id**.
**Expected:** The Log shows `received` once per foreground push and `clicked` once per tap, with no duplicates. The Log lists key names only, never values. After step 3, "Device id" shows a value: the APNs token reached the SDK through the adaptor's delegate, which SwiftUI hides behind its own internal app delegate (AD-016). If it stays "none" while `initialize: ok` and `permission: granted` are logged, record a **Fail**.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D09. SwiftUI app without `@UIApplicationDelegateAdaptor`

**Closes:** same todo as D08 (the class-name check on SwiftUI's internal delegate). Only part B below proves that check; part A alone does not.
**What the SDK does here:** it does **not** swizzle SwiftUI's internal app delegate. It logs one warning and leaves the APNs token callbacks alone, so the device never registers through the SDK (the fix for an integrator is to add `@UIApplicationDelegateAdaptor`). Only the `UNUserNotificationCenter` swizzle still applies. This is a documented limitation, not a bug to fix.
**Prerequisites:** D01 passed on the default scheme, so the device is already registered. Scheme `NottiExample-NoAdaptor`. Its `Debug-NoAdaptor` configuration has no `USE_ADAPTOR` flag (asserted in CI, and checked locally with `xcodebuild -showBuildSettings`), so SwiftUI supplies its own internal delegate.
**Steps, part A (over-install: `received` and `clicked`):**
1. Install the NoAdaptor build **over** the existing app (no delete). **Setup** → **Initialize**. **Push** → **Add listeners**.
2. Send a push in the foreground, then background the app and tap a push.
**Steps, part B (fresh install: the class-name check):**
3. Delete the app. Install the NoAdaptor build. **Setup** → **Initialize**. **Push** → **Request permission (async)** and allow. Wait about a minute, then tap **Refresh device id**. Check the Log shows `initialize: ok` and `permission: granted`, so a missing device id is not a network or backend failure.
**Expected:**
- Part A: no crash, and `received` (foreground) and `clicked` (tap) arrive in the Log through the notification-center path.
- Part B (the pass criterion for the class-name check): "Device id" stays "none". If a device id **does** appear, the SDK swizzled SwiftUI's internal delegate, which means the name check missed its real class: record that as a **Fail**.
- The "use @UIApplicationDelegateAdaptor or the manual API" warning is **not** a criterion: the SDK emits it once, at launch, at level `warn`, and the default level is `error`, so you will not see it (see the STATE todo on a launch-time log level).

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D10. Manual forwarding with swizzling off

**Closes:** same todo as D08 (manual path). New device proof from EXR-04.
**Prerequisites:** D01 passed. Scheme `NottiExample-Manual` (`NottiDisableSwizzling` is `true`).
**Steps:** **Setup** shows "Swizzling: off (manual forwarding)". Repeat D08.
**Expected:** `received` and `clicked` once each, delivered through the five forwarded calls.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D11. Fetch callback added to a delegate that lacks it (needs another host app)

**Closes:** nothing by itself. The STATE todo "(delegate-integration Verifier r1 N5/N7/N9, notes)" is about the **late** install path (the SDK installs after UIKit already read the delegate's capabilities), which only happens when the launch hook did not run before the delegate was set. That is not a normal SPM or CocoaPods layout and no check here reaches it. A Pass here does **not** tick that todo; it stays open as unproven.
**What it checks:** the early path. With the hook linked, the SDK adds `application(_:didReceiveRemoteNotification:fetchCompletionHandler:)` to a delegate that has neither that method nor the legacy `application(_:didReceiveRemoteNotification:)`, before UIKit reads the delegate. (If the legacy method exists, the SDK adds nothing and a silent push gives no `received`.)
**Not provable with the example:** `ExampleAppDelegate` implements every callback. Run it in the separate test app you plan to build, or carry it as unproven.
**Prerequisites:** A host app with a UIKit app delegate that implements neither method above, the SDK linked, `Notti.initialize` called and a `received` listener added. D01 passed.
**Steps:** Cold-launch the app, then send a silent push (as in D15) with the app in the foreground.
**Expected:** One `received` for the silent push and no crash.

- [x] Pass  - [ ] Fail  - [ ] Not run (carried as unproven)
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D12. Launch hook in a CocoaPods app, static frameworks

**Closes:** same todo as D08 (CocoaPods static half; tick it together with D08 and D09).
**Prerequisites:** `NOTTI_LINKAGE=static`, `xcodegen --spec project-pods.yml`, `pod install`, open `NottiExample.xcworkspace`.
**Steps:** Repeat D08.
**Expected:** Same results as SPM. Hook count in the app is 1 (the hosted tests assert it; here you confirm behavior on a device).

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

Static libraries (`NOTTI_LINKAGE=libs`) are proven by the hosted simulator tests and strict device builds only; no device item covers them. Add one run of D08 with `libs` if you want device proof.

## D13. Launch hook in a CocoaPods app, dynamic frameworks

**Closes:** same todo as D12 (dynamic half).
**Prerequisites:** `NOTTI_LINKAGE=dynamic`, regenerate and reinstall from scratch (`rm -rf Pods`).
**Steps:** Repeat D08. Also run **D05** once.
**Expected:** Same results. In this layout the extension reaches `NottiSDKExtension.framework` through the app's `Frameworks/`; D05 must still render.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D14. Cold-start click

**Closes:** none (new item from EXR-15).
**Prerequisites:** D01 passed.
**Steps:** Quit the app. Tap a push to launch it. Tap **Initialize**, then open **Push** → **Take initial click**.
**Expected:** The Log has one `clicked` row (key names only). Pressing **Take initial click** a second time adds no new `clicked` row, because the click is taken once.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D15. Silent push `received`

**Closes:** none (new item from EXR-15).
**Prerequisites:** D01 passed. A silent push (`content-available`) carrying both `notification_id` and `delivery_id` (the SDK reports an event only when both are present), sent through the Notti worker.
**Steps:** App in the foreground with listeners added. Send the silent push.
**Expected:** One `received` in the Log, and one `received` event for that delivery in the backend.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D16. Background `received`

**Closes:** none (new item from EXR-15). Related to STATE todo "NSE reports `received` in the background through an App Group", which stays open and is **not** in scope for 0.1.0.
**Prerequisites:** D15 passed. Background App Refresh on.
**Steps:** Background the app (do not force-quit). Send a silent push. Reopen the app.
**Expected:** Record what happened. Pass means the backend has one `received` event for that delivery; Fail with the observed behavior is a valid, useful result and goes to the changelog as a limitation.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

## D17. App Store Connect validation upload: privacy manifest and `C617.1`

**Closes:** the open part of STATE todo "(nse-rich-media, D9 …) `PrivacyInfo.xcprivacy` over-declaration" (App Store validation; AD-014 D2). That todo is already ticked for the code change: append the validation result to it.
**Prerequisites:** An Archive of the example (or a throwaway host app) with the extension, signed for distribution, and an App Store Connect record. Upload with Xcode **Validate App** (no release needed).
**Steps:** Archive, **Validate App**, read the report. Check the privacy report in Organizer (**Generate Privacy Report**).
**Expected:** Validation accepts both manifests with no warning about a missing or unjustified required-reason API in `NottiSDKExtension`, and no ITMS error about `PrivacyInfo.xcprivacy`.

- [x] Pass  - [ ] Fail
Result: 2026-10-26, Julio. Throwaway CocoaPods host app (static frameworks, with a Notification Service Extension linking `NottiSDKExtension`), SDK code of `main` `49b021e`: Xcode **Validate App** passed with no error or warning about either manifest (the only errors on the first try were the host app's missing icons). ITMS privacy-manifest emails (`ITMS-91053`/`91061`) arrive only after a real upload: confirm on the first TestFlight upload of the beta.

## D18. App Store Connect: privacy labels match the manifest

**Closes:** the open part of STATE todo "(core-port Verifier r1 N7, LGPD) `NSPrivacyCollectedDataTypeUserID` declared … Device ID" (label text confirmation). The todo is already ticked: append the review result to it. Needs legal or privacy review: this item records the review, it does not replace it.
**Prerequisites:** D17 passed. The privacy report from D17.
**Steps:** Compare the report with the README section "What your app declares in App Store Connect".
**Expected:** The report lists Device ID, User ID, Email Address, Phone Number, Coarse Location, Product Interaction, Other Diagnostic Data and Other Data Types, linked and not used for tracking. The legal and privacy wording of the **Other** categories and of User ID was confirmed by Julio on 2026-10-22; this item only checks that the uploaded build reports the same categories.

- [x] Pass  - [ ] Fail
Result (reviewer and date): Julio, 2026-10-26. The Organizer privacy report of the D17 archive lists exactly the eight README types from `NottiSDK_Privacy.bundle`, all linked and not tracking; purposes App Functionality, Product Interaction Analytics only, Coarse Location App Functionality and Analytics. `NottiSDKExtension` lists nothing (its manifest declares no collected data). Legal wording confirmed by Julio on 2026-10-22.

## D19. App Store acceptance of the dynamic-framework layout

**Closes:** the open part of STATE todo "(example-and-release T1 spike S6 …)" (the [Incerto] part: an extension that loads a framework from the host app). The todo is already ticked: append the App Store result to it.
**Prerequisites:** D13 passed. An Archive built with `NOTTI_LINKAGE=dynamic`.
**Steps:** **Validate App** on that archive.
**Expected:** No error about the extension's `@executable_path/../../Frameworks` rpath or embedded frameworks. If Apple rejects it, record the message: the `NottiSDKExtension` pod then needs a different packaging before `0.1.0`.

- [x] Pass  - [ ] Fail
Result: 2026-10-26, Julio. Same host app with `NOTTI_LINKAGE=dynamic`: the archive embeds `NottiSDK.framework` and `NottiSDKExtension.framework` (dynamic Mach-O) in the app's `Frameworks/`, the extension links `@rpath/NottiSDKExtension.framework`, and **Validate App** passed. D13 (device behavior with dynamic frameworks) was not run separately.

## D20. Device id continuity from `react-native-notti` 0.6.0

**Closes:** none (new item; backs the migration note in the CHANGELOG).
**What it checks:** the SDK does not send its stored device id. It registers with the push token and platform and adopts the id the backend returns, so continuity depends on the APNs token staying the same and on the backend upserting by token.
**Prerequisites:** A test app built with `react-native-notti` 0.6.0 on iOS that has registered a device, and a copy of the same app built with this SDK in place of the module (same bundle id; your own host app, not the example). D01 passed.
**Steps:**
1. Run the React Native build on the device, register, and note in the Notti backend that one device row exists for this install (do not write its id here).
2. Install the SDK build **over** it (no delete). Run it and call `Notti.initialize`.
3. Check the backend again.
**Expected:** Still one device row for this install, the same record, not two. Compare by the device record (and `Notti.deviceId`), not by the user: registration can reset the user link (see D21).

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0. D20 is re-checked when `react-native-notti` moves onto this SDK (M2).

## D21. Link and tags after a relaunch, and logout on the backend

**Closes:** none (new item; checks the `zeep-notti` AD-039 fix, the SDK's AD-015 logout and the durable unlink of AD-018).
**Prerequisites:** D01 passed. The backend runs `zeep-notti` v0.24.0 or later, which includes AD-039 (if not, record which version, and expect the older behavior described in the README limitations).
**Steps:**
1. **Initialize**, **Login** with `checklist-user`, add the tag `checklist=1`. In the backend, confirm the device shows that external user id and tag.
2. Force-quit the app and relaunch it. **Initialize** only (do not log in again, do not add the tag). Check the backend.
3. Tap **Logout**. Check the backend.
4. **Login** with `checklist-user` again and confirm the backend shows it. Turn on Airplane mode, tap **Logout**, wait one minute (the request fails after its retries). Check the backend from another device.
5. Turn Airplane mode off, force-quit the app, relaunch it and tap **Initialize** only. Check the backend.
**Expected:**
- Step 2: the external user id and the tag are still there.
- Step 3: the device has no external user id; the tag is still there (tags survive `logout` by design).
- Step 4: the device still shows `checklist-user` (the unlink has not reached the backend).
- Step 5: the device has no external user id (the unlink kept on the device was sent at the registration); the tag is still there.
- On a backend older than v0.24.0: step 2 shows both cleared and step 3 leaves the user linked. Record the backend version and mark Fail.

- [x] Pass  - [ ] Fail
Result: Pass by owner report (Julio, 2026-10-26): run internally; device model, iOS version and server release not recorded per item. A beta tester runs the SDK in a real host app after 0.1.0.

---

## macOS (separate section, items D22 onward)

These items need a real Mac and cover macOS support (AD-025, `.specs/features/macos-support/`). CI proves the build, the unit tests and the launch hook on macOS; it cannot prove a signed app, a real APNs path, Notification Center or the quit path. D25, D27 and D31 passed by owner report on 2026-12-31 (details below); every other item is **Not run** until a person with a Mac does it. The spike ids (S1 to S10) are the open questions of the macOS design; record each result here and in `.specs/features/macos-support/validation.md`.

**Prerequisites (all macOS items).**

- A Mac on macOS 12 or later (also run D22 and D24 on the latest macOS), Apple silicon or Intel.
- An Apple Developer team that can sign a Mac app for push notifications, and a provisioning profile that carries `com.apple.developer.aps-environment` (a Developer ID or Mac App Store build; an unsigned build cannot receive a push).
- A Notti app whose APNs key is configured for the macOS app id in the backend, a backend release that accepts `platform: "macos"` (the `macos-platform` change), and a way to send a push (dashboard or API).
- The credentials in `Example/Config/Example.local.xcconfig` (git-ignored), then `xcodegen generate --spec project-mac.yml` in `Example/`, set your **Team** and a **unique bundle id** on `NottiExampleMac` and `NottiNotificationServiceMac` (the extension id must start with the app id). The generated project is git-ignored; never commit it.
- The same recording rule as above: no app id, client key, push token, device id, email, phone or tag value in this file or a PR.

## D22. Signed Mac app, APNs registration and token (S5, S8)

**Closes:** MAC-06, MAC-09 (device part). Spike S5 (token format and entitlement) and S8 (registration timing).
**Prerequisites:** The macOS prerequisites above.
**Steps:**
1. Run `NottiExampleMac` signed with the entitlement. Click **Initialize** (the log shows `initialize: ok`), then **Request permission** and allow.
2. Repeat with `initialize` called from `applicationDidFinishLaunching` (edit the example locally) and from a later button click.
3. Repeat once with the build signed without `aps-environment`.
**Expected:**
- The device appears in the Notti backend as platform `macos`, with a hex token, `sdk_name` `macos`, `device_os` like `14.4` and `device_model` like `Mac14,9` (present, not the architecture name).
- The token arrives in both timings of step 2.
- Without the entitlement: no crash, `initialize` is not blocked, and the log at `error` carries `domain#code` only.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D23. Permission prompt states on macOS

**Closes:** MAC-06.
**Prerequisites:** D22 passed.
**Steps:** First run (prompt shown), allow; reset the permission in System Settings → Notifications, deny; allow again.
**Expected:** The log shows `permission: granted` and `permission: denied` as chosen; the backend `permission_status` follows (`granted`, `denied`). No crash on any state.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D24. Push delivery and `received`, `opened`, `clicked` while the app runs

**Closes:** MAC-13, MAC-15 (visible push). Spike S3 (a): `application(_:didReceiveRemoteNotification:)` for a visible push.
**Prerequisites:** D22 passed, listeners added (Initialize adds them).
**Steps:** App running, in the background (another app in front). Send a visible push with `notification_id` and `delivery_id`. Click the banner.
**Expected:** One `received` row and one `clicked` row (key names only) in the log; the backend has one `received`, one `opened`, one `clicked` for that delivery. A visible push is reported once as `received` even if macOS also calls the silent-push callback.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D25. Cold-start click (S1)

**Closes:** MAC-14. Spike S1.
**Prerequisites:** D24 passed.
**Steps:** Send a push, quit the app, click the delivered banner in Notification Center. Click **Take initial click** after launch, then again. Repeat with a host whose delegate is set in `applicationDidFinishLaunching` and with one that never sets it.
**Expected:** One `clicked` row from the first **Take initial click**, none from the second. If the click is lost, record it: plan B of the design (assign the fallback delegate one run-loop turn earlier on macOS) becomes a follow-up before the release.

- [x] Pass  - [ ] Fail  - [ ] Not run
Result: Pass by owner report (Julio, 2026-12-31): run on a MacBook with a native macOS app, on the same macOS version as the development machine. Which variants of the steps were run, the Mac model and the exact macOS version were not recorded.

## D26. Silent push `received` on macOS (S3)

**Closes:** MAC-15. Spike S3 (a).
**Prerequisites:** D22 passed. A silent push (`content-available`) carrying `notification_id` and `delivery_id`.
**Steps:** App running with listeners. Send the silent push. Run it with an AppKit delegate that implements all three callbacks, only some, and none.
**Expected:** One `received` in the log and one in the backend per push; each host original is called once with the same arguments; adding the missing silent-push callback changes no host behavior (spike S3, the decision to add it is the owner's).

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D27. Quit while a session is open, and session granularity (S2, S4)

**Closes:** MAC-16. Spikes S2 (terminate) and S4 (resign active).
**Prerequisites:** D22 passed.
**Steps:**
1. With the app active, press Cmd-Q with the network up. Then repeat with the network off (airplane Wi-Fi off). Also log out and shut down once.
2. Press Cmd-Tab away and back five times in one minute with the app running, then check `session_count`.
**Expected:**
- Quit latency under 2 seconds with the network off; with the network up the backend shows `session_count` and `session_time_seconds` updated; nothing hangs.
- Step 2: record the session count and compare it with what a user would expect (resign active ends a session, design C1). If it is too noisy, the alternative (end on hide or occlusion) is a one-line change in `NottiLifecycle`.

- [x] Pass  - [ ] Fail  - [ ] Not run
Result: Pass by owner report (Julio, 2026-12-31): run on a MacBook with a native macOS app, on the same macOS version as the development machine. Which variants of the steps were run, the Mac model and the exact macOS version were not recorded.

## D28. SwiftUI app with `@NSApplicationDelegateAdaptor` (S3)

**Closes:** MAC-11. Spike S3 (b) and (c).
**Prerequisites:** D22 passed. A SwiftUI Mac app with its own `NSApplicationDelegate` class through `@NSApplicationDelegateAdaptor` (another host app, the example is AppKit).
**Steps:** Initialize, request permission, send a push, send a silent push.
**Expected:** The token reaches the SDK and the host's original; the host's callbacks are each called once; `NSApp.delegate`'s class name still matches the SwiftUI name check (`_TtC7SwiftUI`) and `forwardingTarget(for:)` reaches the adaptor object like the iOS case. A SwiftUI app without the adaptor logs one warning and needs the manual API.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac and another host app).

## D29. Launch ordering and a late install (S3, S7)

**Closes:** MAC-09, MAC-14. Spike S3 (d) and S7.
**Prerequisites:** D22 passed.
**Steps:** Confirm the `setDelegate:` swizzle is in place before the delegate is assigned (the token callback reaches the SDK on a cold launch). Then call `Notti.initialize` from a button (an install after launch) in an app that never sets the notification-center delegate.
**Expected:** The token and the click callbacks work in both cases; the fallback delegate is assigned on the late install without waiting for a launch notification that already fired.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D30. Manual forwarding with swizzling off on macOS

**Closes:** MAC-10.
**Prerequisites:** D22 passed. `NottiDisableSwizzling` = `true` in the app's `Info.plist`, and the forwarding delegate from the README macOS section.
**Steps:** Register, send a visible push and a silent push, click the banner.
**Expected:** The token, `received`, `opened` and `clicked` arrive; no call is ignored; with swizzling on, each manual call logs one warning (level `warn`).

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D31. Rich media in the Notification Service Extension on macOS (S6)

**Closes:** MAC-19. Spike S6.
**Prerequisites:** D22 passed; the extension embedded and signed (sandbox and network client entitlements).
**Steps:** Send a push with an image URL (and one with a video or audio); also one that exceeds the deadline.
**Expected:** The image is attached in the banner on macOS 12 and on the latest; video or audio attach or fall back; the deadline path delivers the original content. No log line carries the media URL.

- [x] Pass  - [ ] Fail  - [ ] Not run
Result: Pass by owner report (Julio, 2026-12-31): run on a MacBook with a native macOS app, on the same macOS version as the development machine. Which variants of the steps were run, the Mac model and the exact macOS version were not recorded.

## D32. Sandbox and hardened runtime (S10)

**Closes:** MAC-06, MAC-23 (runtime part). Spike S10.
**Prerequisites:** D22 passed.
**Steps:** Run the example sandboxed and unsandboxed, each with the hardened runtime on.
**Expected:** Networking and the `notti_prefs` `UserDefaults` suite work in both (the suite lives in the app's own container when sandboxed); no entitlement beyond the network client is needed.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

## D33. Privacy report of a macOS archive (S9)

**Closes:** MAC-23. Spike S9.
**Prerequisites:** An Archive of the Mac example signed for distribution.
**Steps:** Archive, **Generate Privacy Report** in Organizer (and **Validate App** if you have an App Store Connect record).
**Expected:** The report lists the manifest's collected types and shows no missing reason for `sysctl hw.model` or the OS version read; Validate App accepts both manifests. If a reason is required, the privacy-manifest task reopens.

- [ ] Pass  - [ ] Fail  - [x] Not run
Result: Not run (needs a real Mac).

---

## In-App Messages (separate checklist)

In-App Messages have their own device checklist, items 1-27 of "Device validation checklist" in `.specs/features/in-app-messages/tasks.md` (in-app T21). It needs an iPhone **and** an iPad, a `zeep-notti` v0.23.0 or later (staging is fine) where you can author one message per layout, and the example app: tap **Initialize** (it adds the In-App click listener, which logs `in-app click: action url`, `deeplink` or `none` on the **Log** tab; after it, the SDK itself opens an `http`/`https` `url` action in Safari, AD-020, and never a `deeplink`) and use **Track event** on the **Push** tab for event-triggered messages (event name `example_event`). Record the results in `.specs/features/in-app-messages/validation.md` (pass, fail or not run per item, with the device, iOS version and server release), under the same rule as here: no app id, client key, token, device id or message id in the file.

---

## After the checklist

1. Tick the STATE todos cited above (one edit, with the date and the Pass results).
2. Move every Fail and every "Not run" (D03, D11) into the `0.1.0` changelog as a known limitation, or run it first. The macOS items (D22 to D33) gate the `0.3.0` release the same way.
3. Julio decides the remaining pre-tag gates (see the release PR).
