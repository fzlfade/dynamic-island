# Dynamic Island for Windows

A Dynamic Island-style notch for Windows. It sits at the top of your screen as a small pill, shows the time and
what's playing, and opens into a panel of pages when you rest the pointer on it.

![The open island and the collapsed pill on the left, the settings window on the right](docs/screenshot.png)

## Download

**[Download DynamicIsland.exe](https://github.com/fzlfade/dynamic-island/releases/latest)** from the latest release.
It's a single file; there's nothing to install. Run it and the island appears at the top of your screen.

- Made for Windows 11 (64-bit). Windows 10 should work but hasn't been tested.
- The exe isn't code-signed, so the first time you run it Windows SmartScreen may say it "protected your PC".
  Click **More info**, then **Run anyway**.
- To start it with Windows, turn on **Start with Windows** in Settings.
- To quit, right-click the island's tray icon and choose **Quit**.

## What it does

**The pill**

- Shows the battery ring and the time; while music plays, a waveform too.
- In lyrics mode it shows the current line of the song.
- Rest the pointer on it to open the island, or switch to opening it with a click in Settings.
- Two styles: **Floating** just below the top edge (the default), or **Notch** on the edge itself.
- Hides itself while a full-screen game, video or slideshow is in front.

**Pages** (scroll, click the dots, or hover the dots to pick from icons)

- **Music**: cover art, title, progress, playback controls, a volume slider, and switching between apps that are
  playing. The lyrics button opens a wide view with synced lyrics from [LRCLIB](https://lrclib.net).
- **Widgets**: two widgets side by side, chosen in Settings: This week, Next prayer, Water, Focus today,
  World clock, Battery, Moon, Countdown and Weather.
- **Pomodoro**: focus and break rounds with a popup when each one ends.
- **Water**: daily goal, hourly chart and drink reminders.
- **Shelf**: drop files, text or links on the island and drag them out again later.
- **To-do**: tasks and reminders.
- **Today** (optional): weather, prayer times, water and your calendar (from an iCal link).

**Popups and shortcuts**

- Volume, brightness, Caps Lock and keyboard-language changes appear in the island instead of Windows' own
  flyouts.
- Popups for battery, Wi-Fi, headphones and new Windows notifications.
- **Ctrl+Alt+T**: select part of the screen and copy its text (Windows' built-in OCR).
- **Ctrl+Alt+Space**: ask Claude a question and read the answer in the island. This needs your own Anthropic API
  key in the `ANTHROPIC_API_KEY` environment variable, and each question uses your API credit.

**Settings** (from the tray icon or the gear in the island's page icons) cover every page, the look, popups,
reminders, prayer times and your location.

## Privacy and data

- Settings, tasks and water logs are saved in `%APPDATA%\DynamicIsland`. Text and links dropped on the shelf are
  saved in `%LOCALAPPDATA%\DynamicIsland\Shelf`.
- Song titles and artists are sent to LRCLIB to look up lyrics. Your location is sent to
  [MET Norway](https://api.met.no) for the weather (data CC BY 4.0). Questions you ask Claude go to Anthropic.
  The island sends nothing else.

## Run from source

Needs Python 3.11 on Windows.

```powershell
pip install -r requirements.txt
python dynamic_island.py
```

Run the tests with `python -m pytest`.

## Build the exe

Every push to `main` builds `DynamicIsland.exe` with GitHub Actions
([`build-exe.yml`](.github/workflows/build-exe.yml)) and offers it as a download on the run's page. Pushing a
version tag such as `v1.0.0` also publishes it on the Releases page. To build it yourself:

```powershell
pip install pyinstaller==6.22.3
pyinstaller --noconfirm --onefile --windowed --name DynamicIsland --collect-submodules winrt --collect-submodules anthropic --collect-data tzdata dynamic_island.py
```

The exe lands in `dist\`.

## License

[MIT](LICENSE): use, change and share it freely, including commercially; keep the copyright notice.
