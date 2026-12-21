# Watchfaces

A watchface is a second app type (`appType: "watchface"`) sharing the Zepp OS project and build tools. It draws a full-screen face and updates from sensor/time APIs. Most of the Mini Program guidance still applies, but the manifest uses `module.watchface` and the entry uses `WatchFace({...})` instead of an app page.

Docs:
- Quick start: https://docs.zepp.com/docs/watchface/watchface-quick-start/
- app.json: https://docs.zepp.com/docs/watchface/app-json/
- API index (legacy `hmUI` reference): https://docs.zepp.com/docs/watchface/api/hmUI/widget/IMG/
- Specification: https://docs.zepp.com/docs/watchface/specification/
- Samples: https://github.com/zepp-health/zeppos-samples/tree/main/watchface

## Use module APIs, not legacy globals

On API 3.0+ firmware (verified pattern on API 4.2 / Zepp OS 5.0 devices), watchface entries import from the same modules as Mini Programs:

```js
import * as UI from '@zos/ui'
import { Time, Battery, Step, HeartRate } from '@zos/sensor'
import { launchApp, SYSTEM_APP_SPORT } from '@zos/router'
```

The watchface docs still show global `hmUI` and `hmSensor` (for example `hmUI.createWidget`, `hmSensor.createSensor(hmSensor.id.TIME)`). Those legacy globals were part of the 1.0 watchface runtime and are **not reliable on modern firmware**. A watchface that throws `ReferenceError: hmSensor is not defined` (or calls an API missing from that legacy object) inside `build()` shows a **black face**, and `zeus build` still exits 0 because it only bundles and compiles.

Use `@zos/ui` for widgets and constants, `@zos/sensor` for data, and `@zos/router` for app jumps on modern targets. A legacy fallback via `typeof hmUI !== 'undefined'` is useful only for the watchface-only constants or widgets that the module typings do not expose (see RUN button below).

## Two ways to make one

1. **Watchface Maker**: browser visual editor, no code: https://watchface.zepp.com/
2. **Zeus CLI project**: same workflow as a Mini Program (`zeus create`, `zeus dev`, `zeus preview`, `zeus build`), then set the manifest and watchface entry.

Use the CLI when you need custom logic, animations, sensor data, or app jumps.

## app.json

```json
{
  "configVersion": "v3",
  "app": {
    "appId": 20011,
    "appName": "My Watchface",
    "appType": "watchface",
    "version": { "code": 1, "name": "1.0.0" },
    "icon": "icon.png",
    "vender": "your-name",
    "description": "A sample watchface",
    "cover": ["preview.png"]
  },
  "runtime": {
    "apiVersion": { "minVersion": "4.2", "compatible": "4.2", "target": "4.2" }
  },
  "permissions": ["data:user.hd.step"],
  "targets": {
    "bip6": {
      "module": {
        "watchface": {
          "path": "watchface/index",
          "main": 1,
          "editable": 0,
          "lockscreen": 0,
          "photoscreen": 0
        }
      },
      "platforms": [{ "st": "s", "dw": 390 }],
      "designWidth": 390
    }
  },
  "i18n": { "en-US": { "appName": "My Watchface" } },
  "defaultLanguage": "en-US"
}
```

- `module.watchface.path` points at the watchface entry (without `.js`).
- `main: 1` enables it as a home-page watchface; `0` disables it.
- `editable`, `lockscreen`, `photoscreen` are numeric flags, `0` = unsupported.
- `targets` keys still name `assets/<target>.<st>/` directories.
- Use `appType: "watchface"`, not `app`; `module.page` is for apps.
- `app.icon` resolves inside the target asset folder in current Zeus builds. Put the icon at `assets/<target>.<st>/icon.png` and keep a root copy if you also set `cover` or other root-relative paths. A 248 x 248 px icon (240 px artwork plus a 4 px transparent safety margin) is the common size.
- `cover` lists preview images for watchface store/selection screens; copy the rendered mockup to the project root and list it here.
- Set a unique `appId` and real `vender`. Do not reuse `20001` on more than one installed package.

### Permissions for watchface sensors

Sensor constructors need the same permission codes as in Mini Programs. Add them to `app.json.permissions`:

| Sensor class | Permission |
|---|---|
| `Step` | `data:user.hd.step` |
| `HeartRate` | `data:user.hd.heart_rate` |
| `Calorie`, `Distance`, `Pai`, `Stress`, `BloodOxygen` | see the `data:user.hd.*` table in `app-json.md` |
| `Time`, `Battery` | none |

Missing a sensor permission can throw during `build()` and leave the face black. Heart rate callbacks also need cleanup in `onDestroy` (see below).

## Entry and drawing

Official samples and the Zeus watchface template use `WatchFace({...})` with `build()`, optional `onInit()`, and `onDestroy()`. Some docs pages show `Page({ build() {...} })`; `WatchFace` is the safe wrapper to match the samples.

