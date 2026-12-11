# pt-localization — Portuguese game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Portuguese translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files). It covers Brazilian Portuguese (pt-BR) and European Portuguese (pt-PT) equally.

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for Portuguese: accented characters, 20–35% text expansion, gender/number agreement and contractions in runtime-assembled text, pt-BR/pt-PT differences, and register (tu/você).

*Um guia (em inglês, com exemplos em português) para criar patches de tradução para português, do Brasil e de Portugal, de jogos de PC em inglês.*

## Contents

| File | What it covers |
|---|---|
| `pt-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Accented character sets and code pages, adding glyphs to game fonts, what the game's own text code breaks, text expansion and layout, line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, pt-BR vs pt-PT, register, grammar of assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, agreement and variant checks, what not to apply |
| `references/portuguese-notes.md` | Sourced facts: pt-BR/pt-PT differences, Microsoft/Netflix style rules, game and D&D terms, CLDR formats, code pages, keyboards |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `pt-localization/references/`.)

## Usage

- **Claude Code**: put the `pt-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Portuguese".
- **Claude apps (claude.ai etc.)**: zip the `pt-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_pt/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
