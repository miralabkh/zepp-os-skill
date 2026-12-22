# Build and publish

Two distribution channels, and they are not the same:

- **Developer Mode (`zeus preview`)**: scan a QR from the Zepp app. No review, no listing. Every tester must enable Developer Mode and scan a fresh QR. Use it for hardware testing, not for users.
- **App Marketplace**: public listing through the Zepp developer console. Review required. This is the only path that reaches normal Amazfit users.

## Console and package

1. Sign in at https://console.zepp.com (register at https://user.zepp.com).
2. Create the app in the console and copy the assigned `appId`.
3. Set `app.appId` in `app.json` to the console `appId`, and set `app.vender` to the developer name. Scaffold values such as `20001` and `zepp` are placeholders and are not publishable.
4. The developer nickname shown in the store comes from Account Center, Account Information, Nickname. A nickname change appears only after a later review passes.
5. `zeus build` produces the ZAB package in `dist/`. The `appId` in the package must match the console app.
6. `version.code` must increase for every release. The console auto-detects the supported devices and version from the uploaded package.
7. The app name must not be used by another app you developed.

Build notes:

- `zeus build` embeds intermediate products (`.ip-package`) in the `.zab`, which can make it about 9 MB. Run `zeus prune --ip` for a device-specific package, usually around 1 MB.
- For watchfaces, `zeus build` without `-t` can bundle several screen resolutions (observed: Bip 6 390x450 and Bip Max 432x514). The console rejects multi-resolution watchface packages. Build with `zeus build -t "Amazfit Bip 6"` (or the target device product name) and check `manifest.json` inside the `.zab` for `appType` and the platform list.
- In Zeus 1.9.3, `app.icon` is resolved under `assets/<target>.<st>/icon.png`, not the project root. Put the icon in the shape folder, or copy it there from the asset script.
- The launcher name comes from `app.appName` and the matching `i18n.<locale>.appName`. Update both when renaming an app.

## Listing fields

Basic information: country/region, category, package (ZAB), supported devices (auto-detected), version (auto-detected), language, icon, privacy statement, calling permissions, and whether the package includes an SDK.

Per language: app name, profile, details, and profile preview image.

Assets:

- **Store icon:** 240x240 PNG, transparent background, used in the console and store. The artwork should be a circle with transparent margins; do not fill the transparent area.
- **System icon:** 248x248 px, made of 240x240 px of content plus a 4 px transparent safety zone on all four sides. Avoid pure black or near-black backgrounds, because the system background is black and the icon outline disappears. Do not put transparency inside the artwork.
- **Screenshots:** 360x360 PNG, transparent background, three or more recommended. Circular and rectangular devices have different layout rules.
- **Privacy statement:** text that fully describes how the app collects, uses, and shares user and device data. A local-only app should say it collects nothing and stores data on the device.
- **Calling permissions:** select the data permissions the app needs, or "None".
- **SDK declaration:** if the package includes an SDK, name it and state its purpose.

The docs show the category choices only in an image. Read the actual list in the console.

## Review

- Review is typically **1 to 5 working days**.
- If rejected, read the reason, choose Edit, fix, and resubmit.
- Approved apps ship updates through **Version Upgrade**. Keep `version.code` increasing.
- The app must be usable without a private account or real customer data. Ship demo or sample data so a reviewer can exercise the main flow.
- Avoid trademark logos and "official" claims you cannot support. A misleading category or listing is a rejection reason.

## Paid apps and in-app purchases

- Paid Mini Programs and watchfaces are restricted. Only **certified corporate developers in Mainland China** can submit them through the official Zepp Store channel, and those works can be listed outside Mainland China.
- Payment is handled by the Apple App Store or Google Play. The documented tiers are $1.99 / $2.99 / $3.99 (or EUR equivalents).
- Zepp Health takes 15 percent after the platform's 30 percent: the developer receives about 55 percent.
- Outside Mainland China, paid watchfaces are not supported through the official channel.
- In-app purchases are allowed if the payment method is explained at submission. Common options are Kiezelpay or a QR reward scheme.
- For corporate certification, contact Zepp OS staff through the developer community.

## Testing and support

- **Test simulator:** Zepp OS can invite developers to a test build. The simulator has a hidden test-number field; the official FAQ describes the hover-and-click location. Test builds install alongside the stable simulator.
- **Developer logs:** Zepp app > Profile > Settings > About, tap the Zepp icon seven times to enable developer mode. The Mini Program icon opens device and Side Service logs. Settings App logs are not available on real hardware.
- **Screenshots and API_LEVEL:** the same developer mode screen has a screenshot button and Device information.
- **User feedback:** Zepp app > Profile > User feedback. Include problem description, reproduction steps, expected behavior, and both device and app logs.
- **Simulator login:** third-party authorization is not supported. Bind an email to the Zepp account, log out, use Forgot Password to set a password, then sign in with email and password.

