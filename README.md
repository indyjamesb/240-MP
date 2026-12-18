<img src="https://github.com/user-attachments/assets/73c3e46f-a74a-4d96-9c4f-ae30f28378be" />

# 240-MP

## Why this fork exists

This is my personal build of 240-MP, made for my own use. It isn't an official 240-MP release. On top of upstream it covers two things: [MyAnimeList](#myanimelist) tracking (the MAL tracker) while I watch from Plex, Jellyfin, or Emby, and a [PC Stats](#pc-stats) screen of live readings from my Windows gaming PC.

If you're interested in using it yourself, open an issue or leave a comment on the repo and let me know.

240-MP is a retro VCR style frontend to play content on [Raspberry Pi](https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing) (preferably hooked up to a CRT TV), Steam OS (and other Linux x86_64 distros) or MacOS (ARM).

Playback experiences are handled via modules to enable new integrations without requiring major changes to the overall frontend. Try to think of each module as a different input on a VHS deck. There are 8 included modules currently: [Local Files](https://github.com/anthonycaccese/240-MP/wiki/Module:-Local-Files), [Plex](https://github.com/anthonycaccese/240-MP/wiki/Module:-Plex), [Jellyfin](https://github.com/anthonycaccese/240-MP/wiki/Module:-Jellyfin), Emby, [YouTube](https://github.com/anthonycaccese/240-MP/wiki/Module:-YouTube), [NFC Reader](https://github.com/anthonycaccese/240-MP/wiki/Module:-NFC-Reader), [Weather](https://github.com/anthonycaccese/240-MP/wiki/Module:-Weather) and a module similar to art/wallpaper modes on modern tvs called [Ambient:Mode](https://github.com/anthonycaccese/240-MP/wiki/Module:-Ambient-Mode).

It's built to work in conjuction with [MPV](https://github.com/anthonycaccese/240-MP/wiki/MPV) which will be installed (or updated) as a dependency during the [install](#Install) steps.  Some modules (like YouTube and NFC Reader) have additional dependencies which are covered on their associated wiki pages under the "To Enable" sections.

## Video Overview

Watch on YouTube: https://youtu.be/r-gylGDoELY

## Photos

| Module Selection | Item Detail |
| --- | --- |
| <img src="https://github.com/user-attachments/assets/9472d55a-4617-4a7f-80c4-32aa28494048" /> | <img src="https://github.com/user-attachments/assets/4f7d8230-860a-4ace-9370-9f59f43289c0" /> |

| Resume Option | Playback | Settings |
| --- | --- | --- |
| <img src="https://github.com/user-attachments/assets/490e9ebd-fab2-4fd1-9959-35ebb619eff0" /> | <img src="https://github.com/user-attachments/assets/a3c768c7-6ede-4cdf-9d03-90aee7b8cdfb" /> | <img src="https://github.com/user-attachments/assets/0fd48977-8776-4334-b34e-d12256f23b97" /> |

## Modules

### Ambient:Mode ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Ambient-Mode))
- Supported video file types: `"mp4", "mkv", "avi", "mov", "m4v", "webm", "wmv", "flv", "f4v", "mpg", "mpeg", "vob"`
- Playlist support for audio tracks using `m3u` and `m3u8` files
- Mix video with a different audio track
- Loops forever until you stop it

### Emby Module ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Emby))
- Supported library types: `movies, tvshows, homevideos, boxsets`
- Username / password authentication, Emby Connect (emby.media cloud account, with server picker), or Emby Connect PIN sign-in (enter a code at emby.media/pin — no typing on the TV)
- Select specific libraries to display
- Continue Watching, Next Up and Resume Playback
- Autoplay next episode in a season (optional, off by default)
- Intro/Credit skip using the server's chapter markers (when detected)
- Collections support
- Select preferred audio/subtitle track before playback and switch tracks during playback
- Full library browsing by letter
- Show/Season browsing
- Video quality selection: Direct Playback (Default) or Transcode options

### Jellyfin ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Jellyfin))
- Supported library types: `movies, tvshows, homevideos, boxsets`
- "Quick Connect" authentication
- Select specific libraries to display
- Continue Watching, Next Up and Resume Playback
- Autoplay next episode in a season (optional, off by default)
- Collections support
- Select preferred audio/subtitle track before playback and switch tracks during playback
- Full library browsing by letter
- Show/Season browsing
- Video quality selection: Direct Playback (Default) or Transcode options

### Local Files ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Local-Files))
- Supported file types: `"mp4", "mkv", "avi", "mov", "m4v", "webm", "wmv", "flv", "f4v", "mpg", "mpeg", "vob"`
- Playlist support using `m3u` and `m3u8` files
- Folder browsing
- Loop playback
- Shuffle playback
- Playback history
- Switch audio/subtitle tracks during playback

### NFC Reader ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-NFC-Reader))
- Start video playback via NFC cards
  - Supports the mapping of video paths, YouTube URLs and content from a Plex library
- Reader support:
  - `PN532 USB` — recommended. Needs no drivers or daemon on any platform, so it also works on immutable distros like SteamOS
  - `ACS ACR122U` and other PC/SC contactless readers — needs `pcscd` (see `scripts/setup-nfc-reader.sh`)
- Readers are detected automatically; no configuration needed
- Maps cards to videos via per-card text files in a `nfc_tags` data directory
- Tapping an unknown card auto-creates a stub tag file for it

### Plex ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Plex))
- Supported library types: `Movies, TV Shows, Other Videos`
- Server switching
- User profile switching and auto sign in
- Select specific libraries to display
- Continue Watching and Resume
- Autoplay next episode in a season (optional, off by default)
- Write an NFC card for any movie, episode, season or show from its detail screen to use with the NFC Reader module
- Hub, Playlist, Collection and Category support
- Folder browsing — walk a library by its on-disk folder structure
- Movie editions
- Select preferred audio/subtitle track before playback and switch tracks during playback
- Full library browsing by letter
- Show/Season browsing
- Transcode: Never (direct play), AV1 only, or All. Video Quality is the bitrate cap used when transcoding
- Prefer Signs & Songs subtitles (on by default). Text subs stay switchable in mpv during a transcode; image subs are still burned in

### MyAnimeList
- Updates your MyAnimeList list when a Plex, Jellyfin, or Emby episode or movie crosses the same watched point already reported to that server
- Connects with MyAnimeList OAuth (PKCE) from the couch: Settings → Modules → MyAnimeList shows a large QR code and a short LAN URL, no keyboard required. It is not a row on the home menu
- Maps TVDB / TMDB / AniDB ids, including split-cour seasons, using the Fribb and Anime-Lists data Plezy uses
- Setup, the redirect-URL tradeoff, and limitations: [docs/MAL.md](docs/MAL.md)

### PC Stats

A main-menu row directly under Plex. It polls the gaming PC only while this screen is open, on a background thread, and draws the result on the CRT. The other menu rows stay in their existing order. Hardware still shows if the frame agent is down. If the PC is asleep or the address is wrong, the screen says **PC OFFLINE** and comes back on its own when the PC answers again. Sleep and resume on the PC were checked on the CRT: the frame stats return with the agent.

**What it shows**

- Top, full width: CPU temperature, load, clock, and power; RAM; spinning fans (a fan at 0 RPM is hidden; labels are short names such as CPU, SYS1, GPU1, PUMP); one line per drive with temperature and read/write rate (`DRV  SABRENT 29°  R 12.3 MB/s  W 400 KB/s`, the next drive indented under that name); and the busiest network adapter
- Bottom left, the GPU block: temperature, hotspot when the sensor is present, load, clock, power, and VRAM used/total
- Bottom right: the foreground game's name, FPS average, 1% low, and a frame-time graph on a fixed 0–33.3 ms scale (a 30 fps frame). Slower frames clip to the top. A faint horizontal line marks the current average frame time

The CPU-through-network block and the GPU block are each about half the screen. Section Swap (default on, every 15 minutes) trades those two halves so a bright band is not parked on the same scanlines. The game name and frame-time graph stay on the right of the GPU block and move with it. Lines inside each half stay in the same order. Readings, graph history, and polling keep going through a swap, and Panel Drift still glides on top. Leaving the screen pauses the swap countdown; coming back continues it. Quitting the app starts it over. The PC sleeping does not reset it.

**How it works**

The Pi reads two services on the PC. It does not merge them into one process.

- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) Remote Web Server, port **8085**, `http://<pc>:8085/data.json`. The Pi parses that sensor tree by type and name. CPU, RAM, fans, drives, network, and the GPU block come from here.
- The Windows agent in [pc-agent/](pc-agent/), port **8086**, `http://<pc>:8086/stats.json`. It runs Intel PresentMon against the foreground game and serves recent frame times plus FPS average and 1% low. PresentMon is the only source for the graph. LibreHardwareMonitor does not have frame times.

