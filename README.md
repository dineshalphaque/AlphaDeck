# Alpha Deck

<p align="center">
  <a href="https://github.com/dineshalphaque/AlphaDeck/releases/latest"><img alt="latest" src="https://img.shields.io/github/v/release/dineshalphaque/AlphaDeck?label=latest&color=orange"></a>
  <a href="https://github.com/dineshalphaque/AlphaDeck/releases"><img alt="downloads" src="https://img.shields.io/github/downloads/dineshalphaque/AlphaDeck/total?color=brightgreen"></a>
  <a href="LICENSE"><img alt="licence" src="https://img.shields.io/badge/licence-MIT-blue"></a>
  <img alt="Android TV 8.0+" src="https://img.shields.io/badge/Android%20TV-8.0%2B-3DDC84">
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#what-it-does">What it does</a> · <a href="#using-it">Using it</a> · <a href="#build-from-source">Build from source</a>
</p>

A lightweight launcher and home screen for Google TV and Android TV, based on [Home Deck](https://github.com/glidiandev/home-deck) v0.3 by
Glidian. Your apps as big glowing tiles, the art of whatever you're on filling the background, a music bar that shows
what's playing, and your HDMI inputs named after the devices on them. No ads, no recommendation rows, and it works
offline.

![Alpha Deck's home screen in the Lime theme](docs/media/home.jpg)

[![A tour of Alpha Deck](docs/media/tour.gif)](docs/media/tour.mp4)

A 30-second tour of Home, Apps, Inputs and Jump To: [watch the video](docs/media/tour.mp4).

**Android TV 8.0+ · offline by default · free and open source (MIT)**

> [!NOTE]
> Alpha Deck is fan-made and free. It isn't affiliated with or endorsed by Glidian or any app maker. App names and
> logos belong to their owners.

## What it does

From Home Deck:

- **Home** with search, up to seven favorites, and **Jump back in** (the apps you opened last). A live HDMI input
  leads that row.
- **Apps**, grouped by kind, with tile art for popular apps and a colored badge for everything else.
- **Inputs**: your HDMI ports with their device names, Live TV, Network and Settings.
- **Music bar** showing what's playing, with play/pause.
- **Jump To** (hold Back): picture and sound settings, inputs, theme (Normal, Lime, Violet, Ice, Sunset or Mono), accent color,
  clock seconds, away screen, screen saver, Lite mode, online extras, setup, hidden apps, app order, Home button and
  About.
- **Away screen and screen saver**: a dim drifting clock, the rainy neon city, or Shuffle between them, with or
  without the time (with the clock off, Lite mode shows a plain dark screen).
- **Hide and rename apps** from the Hold OK menu.
- **Home button helper** (optional, see below) for Google TVs that keep their own home screen.
- **Online extras**: weather from Open-Meteo (off until you turn it on) and a daily update check for new Alpha Deck
  releases (on by default; it notifies only and never downloads or installs anything). You can switch the update check off in Jump To > Online extras.

Added in Alpha Deck:

- **Icon packs**: pick Default, CoreBuilds or the original art in Jump To.
- **Row tilt**: Classic, Pinned left, Subtle or Off.
- **Away screen Off** option.
- **Live network tile** that updates when the connection changes, plus network status in the top bar.
- **Cleaner top bar**: realigned clock block that scales with the screen, no "OK Open/Switch" hint, and no
  "Updated" on the weather line.
- **Own app id** (`com.alphaque.alphadeck`), so it installs alongside Home Deck.
- **Double Back on Home** starts the away screen. With **Away screen** set to Off, it starts the TV's own screen
  saver instead; if the TV has no Somnambulator, it falls back to the TV's SLEEP action, and shows
  "No system screensaver" if no system screen saver is available.
- **Pin** and **Unpin** in the Options menu now close it the normal way, so a deferred incoming-call prompt can show.
- An incoming-call prompt deferred while a pop-up is open is kept through sleep and shows when the TV wakes.

| | |
|---|---|
| ![The Apps tab](docs/media/apps.jpg) | ![The Inputs tab](docs/media/inputs.jpg) |
| ![Jump To](docs/media/jump-to.jpg) | ![The icon pack picker](docs/media/icon-packs.jpg) |
| ![Row tilt options](docs/media/row-tilt.jpg) | ![Home with the Default icons](docs/media/home-default.jpg) |
| ![The Violet theme](docs/media/theme-violet.jpg) | ![The rainy city away screen](docs/media/rainy-city.jpg) ([video](docs/media/rain.mp4)) |

## Using it

| Remote | What it does |
|---|---|
| Arrows | Move around. Going past the end of a row carries on to the next. |
| OK | Open |
| Hold OK | Options: open, pin, move, rename, hide, info, uninstall (on inputs: switch, name, audio out) |
| Back | Climb back up to the row, the tab, then Home |
| Hold Back | Jump To |
| Play/pause | Play or pause what's in the music bar |

To move an app, hold OK, pick **Move**, slide it with the arrows and press OK. **Jump To > App order** resets
everything. **Rename** gives an app your own name in Alpha Deck; **Hide** takes it out of the rows and
search, and **Jump To > Hidden apps** brings it back.

## Music bar (optional)

Turn it on in **Jump To > Music bar**. It needs notification access but only reads what's playing. If your TV has no
screen for that, use adb:

```bash
adb shell cmd notification allow_listener com.alphaque.alphadeck/dev.glidian.homedeck.NowPlayingListener
```

## Screen saver

Pick **Alpha Deck** in Settings > Device Preferences > Screen saver, or use adb:

```bash
adb shell settings put secure screensaver_components com.alphaque.alphadeck/dev.glidian.homedeck.ScreenSaver
```

## Install

Alpha Deck isn't on the Play Store; you install it yourself, either from the TV with the Downloader app or from a
computer with adb. Making it what the Home button opens usually takes adb either way.

### With Downloader

In the [Downloader](https://play.google.com/store/apps/details?id=com.esaba.downloader) app, open
`github.com/dineshalphaque/AlphaDeck/releases/latest` and pick the `-release.apk`. Allow Downloader to install apps
when the TV asks, and press **Done** at the end (**Open** is grayed out on some TVs). Install a newer release the same
way to update; your favorites and settings stay.

### With adb

You'll need a computer with [adb](https://developer.android.com/tools/releases/platform-tools) on the same network as
the TV.

1. On the TV, turn on Developer options (Settings > Device Preferences > About, press OK on **Build** seven times),
   then turn on **USB debugging** or **Network debugging** in Developer options.
2. Find the TV's IP address (Settings > Network) and connect:
   ```bash
   adb connect 192.168.1.50:5555
   ```
   Accept the prompt on the TV.
3. Download the latest `alpha-deck-buildN-release.apk` from [Releases](../../releases) (N is the build number) and
   install it:
   ```bash
   adb install alpha-deck-buildN-release.apk
   ```
   Updating works the same way: `adb install -r alpha-deck-buildN-release.apk` keeps your favorites and settings.

### Make it your home screen

Alpha Deck now shows up in your apps. To make it what the Home button opens, run this from the computer:

```bash
adb shell cmd package set-home-activity com.alphaque.alphadeck/dev.glidian.homedeck.HomeActivity
```

Some TVs keep sending Home to the stock launcher anyway. If yours does, switch the stock launcher off (this doesn't
uninstall anything):

```bash
# Android TV
adb shell pm disable-user --user 0 com.google.android.tvlauncher
# Google TV
adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx
```

> [!NOTE]
> On some Google TVs, switching the launcher off can leave you with a blank screen. To undo it, run:
> `adb shell pm enable com.google.android.apps.tv.launcherx`

> [!IMPORTANT]
> If you switch the stock launcher off, turn it back on **before** you ever remove Alpha Deck. See
> [Uninstall](#uninstall).

> [!TIP]
> Installing another app that can be a home screen can make the TV forget your choice. If Home stops opening Alpha
> Deck, run the `set-home-activity` command again.

### Home button helper (optional)

On a lot of Google TVs, Home keeps going to Google's home screen whatever you set. Instead of switching Google's
launcher off, you can let Alpha Deck answer the Home button itself. Give it one permission, once:

```bash
adb shell pm grant com.alphaque.alphadeck android.permission.WRITE_SECURE_SETTINGS
```

Then turn it on in **Jump To > Home button**. From then on, Home opens Alpha Deck, and if Google's home screen comes up
anyway (when the TV wakes, say), Alpha Deck opens over it. It's an accessibility service that only gets the Home
button and only hears about Google's own TV home screens. It never sees other apps or anything on the screen.

While it's on, holding Home no longer opens the TV's own quick panel (Jump To has the TV's settings), and on some TVs
holding a volume button steps it once instead of repeating. Turn it off in the same place. The permission only lets
Alpha Deck switch its own helper on and off; to take it back, run the same command with `revoke` instead of `grant`.

### Switching back

List the home screens on your TV, then point Home at the one you want:

```bash
adb shell cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell cmd package set-home-activity <name from the list>
```

## Uninstall

> [!WARNING]
> If you switched the stock launcher off, turn it back on **first**. Otherwise the TV has nothing to show when you
> press Home.

```bash
# Android TV
adb shell pm enable com.google.android.tvlauncher
# Google TV
adb shell pm enable com.google.android.apps.tv.launcherx
```

Then remove Alpha Deck:

```bash
adb shell cmd notification disallow_listener com.alphaque.alphadeck/dev.glidian.homedeck.NowPlayingListener
adb uninstall com.alphaque.alphadeck
```

Uninstalling also removes the Home button helper, if you had it on.

## Privacy

Your favorites, names and settings stay on the TV. Nothing is sent anywhere. The internet permission is only for the
optional online extras: weather from Open-Meteo (off until you turn it on) and a daily update check for new Alpha Deck
releases (on by default; it notifies only and never downloads or installs anything). You can switch the update check
off in Jump To > Online extras. The Home button helper, if you turn it on, only gets the Home button and reads no screen content.
## Build from source

You'll need JDK 17 and the Android SDK (API 34).

```bash
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Release APKs are built by GitHub Actions on this repo.

## Credits

- Based on [Home Deck](https://github.com/glidiandev/home-deck) by [Glidian](https://glidian.dev), which grew out of
  [KIDŌ](https://github.com/glidiandev/kido) and [cleanyourtv](https://github.com/Gathin23/cleanyourtv) by Gathin.
- Alpha Deck changes by [dineshalphaque](https://github.com/dineshalphaque).
- CoreBuilds icon and banner art from [Core Builds](https://github.com/brevityA/CoreBuildsApps), MIT,
  © 2026 Core Builds. Its license is in [`app/src/main/assets/www/icons/LICENSE-CoreBuilds`](app/src/main/assets/www/icons/LICENSE-CoreBuilds).
  App names and logos belong to their owners; Core Builds' MIT license grants no trademark rights.
- Third-party brand artwork isn't covered by MIT. Core Builds records its source-vector exceptions in its
  [THIRD_PARTY_NOTICES.md](https://github.com/brevityA/CoreBuildsApps/blob/main/THIRD_PARTY_NOTICES.md).
- Fonts under the SIL Open Font License: Michroma, Rajdhani, Saira and Share Tech Mono.
- Weather from [Open-Meteo](https://open-meteo.com).

## License

MIT, © 2026 Glidian (Home Deck) and © 2026 Alphaque (Alpha Deck changes). See [LICENSE](LICENSE) and [NOTICE](NOTICE); both ship inside the APK. CoreBuilds art is MIT, © 2026 Core Builds ([LICENSE-CoreBuilds](app/src/main/assets/www/icons/LICENSE-CoreBuilds)); that license grants no trademark rights and doesn't imply endorsement. Fonts (Michroma, Rajdhani, Saira and Share Tech Mono) are under the SIL OFL 1.1, with each license beside its font. Share Tech Mono's Reserved Font Name is "Share".