## Unknowns to confirm in the console

- There is no public review-rules page beyond the submission guide. For account or policy questions, contact developer@zepp.com.
- `developer.zepp.com` is sometimes mid-rebuild with disabled buttons. The console and https://docs.zepp.com/docs/distribute/ are the reliable sources.

## Watchfaces

Watchfaces use the same console account but a **separate submission page**: https://docs.zepp.com/docs/distribute/watchface/. They use `appType: "watchface"` and `module.watchface.path` instead of `module.page`.

### Console setup (verified in the Zepp console)

- Create and submit the watchface under **My Service → Application Service → Watchface** (left nav), not **Application**. The Application list is for Mini Programs.
- A watchface entry gets its **own `appId`**, separate from any Application entry. Put that watchface `appId` in `app.json` and rebuild; the package `appId` must match the watchface entry.
- App and watchface names must be unique per developer account. Creating a watchface with the same name as an existing Application entry fails with a duplicate-name error. Rename the unused Application entry (or delete it if the console offers Delete) to free the name.
- Uploading a watchface `.zab` on the Application submission page fails with **"Package type is inaccurate, make sure it is an application package"**. That means the file is a watchface package (`manifest.json` has `"appType":"watchface"`) and the page is wrong. Switch to the Watchface page.

### Build the watchface package

1. Set `app.appId` to the watchface entry `appId`, and `app.vender` to the developer name.
2. Build for one device group: `zeus build -t "Amazfit Bip 6"` (product names come from the Zeus device cache; `zeus build` with no `-t` may include several resolutions).
3. `zeus prune --ip`
4. Verify with `unzip -p dist/<file>.zab manifest.json`. It must show `"appType":"watchface"`, the expected `version`, and one `screenResolution`.
5. Upload that `.zab`. Supported devices and version are auto-detected from it.

If the console says **"The package supports devices with multiple resolutions (390*450, 432*514). Please ensure all supported devices share the same resolution."**, the build pulled in another device group such as Bip Max. Rebuild with an explicit `-t` for the single product name and confirm `manifest.json` has one platform.

### Watchface release fields

The watchface release form has these fields:

- **appId**, **Watch Face Name**, **Developer**.
- **Watch Face Installation Package:** the `.zab` file (free download after release).
- **Distribution Regions:** Global or Selected Countries or Regions.
- **Supported Devices:** auto-detected after uploading the package.
- **Watchface category:** choices observed in the console are `Abundant Data`, `Simplicity`, `Sense of Technology`, `Classic`, `BizStyle`. Pick the one that honestly matches the face; a data-heavy face with steps, battery and heart rate is `Abundant Data`.
- **Watch Face Language:** English, Chinese (Simplified), or Chinese (Traditional); English is the default.
- **Watch Face Description:** up to 400 characters. Plain-language summary in two or three simple sentences: what the face shows, its style, and whether it needs an account or network.
- **Watch Face Preview (square screen):** one image required, **390x450** matching the device, PNG or GIF, at most 1 MB, **non-AOD preview only** (do not upload the dim Always-On version). Use the face's normal-mode `preview.png` (390x450); do not use a `preview@2x.png` or the 360x360 store screenshots.
- **Review Notes:** console help text: "Provide review notes to help reviewers quickly understand this submission." Keep it short: supported device and API_LEVEL, which permissions the face requests and why, whether it makes network requests or collects data, and what buttons do (for example the RUN button opens outdoor running). Leave out obvious packaging facts such as "watch face only, no Mini Program pages or side service".
- **Work Statement:** an agreement checkbox confirming the developer read and agreed to the copyright terms and takes responsibility for the copyright of the work.

### Submission info markdown file

Before opening the console, write the release form values into one markdown file, for example `<watchface>/store/SUBMISSION.md`, so the user can copy-paste each field. Keep it a concise copy-paste sheet of the console field values above:

- appId, Watch Face Name, Developer, package path and size.
- Distribution Regions, Supported Devices (auto-detected), Watchface category, Watch Face Language.
- Watch Face Description text, Review Notes text, preview path (the face's normal `preview.png`, 390x450 non-AOD), and the Work Statement checkbox.

Do not add a Watch Face Details section. Do not write console-navigation caveats such as "(not Application)" or obvious negatives in Review Notes; the sheet should state only the values to paste into the form.

### Watchface store assets

The watchface release form asks only for the fields listed above. It does not ask for a store icon, system icon, store screenshots, privacy statement, calling permissions, or SDK declaration; those are app listing fields, covered in the sections above. The only image the watchface form needs is the Watch Face Preview (square screen), which is the face's normal-mode `preview.png` at 390x450.

Review takes 1 to 5 working days. Rejections are fixed with Edit and resubmitted; approved updates use Update / Version Upgrade with a higher `version.code`.