```js
import * as UI from '@zos/ui'
import { Time, Battery, Step } from '@zos/sensor'

let clockTimer = null
let batterySensor = null
let stepSensor = null

WatchFace({
  build() {
    const time = new Time()
    batterySensor = new Battery()
    stepSensor = new Step()

    UI.createWidget(UI.widget.IMG, {
      x: 0,
      y: 0,
      w: 390,
      h: 450,
      src: 'background.png',
    })

    const clock = UI.createWidget(UI.widget.TEXT, {
      x: 40,
      y: 60,
      w: 310,
      h: 110,
      color: 0xf3e8d3,
      text_size: 120,
      align_h: UI.align.CENTER_H,
      align_v: UI.align.CENTER_V,
      text_style: UI.text_style.NONE,
      text: '10:09',
    })

    function updateClock() {
      const hh = time.getHours()
      const mm = time.getMinutes()
      const pad = (n) => (n < 10 ? '0' + n : '' + n)
      clock.setProperty(UI.prop.TEXT, pad(hh) + ':' + pad(mm))
    }

    updateClock()
    clockTimer = timer.createTimer(1000, 1000, updateClock, {})
  },

  onDestroy() {
    if (clockTimer !== null) {
      timer.stopTimer(clockTimer)
      clockTimer = null
    }
  },
})
```

- `UI.createWidget(type, params)`, `widget.setProperty(UI.prop.MORE, {...})`, `UI.getProperty` / `getProperty`, `UI.deleteWidget`.
- `TEXT` uses `text`, `text_size`, `color`, `align_h`, `align_v`, `text_style`, `char_space`. Native text uses the system font; exact font metrics need a device or simulator check.
- `IMG` requires `src`, `x`, `y`; optional `w`, `h`, `pos_x`, `pos_y`, `angle`, `center_x`, `center_y`. If `w`/`h` are omitted, the image's own size is used. Use 24/32-bit PNG (RGB/RGBA).
- `FILL_RECT`, `STROKE_RECT`, `ARC`, `CIRCLE`, `CANVAS`, `IMG_ANIM`, `TEXT_IMG`, `IMG_LEVEL`, `IMG_CLICK`, `BUTTON` exist in the watchface widget set.
- Updating a `TEXT` widget: use `widget.setProperty(UI.prop.TEXT, '10:09')`. `prop.MORE` is for multi-field geometry/style updates; when using `MORE` on `FILL_RECT` or `ARC`, pass the full geometry and style fields again (`x`, `y`, `w`, `h`, `radius`, angles, color, width). On some firmware, text passed only through `MORE` does not refresh.
- `timer.createTimer(delay, repeat, callback, option)` takes a fourth `option` argument (pass `{}` when unused). Omitting it can leave the timer silent, which shows up as a clock frozen at the value drawn in `build()`. Always keep the returned timer id and call `timer.stopTimer(id)` in `onDestroy`.
- `ARC` parameters: `x`, `y`, `w`, `h`, `radius`, `start_angle`, `end_angle`, `line_width`, `color`. Angles are clockwise degrees with 0 at 3 o'clock, so -90 starts at 12 o'clock. Verify radius, stroke caps, and box geometry on hardware.
- Rotate hands with `angle` around `center_x`/`center_y`, positioning with `pos_x`/`pos_y` inside the widget box.
- Never clone native UI tables: `Object.assign({}, UI.widget)` / spread produces `{}` for the native host objects on QuickJS and renders a black page. Keep direct references (`const W = UI.widget`) and read properties from them.

## Assets

`assets/<target>.<st>/` is flattened to the device asset root at build time. A file at `assets/bip6.s/background.png` is referenced as `src: 'background.png'`; `assets/bip6.s/icons/heart.png` is `src: 'icons/heart.png'`. Digit sprites and buttons in subfolders work the same way.

Build output is a `.zab` containing a 390 x 450 package and often a scaled intermediate package. Inspect `dist/` after a build; `dist/` should be gitignored.

## Data sources (`@zos/sensor`)

Use `@zos/sensor` classes instead of `hmSensor.createSensor(...)`. Getters and callbacks differ from the legacy property style.

```js
import { Time, Battery, Step, HeartRate } from '@zos/sensor'

const time = new Time()
time.getFullYear(); time.getMonth()   // 1..12
time.getDate(); time.getDay()         // getDay(): 1 = Monday .. 7 = Sunday
time.getHours(); time.getMinutes(); time.getSeconds()

const battery = new Battery()
battery.getCurrent()                  // 0..100
battery.onChange(cb); battery.offChange(cb)

const step = new Step()
step.getCurrent(); step.getTarget()   // current steps, daily goal
step.onChange(cb); step.offChange(cb)

const heart = new HeartRate()
heart.getLast(); heart.getCurrent()
heart.onLastChange(cb); heart.offLastChange(cb)
heart.onCurrentChange(cb); heart.offCurrentChange(cb)
```

