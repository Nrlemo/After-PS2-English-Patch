# After... ~Wasureenu Kizuna~ — English Fan Translation

![Platform: PlayStation 2](https://img.shields.io/badge/platform-PlayStation%202-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: beta](https://img.shields.io/badge/status-beta%20(draft%20translation)-orange)

An English fan translation of **After... ~Wasureenu Kizuna~** (Limited Edition, SLPM-65481) for the PlayStation 2, distributed as an xdelta patch for your own Japanese dump.

**Beta 1 is not published yet.**

## Project status

- The whole script (34,003 strings) is translated from the Japanese. It is **still a draft**: almost none of it has been reviewed in-game.
- Variable-width Latin font, and menus, option screens and date cards redrawn in English.
- Checked in PCSX2 only. **Not tested on real hardware.** Not every route has been played.
- **Left in Japanese:** the title logo, staff and cast credits, videos, signs painted on backgrounds, and voice acting.

## Screenshots

| | |
|---|---|
| <img src="screenshots/gallery/01-title.png" alt="Title screen"> | <img src="screenshots/gallery/02-prologue.png" alt="Prologue"> |
| <img src="screenshots/gallery/03-dialogue.png" alt="Dialogue"> | <img src="screenshots/gallery/04-date-card.png" alt="Date card"> |
| <img src="screenshots/gallery/05-voice-options.png" alt="Voice options"> | <img src="screenshots/gallery/06-volume-options.png" alt="Volume options"> |
| <img src="screenshots/gallery/07-controller.png" alt="Controller settings"> | <img src="screenshots/gallery/08-bgm-mode.png" alt="BGM mode"> |

## Installation

You need **your own copy** of the Japanese game. No game image, BIOS or game data is distributed here.

1. Check that your ISO matches the base MD5 below (1,273,266,176 bytes).
2. Get `after-en.xdelta` from the Releases page (once published).
3. Apply it with [Delta Patcher](https://www.romhacking.net/utilities/704/), [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or:

```sh
xdelta3 -d -s "After (Japan).iso" after-en.xdelta "After (English).iso"
```

| File | MD5 |
|---|---|
| Base ISO (Japan, Limited Edition) | `872b8c72690b048d75dc4fee688595cc` |
| Patched ISO, Beta 1 | `a311b9dcfd7d6a241deb1c82c97abf57` |
| `after-en.xdelta`, Beta 1 | `f4f6c251995dc5d3853d01fd25270432` |

`scripts/verify_md5.sh <file> <md5>` checks any of them.

## Save data

Save files store text. **A save made with the Japanese game keeps showing Japanese** in its slot preview and in the lines it stored. Start a New Game to see everything in English. In the memory card browser the game appears as "After...", as in the original.

## Reporting bugs

[Open an issue](https://github.com/Nrlemo/After-PS2-English-Patch/issues) with a screenshot, the MD5 of your patched ISO and how you ran it. Please do not attach game files.

## Rights

Unofficial, non-commercial fan translation, not affiliated with or endorsed by the rights holders. The patch contains only differences; use it with a copy you are legally entitled to use. *After...* is © Pionesoft / Ciel / Tony / rpm; screenshots are shown only to identify the game. The contents of this repository are licensed under the [GPL-3.0](LICENSE), which does not cover the game or its assets.

Dedicated to Tony Taka.

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>
