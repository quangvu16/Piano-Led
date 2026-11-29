# LED Piano

[![LED Piano demo video](https://img.youtube.com/vi/5te3okVcKYU/maxresdefault.jpg)](https://www.youtube.com/watch?v=5te3okVcKYU)

**▶ Watch the demo video** — [youtube.com/watch?v=5te3okVcKYU](https://www.youtube.com/watch?v=5te3okVcKYU)

Learn piano with a **WS2812B LED strip above the keys**. The app plays the song, lights each key you
should press next (green = right, red = wrong in instant-feedback mode), and listens to your digital
piano, MIDI, or the microphone.

**⬇ Mac app:** [LedPiano-1.1.0.dmg](https://github.com/quangvu16/Piano-Led/releases/download/v1.1.0/LedPiano-1.1.0.dmg)
(macOS 14+, Apple silicon and Intel) — see [Install on a Mac](#install-on-a-mac).

One folder, five parts:

| Folder | What it is |
|---|---|
| [LedPianoApp/](LedPianoApp/) | **Android app** (Kotlin, minSdk 26, targetSdk 36) |
| [LedPianoApple/](LedPianoApple/) | **iPhone / iPad / Mac app** (SwiftUI, one target for iOS 17+ and macOS 14+) |
| [LedPianoPy/](LedPianoPy/) | Desktop app for Windows / macOS / Linux (Python) |
| [LedPianoStrip/](LedPianoStrip/) | **ESP32 firmware** that drives the LED strip (+ Adalight firmware for Arduino) |
| [analysis/](analysis/) | Notes and extracts from reference apps (BanlanX, Led Organ) |

---

## How it works

![Project overview: input → app → connection → ESP32 firmware → LED strip](docs/project-overview.svg)

The apps find the strip by themselves (Bluetooth LE advertisement, USB serial, or mDNS/UDP discovery
over Wi-Fi). Strip settings — density, key count, LED count, alignment, direction, hand colours — are
configured **in the app**, so the firmware is uploaded once and never edited again.

Full details of every connection method, the `A5 …` message protocol and the firmware options are in
[LedPianoStrip/README.md](LedPianoStrip/README.md).

---

## Lights that brighten as a note approaches

The key being played is at full brightness; the keys coming up glow brighter the closer they are, so
you can see where your hand goes next.

- **Turn it on** (off by default): practice options → *Phím sắp đánh sáng dần trước…*
- A key starts to brighten about **1.5 s** before it is due (real time, at any speed), from 6 % up to
  60 % of the hand colour; at the moment to play it jumps to 100 %.
- The next key of each practised hand always glows faintly, even if it is further away.
- Up to 16 upcoming keys; on sparse strips the nearer key wins a shared LED.
- Works on WS2812B strips driven by the Android, iPhone/iPad/Mac and Python apps. Not available when
  practising on the ESP32 without an app.

---

## AI voice control (Xiaozhi)

Choose a song by talking to the [Xiaozhi](https://xiaozhi.me) AI assistant — open **Nói tên bài** on the
app's home screen.

1. First time: the app shows a 6-digit code. On **xiaozhi.me → Thêm thiết bị** (add device), enter it.
2. Say what you want, for example *“Mở bài Ngôi sao lấp lánh”*, *“Có những bài nào?”* or
   *“Chơi bài Chúc mừng sinh nhật luôn nhé”*.
3. Xiaozhi answers by voice and opens the song, starting playback if you asked for that.

It needs an Internet connection and microphone permission; speech is sent to the Xiaozhi service.
The assistant uses two MCP tools in the app: `self.piano.list_songs` and `self.piano.open_song`.
Extra desktop (Python) requirements are in [LedPianoPy/README.md](LedPianoPy/README.md).

---

## Wiring (ESP32 + WS2812B)

### Parts

| Part | Note |
|---|---|
| ESP32 dev board: **WROOM-32**, **S3-DevKitC-1 N16R8**, or **C3 Super Mini** | Bluetooth LE + Wi-Fi |
| WS2812B strip, 96–144 LEDs/m, ≈1.25 m for 88 keys | sparser strips share LEDs between keys |
| 5 V supply, 3–4 A | firmware caps current (`MAX_MILLIAMPS`) |
| 330 Ω resistor + 1000 µF / 16 V capacitor | protects data line, smooths supply |

### Standard wiring (ESP32-WROOM-32 and S3)

![Wiring diagram: ESP32 GPIO 16 through 330 Ω to strip DIN; 5 V supply to strip 5 V with 1000 µF capacitor; all grounds joined](docs/wiring.svg)

```
ESP32 GPIO 16 ──330 Ω──► DIN   (strip input end; arrow points away from it)
5 V supply + ──────────► 5V    (+ capacitor + leg)
5 V supply − ──────────► GND   (− capacitor − leg) ──► ESP32 GND   ← grounds must be joined
```

Power the ESP32 by USB, or from the same 5 V supply into its 5V/VIN pin.

### Variants

| Board | Data pin | Notes |
|---|---|---|
| ESP32-WROOM-32 | GPIO 16 | avoid boot/flash pins 0, 2, 12, 15, 6–11 |
| ESP32-S3-DevKitC N16R8 | GPIO 16 | avoid 0/3/45/46, USB 19/20, flash/PSRAM, COM 43/44, board LED |
| ESP32-C3 Super Mini | **GPIO 0** | avoid boot pins 2/8/9, USB 18/19; add a 74AHCT125 level shifter if the first LED flickers |
| Arduino Uno/Nano (Adalight) | D7 default | 330 Ω to DIN; optional HC-05 Bluetooth module |

---

## Android app pages

Build: `cd LedPianoApp && ./gradlew assembleDebug` →
`app/build/outputs/apk/debug/app-debug.apk`
(or open in Android Studio). Package `com.ledpiano.app`.

![Android app pages: Home, Player, Lessons, LED Align, Keyboard, Settings, Voice, USB attach](docs/android-pages.svg)

| Screen | Activity | What it does |
|---|---|---|
| **Home** (launcher) | `MainActivity` | LED status bar + **Kết nối/Ngắt**, daily goal & streak card (week bars), **Tiếp tục bài**, today's plan (5-level course), quick buttons — **Bài học**, **Nói tên bài** (voice), **Bàn phím đàn**, **Căn đèn LED** — and *Bài hát của bạn* songs list with **Thêm bài hát** (.mid / MusicXML import) |
| **Practice / Player** | `PlayerActivity` | The main screen: falling notes, zoomable keyboard, **Tay** (Left / Both / Right), speed 25–100 %, Play / Restart / Repeat, record. Options sheet: practice mode (Normal / Wait / Step), lights (Full / Fade / Off), note labels (C / letters / solfège), count-in, metronome, auto-speed, staff, finger numbers, LED feedback & preview, **Gửi bài này vào ESP32**, input source & Bluetooth MIDI pairing |
| **Lessons** | `LessonsActivity` | Lộ trình 5 cấp độ + sample songs (Vietnamese / English / other samples); tap to open in the player |
| **Căn đèn LED** | `LedAlignActivity` | 3-step strip alignment: (1) LED count −/+, (2) place a light on middle C ◀ ▶, (3) direction / density; **Thử đèn** runs the FastLED test pattern |
| **Bàn phím đàn** | `KeyboardActivity` | Free-play keyboard — tap keys, the matching LED lights while held; octave shift ◀ ▶ |
| **Cài đặt** | `SettingsActivity` | LED transport & effect, brightness, zones, WS2812B layout (LED count / density / keys / direction), hand colours, instrument & volume, sound, reconnection, plus shortcuts to LED alignment |
| **Voice** | `voice.VoiceActivity` | Xiaozhi chat — speak a song name ("Mở bài …") to open and optionally autoplay it (6-digit pairing code at xiaozhi.me) |
| **USB attach** | `UsbAttachActivity` | Transparent helper — when an ESP32 is plugged in by USB-OTG, connects automatically and closes |

Layouts: portrait and landscape (`layout/` + `layout-land/`).

---

## iOS / Mac app pages

Build: open `LedPianoApple/LedPiano.xcodeproj` in Xcode 16+, pick a team under
*Signing & Capabilities*, then Run (⌘R). If the project file won't open:
`brew install xcodegen && xcodegen` (regenerates from `project.yml`).
One target builds for **iOS 17+** and **macOS 14+**.

Navigation is a `NavigationStack` from `RootView` with sheets on top:

![iOS/Mac app pages: Home pushes Lessons, Player and LED wizard; sheets for Settings, BLE, Voice, Options, Instrument and MIDI pairing](docs/ios-pages.svg)

| Screen | Type | What it does |
|---|---|---|
| **Home** | `HomeView` (root) | Title + settings gear, LED card — **Kết nối / Ngắt**, **Thử đèn**, **Căn đèn với phím** — daily goal, week bars, **Tiếp tục bài**, plan card, **Nói tên bài** (Xiaozhi), *Bài hát của bạn* list with import (.mid / MusicXML) and swipe-to-delete |
| **Lessons** | `LessonsView` | 5-level course + sample songs; opens the player |
| **Practice / Player** | `PlayerView` | Falling notes, keyboard, hands, speed, play controls; landscape layout on iPhone/iPad |
| **Options** | `OptionsSheet` (sheet) | Practice mode, lights mode, instrument, input, LED options — same feature set as Android |
| **Căn đèn LED** | `LedWizardView` | 3-step alignment wizard (count → middle C → direction), **Thử đèn** |
| **Cài đặt** | `SettingsSheet` (sheet) | LED transport, WS2812B layout, hand colours, sound, daily goal |
| **Bluetooth picker** | `BlePicker` (sheet) | Scan & connect to the ESP32 / controllers by BLE |
| **Bluetooth MIDI pairing** | `BluetoothMidiPairing` | Pair a Bluetooth-MIDI piano (iOS) |
| **Instrument picker** | `InstrumentPicker` | Choose the synthesizer sound |
| **Voice** | `VoiceView` (sheet) | Xiaozhi conversation — speak a song name to open it |

Notes: USB strip connection is **not** available on iOS (use Bluetooth or Wi-Fi); the mic input is
single-note detection (experimental). Opus audio comes from the `swift-opus` Swift package.

---

## Install on a Mac

1. Download the DMG from [Releases](https://github.com/quangvu16/Piano-Led/releases), open it and drag
   **LedPiano** into **Applications**.
2. The app is not notarized by Apple. If macOS blocks the first launch: **System Settings →
   Privacy & Security → Open Anyway**.

To build a DMG on GitHub, run the **macOS DMG** workflow
([.github/workflows/macos-dmg.yml](.github/workflows/macos-dmg.yml)) from the *Actions* tab, or push a
`v*` tag; the file is attached to the run as an artifact.

---

## Quick start

1. **Flash the ESP32** — Arduino IDE, install *esp32* by Espressif + *FastLED*, open
   `LedPianoStrip/LedPianoStrip.ino`, check `LED_PIN`, upload (partition scheme *Minimal SPIFFS*).
   Wiring above.
2. **Install an app** — Android APK (build above), Xcode run for iOS/Mac, or
   `python3 -m pip install -r requirements.txt && python3 -m ledpiano` for desktop.
3. **Connect** — open the app → **Kết nối** → pick the board (it appears as *LED Piano Strip*).
4. **Align the strip** — *Căn đèn LED* / *Căn đèn với phím*: set LED count, put a light on middle C.
5. **Play** — pick a lesson or import a `.mid`, press Play, and follow the lights.

### Per-platform connection support

| | Android | iPhone/iPad | Mac | Python |
|---|---|---|---|---|
| Bluetooth LE | ✅ | ✅ | ✅ | ✅ |
| USB cable | ✅ | ❌ | ✅ | ✅ |
| Wi-Fi (TCP 7777) | ✅ | ✅ | ✅ | ✅ |
| WLED / Art-Net / E1.31 / DDP | ✅ | ✅ | ✅ | ✅ |

---

## Further reading

- ▶ **Demo video:** [youtube.com/watch?v=5te3okVcKYU](https://www.youtube.com/watch?v=5te3okVcKYU)
- [LedPianoStrip/README.md](LedPianoStrip/README.md) — firmware, full wiring per board, all 11
  connection methods, message protocol, OTA updates, WLED/Art-Net
- [LedPianoApple/README.md](LedPianoApple/README.md) — Xcode build notes, USB/MIDI setup
- [LedPianoPy/README.md](LedPianoPy/README.md) — desktop run & tests, Xiaozhi voice setup
