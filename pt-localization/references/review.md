# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Portuguese.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Portuguese the damage is larger: a wrong gender changes every self-referring adjective (cansado/cansada, obrigado/obrigada), and a wrong address form changes every verb and possessive.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (tu / você / o senhor / vós), own formality, quirks. No gendered self-agreement and no coarse slang or vós for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "armadura de placas" (should be prato), general-goods Scales as "escamas" (balança), Divine Host as "anfitrião" or "host" (hoste).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = virotes vs raios). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Dragão"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Maga Pryss" is fine; "Maga das Bugigangas" loses the name). The sheet decides mago/maga.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```
- **Two variants:** if each variant was translated separately, review both fully. If one was adapted from the other, review the base fully, then review the adaptation diff (lines that differ beyond table substitutions) plus the variant lint.

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (PT examples), including the address form and self-agreement actually used
- **Glossary job:** per term:
  - English, current translation (per variant)
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / PT, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown gender).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "pt"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / agreement / variant
  - `pt`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, variant lint, missing accents.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / agreement / variant: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Portuguese (`Note:` lines and post-checks)
- **Variant lint, pt-PT words in pt-BR text:** ecrã, ficheiro, utilizador, equipa (noun only: "equipa" is also the verb equipar in pt-BR, common in RPGs), telemóvel, comboio, autocarro, facto, contacto, receção, género, António, rapariga; "estar a + infinitive" (`\b(estou|estás|está|estamos|estão|estava|estavam|ando|anda|fica)\s+a\s+\w+[aei]r\b`); tu-verb forms (tens, estás, podes, queres, és) where the sheet says você. "rato" only in UI strings (it is also the animal).
- **Variant lint, pt-BR words in pt-PT text:** tela (but "tela" = painting canvas in pt-PT), arquivo, usuário, time (team), celular, trem, ônibus, fato (fact; "fato" = suit in pt-PT), contato, recepção, gênero, econômico, Antônio, Configurações; gerund after estar/andar/ficar (`\b(estou|estás|está|estamos|estão|estava|estavam|anda|fica)\s+\w+ndo\b`, minus quando/mundo/segundo/fundo; an adverbial gerund such as "Abrindo a porta, viu…" is correct in pt-PT); sentence-initial clitic (`^(Me|Te|Lhe|Nos|Vos)\s`: "Se" is excluded because it is usually "if"); você in direct address where the sheet says tu or o senhor.
- **Spanish contamination:** standalone y, pero, muy, ñ, ¿ ¡, también, usted, hechizo, ahora, "el"/"los" as articles (not after a hyphen: fazê-los, El-Rei), -ción. Skip tokens and variables (y as a coordinate).
- **False-friend pairs** (EN word → PT word in the same unit): actually/atualmente, eventually/eventualmente, pretend/pretend-, library/livraria, realize/realiz- (review only: "realizar um sonho" is fine), push/pux-, parents/parentes, sensible/sensível.
- **Missing accents:** voce, nao, entao, tambem, possivel, -cao, -coes, -ao for -ão (excluding the contraction ao/aos). Many hits mean an ASCII fallback in the encoding or font step; fix the pipeline, not the lines.
- **Agreement vs sheet:** female speaker with masculine self-agreement ("Obrigado", "Estou cansado", "Sou grato") or the reverse; tu and você in one speaker's lines; %s followed by a gendered adjective or preceded by a fused article (do/da/dos/das/no/na/nos/nas/ao/aos/à/às/pelo/pela/num/numa/dum/duma %s).
- **Spelling standard:** if the style sheet chose post-1990 spelling, flag pre-Agreement forms: pt-PT acção, óptimo, actual, direcção; pt-BR idéia, vôo, freqüente. Some Portuguese publishers still reject the Agreement, so record which spelling the title uses.
- **Length and abbreviations:** same abbreviation for the same term everywhere (FOR, not FRÇ in one screen); counts of each spelling variant of a name or term.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to PT.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "Solicita-se Acelerar" (spell name); "So I gathered" (so it seems) → "Então eu reuni"; "more than one space" (two or more squares) → "uma casa ou mais".
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → "deve ser ..."; "You can't return" → "Não precisas de voltar".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "rola os olhos" (revira os olhos).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "Falcão!".
  - **False friends**, and **"it" given the English gender** instead of the Portuguese noun's (a espada → ela).
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every pronoun, verb form, possessive and clitic in the line (tu tens / teu / te ↔ você tem / seu / o, lhe).
- Do not "fix" forms that are correct in the target variant (gravar, ecrã in pt-PT; salvar, tela in pt-BR).
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young female ghost another ghost's archaic vós).
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for adding an article or gender ending to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- "Corrections" that turn one variant into the other (a reviewer changing ecrã to tela in pt-PT text).
- Reviewer Portuguese that reads unnaturally. Where English leaves gender or relation open (cousin, friend, sibling, singular they), decide in Portuguese, record it in the sheet, and rewrite the line by hand.
