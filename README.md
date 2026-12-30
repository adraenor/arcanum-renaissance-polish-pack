# Polish language pack for Arcanum Renaissance

The pack translates the interface and the Arcanum campaign into Polish, including the tutorial and Woodland House. Voices and lettering painted into the original pictures stay in English. Movies and ending slides have Polish subtitles.

## Install

1. Use the English edition with UAP 2.0.2 and Hotfixes 1.2.0 installed through Renaissance 2.7.4 or later. On 2.7.3 the launcher offers pack 1.0.0.
2. Open **Game language → Manage languages… → Refresh** and choose **Polski · Download & select**.
3. For offline installation, download the ZIP from [Releases](../../releases), place it in `modern-ui/language-packs/`, open **Manage languages…** and choose **Import**.

## Po polsku

Pakiet tłumaczy interfejs i kampanię Arcanum. Wymaga angielskiej wersji gry z UAP 2.0.2 i Hotfixes 1.2.0 oraz Arcanum Renaissance 2.7.4 lub nowszego (dla 2.7.3 jest wersja 1.0.0). Głosy i napisy na oryginalnych grafikach pozostają po angielsku, a filmy i plansze końcowe mają polskie napisy. Błędy zgłaszaj w [Issues](../../issues), najlepiej ze zrzutem ekranu.

## Version 1.0.4

- The second page of Options > Graphics gets the names "HD textures" and "HD world" ([#4](../../pull/4)). No released engine uses them yet.
- All interface keys exported from the engine source on 2026-12-30 are still covered. This was checked by key comparison.

## Version 1.0.3

- The second page of Options > Graphics is in Polish ([#4](../../pull/4), merged with 1.0.2 by Adraenor in [#7](../../pull/7)). The other new rows belong to test builds; released versions ignore them.
- Covers all 1,322 interface keys exported from the engine source on 2026-12-30, after that page was added. This was checked by key comparison.

## Version 1.0.2

- The window that offers, downloads and manages HD movies, portraits and story slides is in Polish, and so is the same offer in the launcher ([#3](../../pull/3)). Two shorter launcher labels by Adraenor ([#5](../../pull/5)).
- Covers all 1,320 interface keys exported from the engine source on 2026-12-30. This was checked by key comparison; the new Polish texts were not viewed in the released game.

## Version 1.0.1

- Polish subtitles for the cinematics and ending slides: 51 files, 262 cues, with the timings of the English set in Renaissance. Translated with AI assistance.
- 83 replies of the hero that used masculine forms for everyone now fit both a male and a female hero.
- Shorter combat buttons and real-time mode label by Adraenor ([#1](../../pull/1)), and the correct name of the Spells section in the tutorial.
- Covers all 1,265 interface keys exported from the engine source on 2026-12-29.

## Version 1.0.0

- Covers all 1,264 interface keys exported from the engine source on 2026-12-29.
- Compared with the English text of UAP 2.0.2 and corrected, with AI assistance. This is not full proofreading by a native speaker.
- Checked in the running game on Renaissance 2.7.3, in the Modern and Classic interfaces: menus, character creation, a hero name with Polish letters, the starting shop, the first dialogue with Virgil, follower orders, the journal and its search, books, saving, loading and going back to English. Most of these checks ran on the last test builds; the published file was loaded with existing saves in both interfaces. The rest of the campaign was checked in files only.
- Known limitation: some replies shown to both male and female heroes use masculine forms.
- A few lines of one minor character's dialogue in Tarant are worded more neutrally than in the original.

## Build

Use Python 3.10 or later and a checkout of [Arcanum Renaissance](https://github.com/adraenor/arcanum-modern).

```sh
python3 ../arcanum-modern/tools/language-packs/pack.py pack --output dist
```

Use plain `"` quotes and three dots in game text: Renaissance 2.7.3 cannot draw `„` and shortens `…` to one dot. A published ZIP is never replaced; corrections get a new version.

## Credits and terms

Translation base: the Polish edition of the game published by Play-It (2001) and [Spolszczenie Arcanum 1.7](https://www.moddb.com/mods/spolszczenie-arcanum) for UAP 2.0.2 by Eselter. Arcanum Renaissance contributors compared, corrected and completed the text. See [credits](pack/notices/credits.txt) and the [AID notice](pack/notices/aid-mit.txt).

Naming the authors does not replace or extend any third-party terms. If you hold rights to this material and want something changed or removed, please open an issue. The pack contains no game archives, voices, fonts or executables. Arcanum belongs to its respective owners.
