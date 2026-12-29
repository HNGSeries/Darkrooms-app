<p align="center">
  <img src=".github/assets/banner.png" alt="Darkrooms: the film lab for your camera, on your computer" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/HNGSeries/Darkrooms-app?style=for-the-badge&label=Darkrooms&color=eca834&labelColor=181614"></a>
  <img alt="Windows · macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-181614?style=for-the-badge">
  <a href="https://github.com/HNGSeries/mfilm-canon-film-simulation"><img alt="For M-Film and other cameras" src="https://img.shields.io/badge/for-M--Film%20and%20other%20cameras-eca834?style=for-the-badge&labelColor=181614"></a>
</p>

<h3 align="center">
  <a href="../../releases/latest">⬇&nbsp; Download Darkrooms</a>
</h3>

<p align="center">
  Plug in the camera, pick a roll, and watch it develop.<br>
  Every pixel of the RAW, in the very colours the camera gives it.
</p>

<br>

<p align="center">
  <img src=".github/assets/screenshot.png" alt="Darkrooms' first page: waiting for your camera, with a choice of Canon + M-Film, Canon, Sony, Nikon, Olympus / OM System, Panasonic Lumix or another camera" width="88%">
</p>

<br>

## What it does

[M-Film](https://github.com/HNGSeries/mfilm-canon-film-simulation) turns a Canon camera that runs Magic Lantern into
a film camera: load a roll, shoot it, develop it. The camera can develop a roll by itself, slowly and at a smaller size.
Darkrooms does it on your computer, fast and at full size.

It isn't only for M-Film. Darkrooms 0.3.1 also develops RAW files from a Canon without M-Film, Sony, Nikon,
Olympus / OM System, Panasonic Lumix and other cameras: you load their rolls by hand.

- **Every roll, found by itself.** Plug the camera in with its USB cable, or put its card in a reader. Darkrooms lists each roll: its film and its frames.
- **Other cameras too.** A Canon without M-Film, Sony, Nikon, Olympus / OM System, Panasonic Lumix, and other cameras with DNG, PEF or RWL files: open the card or a folder, pick a film and up to 36 photos, and the roll waits until you develop it.
- **Full resolution.** Each frame is developed from the whole RAW: 5184 × 3456 on an 18 MP camera, every pixel.
- **The camera's own colours.** Darkrooms develops as the camera's darkroom does and reads the same colour tables, so a roll comes out the same in both. 79 film stocks.
- **Effects for each roll.** Halation, light leaks at random over the roll, grain, bloom, dust, scratches and blur, seen as you move the slider. With Darkrooms Full.
- **Ready for Instagram.** Export with a white, black or any colour of border, as an instant or a film strip, several on one paper or across slides.
- **Prints, filed like a lab would.** One folder per roll, named as the camera names it (`Sep0906 Portra400`), with a contact sheet.
- **Keeps itself up to date.** When a new version is out it says so, shows what's new, and installs it with one click.
- **Private.** Your pictures never leave your computer.

## Cameras and files

| Camera | RAW files |
|---|---|
| Canon with M-Film | CR2, rolls found by themselves |
| Canon | CR2, CR3 |
| Sony | ARW |
| Nikon | NEF |
| Olympus / OM System | ORF |
| Panasonic Lumix | RW2 |
| Another camera | DNG, PEF, RWL (Leica, Pentax, Ricoh and others) |

Not yet: Fujifilm RAF. sRAW and mRAW can't be developed: set Image quality to RAW.
Rolls you load by hand stay until you unload them, up to 500 at once.

## Download

Get the newest build from **[Releases](../../releases/latest)**. Pick the file for your computer:

| Your computer | File | How to open it |
|---|---|---|
| **Windows 10 / 11** | `Darkrooms-windows-x64-setup.exe` | Run it. It installs Darkrooms for you alone, with no administrator password, and adds it to the Start menu. |
| **Mac with Apple silicon** (M1 and later) | `Darkrooms-macos-apple-silicon.dmg` | Open it and drag `Darkrooms` onto `Applications`. |
| **Mac with Intel** | `Darkrooms-macos-intel.dmg` | Same. |

Macs need macOS 12 Monterey or newer (Apple silicon: 12.3 or newer).
The `.zip` files are the same program without an installer: unzip and run.

**The first time it opens.** Darkrooms isn't signed with Microsoft or Apple yet, so your computer asks first.
**Windows:** *More info* → *Run anyway*. On Windows 11 with Smart App Control on, Windows blocks Darkrooms and there is
no way past it for one program, until Darkrooms is signed. **Mac:** *System Settings → Privacy & Security*, scroll down, *Open Anyway*
(macOS 14 and older: right-click the app → *Open*); if it still won't open,
`xattr -dr com.apple.quarantine "/Applications/Darkrooms.app"`. Windows Security has called Darkrooms 0.1.1 a trojan
(`Trojan:Win32/Bearfoos.B!ml`), a guess of its machine-learning model that has been reported to Microsoft as wrong ([M-Film#152](https://github.com/HNGSeries/mfilm-canon-film-simulation/issues/152)).

**It updates itself.** When a new version is out it says so at the top, shows what's new, and installs it with one
click. Keep it somewhere you can write to (on a Mac, in Applications).

## Free, or Full

| | Free | Darkrooms Full |
|---|---|---|
| Rolls a day | 2, of up to 36 frames each, counted when developed (the same roll again that day doesn't count, nor does a roll that printed nothing) | as many as you like, of up to 36 frames each |
| Every film, full size, EXIF, contact sheets | ✓ | ✓ |
| *Fast*: every core but one | | ✓ |
| Effects for each roll: halation, light leaks, grain, blur | | ✓ |
| Export with borders, for Instagram | ✓ | ✓ |
| Price | free, with a Google account | **US$2.99 a month** or **US$14.99 once** (checkout shows your currency), updates included |

The camera's own darkroom stays free and unlimited. Darkrooms goes with your **Google account**: no key to type in or keep.
Click the badge at the top right → *Sign in with Google*, then *Get it monthly* or *Get it for life*. After you pay,
Darkrooms switches to Full by itself within a few seconds. One Google account works on **two computers** at a time, Free or Full
(sign in on the other one with the same account). Cancel the monthly plan any time in the program
(*Manage the subscription*): it stays on until the end of the month paid for.
[Privacy](https://darkrooms-licence.suphalapruksasathit.workers.dev/privacy): your pictures never leave your computer.

## Help

- **The camera's files** (what goes on the card) are on **[M-Film's releases](https://github.com/HNGSeries/mfilm-canon-film-simulation/releases/latest)**, not here.
- **Something wrong?** [Open an issue](../../issues), and say which computer and which version of Darkrooms.
- **How the darkroom develops:** [M-Film's notes](https://github.com/HNGSeries/mfilm-canon-film-simulation/blob/main/ml-dev/DEVELOPING.md).

<br>

<p align="center">
  <sub>This repository holds Darkrooms' builds and release notes only.<br>
  Darkrooms 0.2.1 and older were published in <a href="https://github.com/HNGSeries/mfilm-canon-film-simulation/releases?q=Darkrooms&expanded=true">M-Film's releases</a>, and 0.2.2 went there as well, so those versions find their update.</sub>
</p>