The default PC is `10.0.0.44` (James5080). The click-path, firewall rules, and `/stats.json` shape are in [pc-agent/README.md](pc-agent/README.md). The Pi config keys are in [docs/PC-STATS.md](docs/PC-STATS.md).

**Windows agent install**

On the PC, double-click [pc-agent/Fix PC Stats task.cmd](pc-agent/Fix%20PC%20Stats%20task.cmd). It asks for administrator, then runs `-Install`. From a PowerShell that is already elevated (the title bar says **Administrator:**), the same step by hand is:

```powershell
powershell -ExecutionPolicy Bypass -File .\pc-stats-agent.ps1 -Install
```

`-Install` opens TCP 8086, reserves `http://+:8086/`, and registers the hidden scheduled task **240-MP PC Stats** for the current user. The task runs at logon and again 15 seconds after the PC resumes from sleep. A new start stops the copy that was already running, then starts the agent hidden. There is no 72-hour cutoff. Output is appended to `pc-agent/pc-stats-agent.log`. If registration fails, the installer prints the error in red and does not open a visible agent window. Re-run the cmd or `-Install` after updating the script. The cmd is only that installer; it does not change what the agent does once the task is running.

**On the Pi**

Settings → Modules → PC Stats:

| Setting | Default | Where it lives |
|---|---|---|
| Enabled | On | Settings |
| Poll Interval | 2 SEC (or 1 SEC) | Settings |
| Panel Drift | 3 MIN (also 1, 5, or 10 MIN) | Settings. A slow glide so the numbers do not sit on one spot |
| Section Swap | On | Settings. Trades the CPU-through-network half with the GPU half |
| Swap Interval | 15 MIN (also 5, 10, or 30 MIN) | Settings. How often those halves trade places. Leaving the screen pauses this; coming back continues it |
| Block Screensaver | On | Settings. Holds off 240-MP's own screensaver while this screen is open. Stat updates are not input |
| Host | `10.0.0.44` | `config.json` key `host`. A remote cannot type an address |
| LibreHardwareMonitor port | 8085 | `config.json` key `lhm_port` |
| Frame agent port | 8086 | `config.json` key `frames_port` |

