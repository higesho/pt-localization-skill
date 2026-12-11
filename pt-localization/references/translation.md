# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Portuguese.

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, gender/number tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, variant/Spanish/accent lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out_<variant>/; normalizes
postfix.py       postfix.tsv (shared), then postfix_br.tsv / postfix_pt.tsv; * and regex allowed
make_patch.py    patch blob, data files, TLK (one set per variant)
make_font.py     collect every character used (ã ç ê õ ª º « » “ ” —) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Choosing the variant
- **Decide pt-BR, pt-PT or both before translating.** A mixed text reads as an error, not as "neutral Portuguese".
- **Both from one source:** glossary columns `en | pt_br | pt_pt | note`, one style sheet per variant, outputs `out_br/` and `out_pt/`.
  - Translate each variant in its own pass, or adapt one into the other with a stronger model given the table below. Never by word substitution alone: você→tu changes verbs, possessives and clitics.
  - Then the variant postfix pass for vocabulary: whole-word, case- and plural-preserving (tela/telas → ecrã/ecrãs).
  - `fixes.json` values: a string (both) or `{"br": ..., "pt": ...}`.
  - Ship two packages or one with a variant switch; never mix them in one build.

| Concept | pt-BR | pt-PT |
|---|---|---|
| informal "you" | você tem, seu | tu tens, teu |
| progressive | estou fazendo | estou a fazer |
| clitic in plain clauses | me dá, se levanta | dá-me, levanta-se |
| screen | tela | ecrã |
| file | arquivo | ficheiro |
| save / load game | salvar / carregar | gravar, guardar / carregar |
| settings | Configurações | Definições |
| mouse | mouse | rato |
| team | time, equipe | equipa |
| user | usuário | utilizador |
| mobile / train / bus | celular / trem / ônibus | telemóvel / comboio / autocarro |
| fact / contact | fato / contato | facto / contacto (fato = suit) |
| 1990 Agreement spellings | recepção | receção |
| accents | gênero, Antônio, econômico | género, António, económico |
| girl | garota, moça | rapariga (vulgar in BR) |

## Register
- **Forms:** tu (close), você (BR default; can sound distant or rude in PT direct address), o senhor / a senhora (formal, 3rd-person verb), Vossa Majestade, vós (archaic plural, "vós sois": royalty, gods, oaths, old-style fantasy).
- **Decide per character in the character sheet:** address form toward the player, formality, quirks. pt-PT formal speech often drops the pronoun ("Deseja algo?").
- **An NPC addresses the player the same way in every line** unless the story changes it. Switching pronoun means switching every verb, possessive and clitic (tu tens / teu / te ↔ você tem / seu / o, lhe).
- pt-BR "seu" is ambiguous (your/his); use "dele/dela" when it matters. Plural "you" is vocês in both.

## Runtime-assembled text
- **Agreement with %s:** "%s está quebrado" fails for a feminine item (a espada está quebrada); articles (o/a/os/as) and adjectives follow the inserted noun.
- **Contractions break:** de+o=do, em+a=na, a+o=ao, a+a=à, por+o=pelo. "Você entrou em %s" cannot become "no castelo / na torre" without the gender.
- **Plurals:** "1 moedas". Use singular/plural keys if the engine has them, else "Moedas: %d".
- **Word order:** Long Sword → Espada Longa; Sword of Fire → Espada de Fogo; possessive 's → "de X" (Raistlin's Staff → Cajado de Raistlin). Name+noun concatenation must be reordered.
- **Capitalization** of item names mid-sentence: decide one style in the style sheet.
- **Strategies:** gender/number tags (`m/f/mp/fp`) in item and name tables with template variants (`{o}`, `{do}`, `{-o/-a}`) resolved at draw time; neutral phrasing ("Item obtido: Espada Longa"); article-free lists; whole-sentence keys rather than fragments.
- **Player gender:** cansado/cansada, bem-vindo/bem-vinda, obrigado/obrigada. Duplicate strings per gender token (like dialog/dialogF in BG/EE) or reword neutrally ("Que bom ver-te", "Tudo pronto?"). Party lines without a token stay neutral.

## Before translating
- **Glossary and per-variant style sheets** fixing each speaker's register (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Portuguese editions of tabletop rules, tie-in novels and earlier official releases for setting terms, per variant (Dungeon Lords).
  - Fan wikis (FoT, Elite), community translation mods (DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Portuguese runs ~20–30% longer than English; give the translator each string's max width or bytes. Accents are 1 byte in CP1252/CP850, 2 in UTF-8.
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere: FOR/DES/CON/INT/SAB/CAR, PV, CA, Nv., Qtd.
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
- **Hotkeys:** reassign from the translated label's letters (Sair → S, Opções → O), unique per menu, never accented letters (Ç, Ã are not typable keys), mark the key in the label. Hard-coded keys are shown: "[Q] Sair". Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = prato, not armadura de placas).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Accented folder names add path bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a Portuguese→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and Portuguese, case- and accent-insensitive. Otherwise show the keyword: "o prefeito (MAYOR)" plus "type the answer in English".
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (BR L/N/S/O, PT E/N/S/O), Space (espaço sideral vs key), Save → "Salvar" also means rescue, Open → "Aberto" (shop sign) vs "Abrir", "OK" → "Normal". Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge); shared lines get neutral register (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** accents added or dropped (Hexplore dropped é); names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No quotation marks the English lacks (SpellForce).
- **"it"** → ele/ela by the Portuguese noun (a espada → ela), not English.
- **Portuguese-specific:**
  - False friends: actually ≠ atualmente (na verdade), eventually ≠ eventualmente (por fim), pretend ≠ pretender (fingir), library ≠ livraria (biblioteca), realize ≠ realizar (perceber), push ≠ puxar (empurrar: breaks lever puzzles).
  - Anglicisms and calques ("é suposto ele"), English Title Case on every word.
  - pt-BR and pt-PT mixed; models drift toward pt-BR (gerund, você) in pt-PT output.
  - Drift into Spanish: y, pero, muy, ñ, también, usted, hechizo, -ción.
  - tu and você mixed within one speaker; over-literal idioms.
  - Missing accents (voce, nao) usually mean an ASCII fallback in the pipeline; fix the encoding step.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / NOACCENT / MOJIBAKE / NO_GLYPH (SpellForce 2).
- **Lints:** variant, Spanish, false friends, agreement vs sheet (lists in [review.md](review.md)); name_scan.py, glosscheck.py for spelling variants.
- **English left / missed extraction:** scan_gap.py, cache_scan.py.
- **Overflow:** texttest.py (every string through width, wrap, draw); reject over-long output.
- **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_<variant>.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Break at punctuation or before conjunctions/prepositions, never between article and noun. About 2 lines of ~42 characters, ~17 characters per second.

## Review builds (for helpers)
- F12 toggles English/Portuguese and shows bilingual-table IDs (MOO2, BaA). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B e C" only when every item is translated.** Passing capitalized words as names turned "Save and Quit" into "Save, Quit".