- **`Time` has no generic change event.** `onPerMinute`, `onPerDay`, and `onPerHourEnd` exist. Register `timeSensor.onPerMinute(update)` for a native minute tick, and keep a 1 second poll (`timer.createTimer(1000, 1000, update, {})` or `setInterval`) for second-level refreshes. Update text widgets with `prop.TEXT` inside the callback.
- **Watchface timers pause when the face is inactive or the screen is off.** Start the poll in `build()`, and add a `WIDGET_DELEGATE` widget with `resume_call` (refresh and restart the timer) and `pause_call` (stop the timer). Stop the timer in `onDestroy` as well. Guard the global `timer` object with `typeof timer !== 'undefined'` inside `try/catch` and fall back to `setInterval` if it exists; on some firmware the global is missing and calling it throws after the widgets are drawn, leaving a static face.
- **If the clock freezes at the installation time**, the face rendered once in `build()` and the refresh path is not running. Check all four: the fourth `option` argument on `createTimer`, `prop.TEXT` for text updates, calling the `Time` getters inside the callback rather than caching values at build time, and restarting the timer from `WIDGET_DELEGATE.resume_call` with `onPerMinute` registered as a native fallback.
- **`Step` goal** comes from `step.getTarget()`. Fall back to a default (for example 8000) when it returns `0` or is missing, and clamp the progress ratio to 0..1.
- **`HeartRate.getLast()`** returns the latest value and may be 0 before a measurement. Show `--` and an empty gauge in that case.
- **Use `onChange`/`offChange`** (or `onLastChange`/`offLastChange`) instead of `addEventListener(hmSensor.event.CHANGE, ...)`; unregister everything in `onDestroy`.
- Legacy docs pages for `hmSensor` (https://docs.zepp.com/docs/watchface/api/hmSensor/sensorId/TIME/) describe the old property style. In that legacy API, `TIME` has no event listener at all; calling `timeSensor.addEventListener(hmSensor.event.CHANGE, ...)` is a common black-screen bug.

## RUN button and jumps to apps

Two watchface launch mechanisms work on current firmware:

1. **`IMG_CLICK` with a `data_type`** (native jump, lowest latency). `hmUI.data_type.OUTDOOR_RUNNING` opens Outdoor Running and is documented as IMG_CLICK-only. `IMG_CLICK`'s `src` is the image displayed when clicked, so always create a normal `IMG` beneath it for the idle button and put the hotspot over it.
2. **`@zos/router` `launchApp`** with `native: true` (API 3.0+), for example `launchApp({ appId: SYSTEM_APP_SPORT, native: true })` opens the Sport app page. Use as a fallback when `IMG_CLICK` or the needed `data_type` constant is unavailable.

`@zos/ui` typings may not list `widget.IMG_CLICK` or `data_type.OUTDOOR_RUNNING` even when firmware supports them. Resolve defensively:

```js
import * as UI from '@zos/ui'
import { launchApp, SYSTEM_APP_SPORT } from '@zos/router'

const LEGACY_UI = typeof hmUI !== 'undefined' ? hmUI : null
const IMG_CLICK =
  UI.widget.IMG_CLICK !== undefined
    ? UI.widget.IMG_CLICK
    : LEGACY_UI && LEGACY_UI.widget
      ? LEGACY_UI.widget.IMG_CLICK
      : undefined
const OUTDOOR_RUNNING =
  UI.data_type && UI.data_type.OUTDOOR_RUNNING !== undefined
    ? UI.data_type.OUTDOOR_RUNNING
    : LEGACY_UI && LEGACY_UI.data_type
      ? LEGACY_UI.data_type.OUTDOOR_RUNNING
      : undefined

const visual = UI.createWidget(UI.widget.IMG, {
  x: 250, y: 368, w: 100, h: 50, src: 'run-button.png',
})

if (IMG_CLICK !== undefined && OUTDOOR_RUNNING !== undefined) {
  UI.createWidget(IMG_CLICK, {
    x: 250, y: 368, w: 100, h: 50,
    src: 'run-button-press.png',
    type: OUTDOOR_RUNNING,
  })
} else if (visual && typeof visual.addEventListener === 'function') {
  visual.addEventListener(UI.event.CLICK_UP, () => {
    try {
      launchApp({ appId: SYSTEM_APP_SPORT, native: true })
    } catch (e) {}
  })
}
```

Device-verify both the idle rendering and the jump on the target model. Keep the RUN graphics separate from the background plate so hit area and visual can be tuned independently.

## Build and test

```bash
zeus build     # package in dist/ (.zab)
zeus preview   # real device via QR
zeus dev       # simulator, live reload
```

`zeus build` validates bundling, assets and QuickJS compilation. It does **not** catch runtime errors such as missing legacy globals, sensor permissions, or unsupported event methods. Test on a simulator or device before handing over a build. If the watch face is black, check the device log (Zepp app Developer Mode) for the exception in `build()`.

Watchface submission: https://docs.zepp.com/docs/distribute/watchface/