On the Pi the file is `~/.local/share/240-MP/config.json`, under `modules.com.240mp.pc_stats`. Set `host` to `""` to force the setup screen.

### Scripts ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Scripts))
- Run your own `.sh` scripts from a folder, so 240-MP can launch anything else on the machine (FieldStation42, RetroArch, `yt-dlp -U`, updates)
- Two run modes per script, set in its `.txt` file:
    - `console` — 240-MP stays on screen and shows the script's output
    - `takeover` — the script gets the whole display, and 240-MP returns when it exits
- A `.txt` file beside each script sets its display name and options; one is created for you automatically the first time a script is seen
- Mark a script as a favorite to put it on the main menu alongside the other modules (press play/pause on it in the list)
- Optionally auto-run one script when 240-MP starts
- Off by default; enable it in Settings and point it at your scripts folder

### Weather ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-Weather))
- Inspired by [WeatherStar 3000+](https://github.com/netbymatt/ws3kp) by netbymatt
- Integrates with Open-Meteo to provide weather forecasts for worldwide locations
- Integrates with NWS to provide current conditions for US locations
- For your main location it displays Current Conditions and Extended (3-day forecast)
- Can display forecast data for 6 additional locations
- Supports background music, US/Metric Units and 12-hour/24-hour time display

### YouTube ([Wiki](https://github.com/anthonycaccese/240-MP/wiki/Module:-YouTube))
- List content from YouTube RSS feeds and playback via mpv + yt-dl (no auth required)
- View Subscriptions: Browse the latest videos from your configured channels as a reverse chronological list
- Browse videos by Channel
- Save to a local Watch Later list
- View your local Watch History
- Resume Playback
- Set Playback Resolution: 480p (default and good for the RaspberryPi), 720p and 1080p
- Choose to Display Shorts or not (default is On)

## Install
- [On a Raspberry Pi](INSTALL.md#on-a-raspberry-pi)
- [On macOS (ARM)](INSTALL.md#on-macos-arm)
- [On SteamOS / Linux x86_64](INSTALL.md#on-steamos--linux-x86_64)

## Hardware Testing
- [Raspberry Pi 3B](https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing#raspberry-pi-3b)
- [Raspberry Pi 3B+](https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing#raspberry-pi-3b-1)
- [Raspberry Pi 4B](https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing#raspberry-pi-4b)
- [Raspberry Pi 5](https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing#raspberry-pi-5)
- [Steam Deck](https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing#steam-deck)

## FAQs

- Why didn't you use Kodi/LibreELEC/OSMC?
    - I've used all of those distros and they are all excellent but I also like making things and wanted something simpler without as many options.  Something that felt like a VCR from my youth.
- Should I use 240-MP instead of Kodi/LibreELEC/OSMC?
    - I would recommend thinking about it like this...
    - All of those distros are amazing, feature rich, work across a ton of devices and have awesome supportive teams behind them.
    - I on the other hand am just one person making nostalgic things for my own niche use cases.
    - If those use cases match with what you're looking for, then 240-MP is a bunch of fun and I'd be happy for you to try it.
    - Otherwise, the well known distros are spectacular and you should likely open those doors instead.
- Will this work on other Raspberry Pi models? (like the 5, 2 zero, etc...)
    - I've tested on the 4b, 3b+ and 3b. Other users have confimred the 5 works well too and all the details on what we've confimred can be found here: https://github.com/anthonycaccese/240-MP/wiki/Hardware-Testing
    - If its not on that list then the short answer is "we don't know but please feel free try and let us know if it works"
- Where does the name "240-MP" come from?
    - 240 has a double meaning referring to the longest [VHS tape length](https://en.wikipedia.org/wiki/VHS#Tape_lengths) and love for [CRT TVs](https://consolemods.org/wiki/CRT:What_is_240p%3F) as a display type.
    - MP also has a double meaning of "Media Player" and a play on the "SP/LP/EP/SLP" terminology that was used to refer to the recording quality for VHS recordings.
- Does the 240 in the name mean that it outputs at 240p resolution?
    - The UI scales based on the OS config and output cables you are using.
    - For example: the output resolution for the menu and video playback when using it on a CRT with the configs I use is 480i/576i
- Does 240-MP support RGB out instead of composite?
    - 240-MP is just an app that runs on top of an already configured Operating System. If you are able to configure your OS on the Raspberry Pi to output over RGB then 240-MP will simply scale and display to that output when it boots up as well.
    - If you have a combination of RGB out + OS configuration that works well then please add a comment here with your set up details: https://github.com/anthonycaccese/240-MP/discussions/44
- Does 240-MP work over HDMI on a modern television too?
    - Yes! The UI was built to scale on modern televisions over HDMI as well.
    - Please make sure you use the config.txt I provide for HDMI and it will output at the proper resolution for a modern tv.
- Does 240-MP support bluetooth keyboards/remotes/controllers?
    - 240-MP is just an app that runs on top of an already configured Operating System. If your OS has a way to configure and set up bluetooh controllers then 240-MP will simply see them as controllers when it boots up.

## Credits & Acknowledgments

- The `VCR OSD Mono` font was created by Riciery Santos Leal (a.k.a. mrmanet) https://www.dafont.com/vcr-osd-mono.font
- The `Unifont` font (used as a fallback for characters that VCR OSD Mono does not cover) is GNU Unifont by Roman Czyborra, Paul Hardy, et al., licensed under the SIL Open Font License v1.1. https://unifoundry.com/unifont/ — license text: [assets/fonts/LICENSE-unifont.txt](assets/fonts/LICENSE-unifont.txt)
- Because this is a hobby project (and a fairly niche use case), I am using [Claude Code](https://www.anthropic.com/product/claude-code) to build a large part of the backend C++ code and structure the modules.  If you have concerns with that, I am glad to talk through it.  Also, please feel free to fork this repo, update any aspects and tailor things to your own use case; that's why the source is fully open and available.
- Thank you to Plex, Jellyfin, Emby and Open-Meteo for providing open and free apis to enable building modules for each.
- MyAnimeList scrobbling follows the matching and list-update behaviour of [Plezy](https://github.com/edde746/plezy) (GPLv3) by edde746, reimplemented for this app. The id table is [Fribb/anime-lists](https://github.com/Fribb/anime-lists) and [Anime-Lists/anime-lists](https://github.com/Anime-Lists/anime-lists), packed by [edde746/anime-mappings](https://github.com/edde746/anime-mappings). The on-screen QR code uses [Nayuki's QR Code generator](https://github.com/nayuki/QR-Code-generator) (MIT).
- Thank you to [the MPV team](https://mpv.io/) for a simple, extensible and cross platform media player
- And thank you to the [Raspberry Pi Foundation](https://www.raspberrypi.org/) for helping me fill a drawer with SBCs to tinker with and inspire fun ideas like this project ❤️

## License

This project is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE) for the full text.

You are free to use, study, and modify this code. If you distribute a modified version, you must also distribute it under GPL-3.0 and make the source available.
