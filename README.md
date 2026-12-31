# After... ~ Wasureenu Kizuna ~ (PS2): English Patch

![Platform: PlayStation 2](https://img.shields.io/badge/platform-PlayStation%202-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: beta](https://img.shields.io/badge/status-beta%20(testers%20wanted)-orange)
![Font: VWF](https://img.shields.io/badge/font-variable--width%20(VWF)-purple)
[![Release: Beta 1](https://img.shields.io/badge/release-beta1-yellow)](https://github.com/Nrlemo/After-PS2-English-Patch/releases/tag/beta1)
[![xdelta downloads](https://img.shields.io/github/downloads/Nrlemo/After-PS2-English-Patch/beta1/after-en.xdelta?label=xdelta%20downloads&color=brightgreen&cacheSeconds=300)](https://github.com/Nrlemo/After-PS2-English-Patch/releases/download/beta1/after-en.xdelta)
[![Total downloads](https://img.shields.io/github/downloads/Nrlemo/After-PS2-English-Patch/total?label=total%20downloads&cacheSeconds=300)](https://github.com/Nrlemo/After-PS2-English-Patch/releases)
[![Open issues](https://img.shields.io/github/issues/Nrlemo/After-PS2-English-Patch?label=issues&cacheSeconds=300)](https://github.com/Nrlemo/After-PS2-English-Patch/issues)
[![License: GPL-3.0](https://img.shields.io/github/license/Nrlemo/After-PS2-English-Patch?cacheSeconds=300)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/Nrlemo/After-PS2-English-Patch?cacheSeconds=300)](https://github.com/Nrlemo/After-PS2-English-Patch/commits/main)

An English fan patch for **After... ~ Wasureenu Kizuna ~** (忘れえぬ絆, Limited Edition, SLPM-65481), released only in Japan for the PlayStation 2. It is distributed as an xdelta patch for your own Japanese dump.

<p align="center">
  <img src="screenshots/cover.png" width="640" alt="After... English Translation Patch">
  <br><sub>Game artwork and logo © Pionesoft / Ciel / Tony / rpm, shown only to identify the game.</sub>
</p>

**Download:** [Beta 1 (pre-release)](https://github.com/Nrlemo/After-PS2-English-Patch/releases/tag/beta1) · [All releases](https://github.com/Nrlemo/After-PS2-English-Patch/releases)

> 🧪 **Beta: testers wanted!** The translation is an unreviewed draft and not every route has been played. Please [report what you find](https://github.com/Nrlemo/After-PS2-English-Patch/issues).

## What is translated

- **The whole script** (34,003 text entries): narration, dialogue, choices, speaker names and scene titles, translated from the Japanese.
- **Menus:** system messages, save and load prompts, options, controller settings, galleries.
- **Graphics:** menu textures and the date and location cards, redrawn in English.
- **Font:** a Latin variable-width font.
- **Startup:** a dedication screen replaces the first company logo.

Japanese honorifics are kept. Voices are unchanged.

## Screenshots

Captured on PCSX2. More in the [full gallery](screenshots/README.md).

| | |
|---|---|
| <img src="screenshots/gallery/01-title.png" alt="Title screen"><br><sub>Title screen</sub> | <img src="screenshots/gallery/05-date-card.png" alt="Date card"><br><sub>Date card</sub> |
| <img src="screenshots/gallery/03-wake-up.png" alt="Morning at the Takawashi house"><br><sub>Morning at the Takawashi house</sub> | <img src="screenshots/gallery/07-nagisa-kanami.png" alt="Nagisa and Kanami"><br><sub>Nagisa and Kanami</sub> |
| <img src="screenshots/gallery/08-academy.png" alt="Kirigamori Academy"><br><sub>Kirigamori Academy</sub> | <img src="screenshots/gallery/14-choices.png" alt="Story choice"><br><sub>Story choice</sub> |
| <img src="screenshots/gallery/17-graduation.png" alt="Under the cherry blossoms"><br><sub>Under the cherry blossoms</sub> | <img src="screenshots/gallery/24-summit.png" alt="Above the clouds"><br><sub>Above the clouds</sub> |
| <img src="screenshots/gallery/26-voice-options.png" alt="Voice options"><br><sub>Voice options</sub> | <img src="screenshots/gallery/29-controller.png" alt="Controller settings"><br><sub>Controller settings</sub> |

## Installation

You need **your own copy** of the Japanese game. No game image or game data is distributed here, only a patch.

**1. Check your base ISO**

| File | MD5 | Size |
|---|---|---|
| Japanese ISO, required base, matches redump | `872b8c72690b048d75dc4fee688595cc` | 1,273,266,176 B |
| `after-en.xdelta` (Beta 1) | `f4f6c251995dc5d3853d01fd25270432` | 3,508,807 B |
| Patched ISO (result) | `a311b9dcfd7d6a241deb1c82c97abf57` | 1,273,266,176 B |

**2. Download** the `.xdelta` file from the [Releases page](https://github.com/Nrlemo/After-PS2-English-Patch/releases) ([direct link](https://github.com/Nrlemo/After-PS2-English-Patch/releases/download/beta1/after-en.xdelta)).

**3. Apply it**

- **Windows / macOS / Linux (GUI):** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- **Command line:**

```sh
xdelta3 -d -s "After (Japan).iso" after-en.xdelta "After (English).iso"
```

Your original ISO is never modified. You can check any file with `scripts/verify_md5.sh <file> <md5>`.

**4. Play** on PCSX2. Real hardware has not been tested.

> 💾 **Start a New Game.** Save files store text, so a save made with the Japanese game keeps showing Japanese in its preview and in the lines it stored.

## Known issues

- The character Keisho (慶生) is called "Keisei" in part of the script.
- Not every route has been checked in-game; some lines may be badly wrapped or read oddly.
- The title logo, staff and cast credits, videos and signs painted on backgrounds are still in Japanese.
- Not tested on real hardware.

## Reporting problems

Please [open an issue](https://github.com/Nrlemo/After-PS2-English-Patch/issues) with a screenshot, where it happened, the patch version and how you ran it. Please do not attach game files.

## Acknowledgements

- [redump.org](http://redump.org/): dump verification.
- [PCSX2](https://pcsx2.net/): emulator and debugger.
- [Ghidra](https://ghidra-sre.org/): executable analysis.
- [armips](https://github.com/Kingcom/armips): assembly patches.
- [xdelta3](https://github.com/jmacd/xdelta): patch format.
- [Python](https://www.python.org/) and [Pillow](https://python-pillow.org/): tooling and textures.
- [Claude Code](https://claude.com/claude-code): reverse engineering, tools and translation.

## Support

| Report issues | Support development |
|:---:|:---:|
| <img src="screenshots/qr_github.png" width="180" alt="QR code for the GitHub issues page"> | <img src="screenshots/qr_bmc.png" width="180" alt="QR code for Buy Me a Coffee"> |
| [GitHub Issues](https://github.com/Nrlemo/After-PS2-English-Patch/issues) | [buymeacoffee.com/Srwa_en](https://buymeacoffee.com/Srwa_en) |

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;"></a>

## Dedication

The startup screen of the patch is dedicated to **Tony Taka**.

## Credits and rights

*After... ~Wasureenu Kizuna~* © Pionesoft / Ciel / Tony / rpm. This is an unofficial, non-commercial fan translation, not affiliated with or endorsed by the rights holders. No disc image or BIOS is provided. All trademarks and copyrighted material belong to their owners; the GPL-3.0 [license](LICENSE) of this repository does not cover the game or its assets. Please support the official releases.
