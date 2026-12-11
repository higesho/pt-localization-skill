# Encoding, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the Portuguese-specific parts are written for pt-BR and pt-PT alike.

## Character set to support
- **Spelling baseline: the 1990 Orthographic Agreement**, for both pt-BR and pt-PT. Differences that remain (facto/fato, receção/recepção, António/Antônio) are vocabulary for translation.md; the character set is the same.
- **Letters:** á à â ã é ê í ó ô õ ú ç and the capitals Á À Â Ã É Ê Í Ó Ô Õ Ú Ç. That is 24 glyphs beyond ASCII; plan for all of them, including the capitals.
- **ü:** removed from Brazilian spelling by the Agreement (pt-PT dropped it long before). Needed only for foreign names (Müller) or when reproducing old texts on purpose; note it, but do not budget a slot unless the script uses it.
- **Symbols:** ª º (ordinals, nº), quotation marks (pt-BR “ ” with ‘ ’ inside; pt-PT print norm and CLDR « » → “ ” → ‘ ’, while Netflix PT uses " " / ' ' and Microsoft PT “ ”), em dash — for dialogue and asides, ellipsis … (or three dots if the font lacks it). Straight ASCII quotes and hyphens are acceptable fallbacks; decide once per title and record it in the glossary.
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each candidate letter before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing from the atlas.
- **Windows cp1252 / Latin-1 games:** every Portuguese letter fits. Latin-1 lacks “ ” — … (they sit in cp1252's 0x80–0x9F), so check which one the code really uses.
- **DOS games and CP437:** CP437 has á é í ó ú â ê ô à ç (plus É Ç ü ª º « ») but lacks 12 letters: ã õ and every accented capital except É and Ç (Á À Â Ã Ê Í Ó Ô Õ Ú). Options:
  - CP860 (DOS Portuguese) has all 24 letters, keeps every CP437 box-drawing glyph and keeps the common lowercase accents at their CP437 bytes. The new letters sit at 84 ã, 94 õ, 8E Ã, 99 Õ, 86 Á, 8F Â, 91 À, 89 Ê, 8B Í, 9F Ó, 8C Ô, 96 Ú. It is the natural custom mapping for a CP437-derived font. (MS-DOS paired 860 with Portugal; Brazil ran 850 or 437.)
  - CP850 covers every Portuguese letter, but it replaces some box-drawing and the Greek/math glyphs in 0xB5–0xFF. It only matters for the VGA text-mode font; graphics-mode games draw from their own font table, whose layout is the real encoding.
  - A custom mapping is usually simpler (next point).
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - Exclude every code the engine treats specially: string terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes that share the range (Ultima II, Ultima V).
  - Prefer the same codes as cp1252/Latin-1 when they are free; that keeps the text files readable in an ordinary editor.
  - If slots are very scarce, assign the most frequent letters statically (MM2, Stronghold) and composite the rest (see below), or assign glyphs dynamically to a small ring of slots at draw time (Gold Box, Krynn, Wasteland).
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## What the game's own text code breaks (search for all of it)
- **Case conversion:** toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte uppercase tables. In the C locale accented letters stay lowercase ("ESPADA MáGICA"); `sub 0x20` happens to work for Latin-1 letters (á 0xE1 → Á 0xC1) but garbles CP437 and custom codes. Find every call site and patch it to a correct table or a no-op (HoMM1/2, ToEE, Apocalypse, Dungeon Lords).
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 0x80 and above negative, so accented letters index outside tables or count as separators. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page. They work on a Portuguese or Brazilian Windows (1252) and break on other locales or with the UTF-8 beta option. Pass 1252 (or 28591) explicitly (Divine Divinity, ToEE). Save and file names built from player text need the same care (HoMM3 had to move to W APIs).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Input filters:** name entry often accepts only A–Z. Portuguese keyboards (ABNT2, pt-PT) type accents with dead keys, so games reading scan codes or WM_KEYDOWN never see the composed letter. Either widen the filter and read WM_CHAR, or keep entry ASCII-only and say so on the page.
- **Sorting and comparison:** strcmp sorts É after Z; case-insensitive compares miss accented pairs. Matters for sorted lists and for typed commands or passwords the game compares (keep compared words untranslated unless the comparison is patched too).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" truncate mid-character in UTF-8 or multibyte custom codes. With one-byte codes they are safe but can still collide (Cavaleiro/Clérigo both become "C"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, same stroke weight, same shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
- **Compose at draw time when slots are scarce:** draw the base letter, then the accent (´ ` ^ ~ ¸) as a small overlay at a per-letter offset. Works well for DOS fonts with only a handful of free codes.
- **Accented capitals need headroom.** An 8px cell may clip É Ã Ô, and ç needs a descender row for the cedilla. Options, in order of preference:
  1. Shorten the capitals by one pixel in the whole font so accents fit.
  2. Squeeze the accent to one pixel high, or let it touch the letter.
  3. Raise the line height if the layout allows (and fix everything positioned from it; see below).
  4. Last resort: drop accents on capitals in ALL-CAPS UI only. Portuguese convention does not allow it in running text, and never for lowercase; if a project does it, document it on the release page and in the glossary.
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR).
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every planned letter in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans / PT Serif, Fira Sans all cover the full Portuguese set and the typographic punctuation.
- **Small pixel sizes:** drawing the extra glyphs by hand in the game's own style usually looks better than swapping the font. If a replacement is needed, check the license and the coverage; many pixel fonts are ASCII-only. GNU Unifont (OFL) covers everything at 8x16.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): rarely needed, but an option when an 8px font cannot hold accented capitals; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps).
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly.
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, descenders and the cedilla were clipped (HoMM6).

## Text expansion and layout
- **Portuguese running text is about 20–30% longer than English**, much more in short UI labels (IBM: +100–200% up to 10 characters). This, not encoding, is the main layout problem.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Abbreviations** for tight fields: Nív. (Nível), Máx., Mín., Qtd., and as house choices Pts., Atq., Def. Hit/magic points: PV / PM or the English HP / MP (common in pt-BR games); experience: XP (not Exp.; PE is a D&D coin). Abbreviations keep their accents (MS-BR). Keep each abbreviation in the glossary and use it everywhere, so the same word is never abbreviated two ways.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no gender. Reorder (adjective after noun: "Espada Longa") and give the parts gender/number tags so the template can agree (Beyond Divinity, Divine Divinity, SpellForce 2; see translation.md).

## Line breaking
- **Space-based wrapping usually just works.** No kinsoku rules and no inserted break spaces are needed.
- **Hyphens:** compounds and enclitic pronouns (guarda-chuva, dá-lo, encontrá-lo-ás) contain hyphens. The 1990 Agreement (Base XX 6.º) repeats the hyphen at the start of the next line when breaking there (guarda- / -chuva). Most engines don't do that, so the safest choice is to not break at hyphens at all; patch the wrap if it treats `-` as a break point.
- **Non-breaking spaces** (before units, after short words like "o", "a", "e") are optional polish; use U+00A0 or the engine's own glue character only if the font and wrap handle it.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines early (each accented letter counts as 2) and can split a character in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- Decimal comma in both variants. Thousands separator: dot in pt-BR (1.234,5). pt-PT uses a no-break space (U+00A0) and never a dot, and does not group four-digit numbers: 1234,5 but 12 345,5 (CLDR minimumGroupingDigits 2).
- Currency: R$ 1.234,56 (pt-BR), 1234,56 € (pt-PT), with a no-break space. Percent: 50% with no space in both (CLDR; the EU code writes "15 %").
- Units: pt-BR subtitles write 5km, 1h; pt-PT 6 km, 5 °C. Times: 18:30, or "18h30" in pt-PT prose.
- Ordinals: 1º / 1ª in pt-BR (the period is considered obsolete), 1.º / 1.ª and n.º in pt-PT (convention and legislation, not Agreement text).
- Dates: D/M/Y in both (03/04/1999 is 3 April); CLDR short date dd/MM/y (BR), dd/MM/yy (PT). Month and weekday names are lowercase (Agreement Base XIX).
