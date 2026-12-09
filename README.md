# MÄR Heaven: ARM Fight Dream — English translation

A fan translation of **MÄR Heaven: ARM Fight Dream**, the Japan-only PlayStation 2
fighting game by Konami (SLPM-66156), into English.

**Status:** in testing. Get the latest patch from [Releases](../../releases).

## What's translated

- Menus, story dialogue, cards and the Library, the shop, help bars and the battle HUD
- Text drawn into images: the title and loading screens, the HUD, card art
- Subtitles for the prologue and ending movies, and for the fighters' lines before and
  after a match
- Official English names from the anime dub and the Viz manga

The voices stay Japanese.

## Patching

You need an ISO of your own Japanese disc. The patch only works on this exact file:

| | |
|---|---|
| Size | 4,587,749,376 bytes |
| CRC32 | `70395F18` |
| MD5 | `30555c4676ab23fd2765d2c78c6c5be8` |
| SHA-1 | `7c79ed69a3e7aee172331c359683981bc1fba219` |

Apply the release's `.xdelta` to a copy of it with
[Delta Patcher](https://github.com/marco-calautti/DeltaPatcher), or with xdelta3:

```
xdelta3 -d -s "MAR Heaven - ARM Fight Dream (Japan).iso" MAR_Heaven_EN_<version>.xdelta "MAR Heaven EN.iso"
```

The README inside each release has the known issues and the patched ISO's checksums.
Tested in PCSX2.

## Reporting problems

Open an [issue](../../issues) with a screenshot, where it happened, and the patch version.

## Legal

A fan project, not affiliated with Konami or Yuke's. No disc images or game files are
provided here, and the patch only works with your own copy of the game.
