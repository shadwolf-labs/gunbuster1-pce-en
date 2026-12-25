# Top o Nerae! GunBuster Vol. 1 (PC Engine Super CD-ROM²) - English translation

English fan translation of *Top o Nerae! GunBuster* Vol. 1 (トップをねらえ！ＧｕｎＢｕｓｔｅｒ, Riverhill Soft, RHCD-2003)
by shadwolf-labs. Version 1.1. Vol. 2 has its own repository:
[gunbuster2-pce-en](https://github.com/shadwolf-labs/gunbuster2-pce-en).

**Also known as:** Aim for the Top! Gunbuster, Top wo Nerae!. **Platform:** PC Engine CD (TurboGrafx-CD / TurboGrafx-16 CD).

![Title](screenshots/01_title.png)

| | | |
|---|---|---|
| ![Contents](screenshots/02_contents.png) | ![Story](screenshots/03_story.png) | ![Story](screenshots/04_story.png) |
| ![Characters](screenshots/05_profile.png) | ![Menu](screenshots/06_menu.png) | |

## What is translated
- All of Noriko's on-screen thoughts and the story choices.
- English subtitles for the spoken lines of the animated story scenes, in the text window under the picture
  (the songs are not subtitled).
- The title screen, the Contents menu and all of its extras: Characters (the three profile pages), Sound Gallery,
  Outtake Lines and the Side Story bath drama, with their spoken introductions subtitled.
- The staff credits, the cast cards, the panel labels and the system messages.
- "Translation by shadwolf-labs" is on the Contents screen.
- Names follow the English release of the anime: Noriko Takaya, Kazumi Amano, Jung Freud, Coach Ohta ...

## Patching
Download the patches from the [v1.1 release](https://github.com/shadwolf-labs/gunbuster1-pce-en/releases/tag/v1.1)
and apply them with an xdelta patcher (Delta Patcher, xdelta3, xdeltaUI or Rom Patcher JS):

- **Redump set** "Top o Nerae! GunBuster Vol. 1 (Japan)" ([redump 37039](http://redump.org/disc/37039/), Rev 1,
  5 tracks): apply the Track 2 patch to Track 2 and the Track 5 patch to Track 5 (the game's backup copy of the
  data track). Originals: Track 2 CRC32 `ffaa17cd`, Track 5 CRC32 `b08d861e`.
- **Single .bin** of all 5 tracks (324,578,352 bytes, CRC32 `9cc9c817`, e.g. from `chdman extractcd` or
  binmerge): apply the single-file patch.

Full instructions and all checksums (original and patched) are in `README.txt` in the release; the zip in the
release has every file with its full name. Needs the Super CD-ROM² System Card 3.0.

## Changes
- **1.1** (2026-12-24): Subtitles re-timed throughout: they now start and stop with the voice. Added short lines that had no
  subtitle (three scenes had none at all), and corrected some lines.
- **1.0** (2026-12-22): first release.

## This repository
The tools used to make the translation (Python): ADPCM voice subtitle engines for the story scenes and the extras
(`tools/subs1.py`, `tools/clips1.py`, `tools/clips2.py`), picture and menu patches (`tools/xpics1.py`,
`tools/menu2.py`, `tools/stress1.py`), disc builder (`tools/build_v1.py`), emulator test automation
(`tools/gg.py`), release patch maker (`tools/make_release.py`). Technical notes in `NOTES.md`, translation
decisions in `docs/DECISIONS.md`, names in `docs/GLOSSARY.md`. No game data or game text is included.
