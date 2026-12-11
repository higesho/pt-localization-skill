# Portuguese reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items marked *unverified* are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Portuguese a Brazilian or Portuguese player expects: grammatical gender, the speaker's own forms, the address forms of the setting. Inclusive-language guidance in vendor style guides (rewording to avoid gender, slash forms, neopronouns) is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender.

**Corporate style guides are not the culture.** MS-* and NF-* describe Microsoft's and Netflix's house styles. Real usage can differ: Microsoft's pt-PT software style avoids tu, while pt-PT games and PlayStation address the player with tu. The default is what speakers actually read and write: games published in Brazil or Portugal, platform UIs, books and comics, player communities, dictionaries and language bodies. Corporate rules are listed below as such; use them where they match real usage or when the game itself is software-like UI.

## Sources
| Short | Source |
|---|---|
| MS-BR | Microsoft Portuguese (Brazil) Localization Style Guide — https://aka.ms/portuguese-brazil-styleguide |
| MS-PT | Microsoft Portuguese (Portugal) Localization Style Guide — https://aka.ms/portuguese-portugal-styleguide |
| NF-BR | Netflix Portuguese (Brazil) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215600497 |
| NF-PT | Netflix Portuguese (EMEA) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/216787938 |
| NF-GEN | Netflix Timed Text Style Guide: General Requirements — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617 |
| EU | EU Interinstitutional Style Guide, Portuguese section 10 — https://style-guide.europa.eu/pt |
| AO90 | 1990 Orthographic Agreement, Decreto 6.583/2008 annex — https://www.planalto.gov.br/ccivil_03/_ato2007-2010/2008/decreto/d6583.htm |
| CLDR | Unicode CLDR JSON (cldr-numbers/misc/dates-full, pt and pt-PT) — https://github.com/unicode-org/cldr-json ; plural rules — https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html |
| CP | Unicode mapping tables — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/PC/ (CP437, CP850, CP860), .../WINDOWS/CP1252.TXT |
| IBM | IBM globalization: text expansion — https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_72/nls/rbagstextdatatransdesign.htm |
| ICU | ICU MessageFormat — https://unicode-org.github.io/icu/userguide/format_parse/messages/ |
| MOZ | Mozilla localization best practices — https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html |
| CIB | Ciberdúvidas, ordinals — https://ciberduvidas.iscte-iul.pt/artigos/rubricas/controversias/o-uso-do-ponto-nos-ordinais/3419 |
| PRI | Priberam dictionary — https://dicionario.priberam.org/ |
| STEAM | Steam client strings, steamui_brazilian/portuguese.txt — https://github.com/SteamDatabase/SteamTracking |
| PS | PlayStation support pages, /pt-br/ and /pt-pt/ — https://www.playstation.com/pt-pt/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| MC | Minecraft Java 1.21.4 pt_br.json / pt_pt.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth pt.po / pt_BR.po (community) — https://github.com/wesnoth/wesnoth |
| DND | Wizards D&D pt-BR glossary (2022) — https://media.wizards.com/2022/dnd/downloads/DnD_glossary_printable_PT-BR.pdf ; adventure with stat blocks — https://media.wizards.com/2022/dnd/downloads/dnd_encounter_drownedsailors_PT.pdf |
| FVTT | Foundry VTT D&D 5e pt-BR module (community, follows the 2022 Wizards terms) — https://gitlab.com/fvtt-brasil/dnd5e |

Reference dictionaries: pt-PT Infopédia, Priberam, Portal da Língua Portuguesa (VOP), Ciberdúvidas; pt-BR Houaiss, Michaelis, ABL VOLP.

## Variants and spelling
- AO90 in force: Brazil mandatory since 1 Jan 2016 (Decreto 7.875/2012); Portugal in schools from 2011/12, government from 2012, transition ended 2015, no sanctions outside schools. Some publishers in Portugal still use the old spelling.
- AO90 keeps double spellings where pronunciation differs: facto/fato, recepção/receção (Base IV 1c); género/gênero, António/Antônio, académico/acadêmico (Base XI 3). contacto/contato is a pronunciation difference, not an AO double form.
- Lowercase month, weekday and season names (AO90 Base XIX 1 b); before 1990 pt-PT capitalized months. The diaeresis is gone except in foreign names and their derivatives (Base XIV).
- Hyphen at a line break is repeated at the start of the next line (AO90 Base XX 6.º): ex- / -alferes.
- "rapariga" = prostitute is a Brazilian regional sense (PRI).
- Progressive: pt-BR estar + gerund; pt-PT estar a + infinitive (some PT regions also use the gerund). MS-BR warns against "gerundismo" (estaremos chegando → chegaremos).
- Clitics: pt-BR places them before the verb almost everywhere; pt-PT after the verb in plain clauses and before it after não, que, wh-words and some adverbs; mesoclisis (dir-te-ei) survives in formal pt-PT.
- Address: MS-BR addresses the user as você; MS-PT avoids você and uses a pronoun-less 3rd-person verb ("Não pode fechar…", "Tem de…"). Game and platform UI in pt-PT uses tu ("Podes guardar…" PS; "Prime Enter para ativares" MC). Netflix BR accepts both você and tu in dialogue; né/pra/tá only in very informal speech.

## UI conventions (MS-BR, MS-PT)
- Capitalization: UI labels follow the source (MS-PT capitalizes every word when one English word becomes several: "Guardar Como"); error messages and sentences use sentence case; lowercase after a colon.
- pt-PT verb forms: infinitive for commands and buttons (Abrir ficheiro), imperative for instructions (Abra o ficheiro…), a + infinitive for progress (A imprimir…).
- Errors: "Falha ao + infinitive" (both), "Não é possível + infinitive" (BR), "Erro ao + infinitive" (PT); no Please/Sorry.
- Access keys: no accented letters in either variant.
- Placeholders: find out what replaces each one before translating (MS-PT); put the article before a product-name placeholder and watch de + article contractions (MS-BR).

## Runtime text (ICU, MOZ, CLDR)
- Do not build sentences from fragments; document what each variable holds; put `select` (gender) outermost and `plural` inside, with a complete sentence in every branch.
- CLDR plurals: pt (Brazil) "one" = 0 and 1 (and 1.5); pt-PT "one" = exactly 1. Both have "many" for exact millions ("1 milhão de dias"). Ordinal plural category: "other" only.

## Text expansion
- IBM (space to allow): ≤10 characters +100–200%; 11–20 +80–100%; 21–30 +60–80%; 31–50 +40–60%; 51–70 +31–40%; >70 +30%.
- Vendors for Portuguese: about 25–30% (AppTweak, Transifex, LocalizeDirect "up to 30%"). Measure your own corpus.

## Encodings (CP, MS-DOS 6.22 country table)
| Code page | Missing Portuguese letters |
|---|---|
| CP437 | ã õ Á À Â Ã Ê Í Ó Ô Õ Ú (has É Ç, ª º « ») |
| CP850 | none (replaces some box-drawing and Greek/math glyphs) |
| CP860 | none (keeps all CP437 box-drawing; MS-DOS: Portugal, not Brazil) |
| cp1252 | none; “ ” — … at 93 94 97 85 |
| ISO-8859-1 / -15 | none; no “ ” — … (80–9F are controls) |
| Mac Roman | none |
- MS-DOS 6.22: Brazil (055) code pages 850 and 437; Portugal (351) 850 and 860.
- Windows LCIDs: pt 0x0016, pt-BR 0x0416, pt-PT 0x0816.
- Keyboards: Brazil ABNT2 (KLID 00010416) and Portugal (00000816) have a ç key where US has `;` and dead keys ´ ` ~ ^ ¨. Games reading raw scancodes never see composed letters; only WM_CHAR or DOS `KEYB BR` / `KEYB PO` produce á or ç.

## Locale formats (CLDR unless noted)
| Item | pt-BR | pt-PT |
|---|---|---|
| Number | 1.234,5 | 1234,5 / 12 345,5 (U+00A0; no grouping for 4 digits; never a dot — NF-PT, EU) |
| Currency | R$ 1.234,56 | 1234,56 € |
| Percent | 50% | 50% (EU writes 15 %) |
| Short date | dd/MM/y | dd/MM/yy |
| Long date | 5 de dezembro de 2026 | same |
| Time | 18:30 | 18:30; prose 18h30, às 5h50 |
| Ordinals | 1º, 1ª (period obsolete: CIB, Brazilian Senate manual) | 1.º, 1.ª, n.º (convention and legislation: CIB, MS-PT, EU) |
| Quotes | “ ” then ‘ ’ (CLDR, NF-BR) | « » then “ ” then ‘ ’ (CLDR, EU); NF-PT " " then ' '; MS-PT “ ” |
| Units (subtitles) | 5km, 1h, 3% | 6 km, 5 °C |

## Subtitles (NF-BR, NF-PT, NF-GEN)
- At most 2 lines of 42 characters; one line unless over 42; bottom-heavy when there is a choice.
- Reading speed: adults 17 characters/second, children 13 (SDH 20 / 17). Duration 5/6 s to 7 s.
- Never split article/noun, noun/adjective, first/last name, verb/auxiliary/pronoun/negation; pt-BR also a prepositional verb from its preposition.
- Dual speakers: "- " at each line start. One … character; no ellipsis when a sentence just continues. Italics for off-scene voices (phone, radio, AI, narration, inner voice, lyrics), not for off-camera speakers.
- Numbers in dialogue: one to ten in words, numerals above; spell out a number that starts a sentence.

## Game terms
| English | pt-BR | pt-PT | Source |
|---|---|---|---|
| Settings | Configurações | Definições | STEAM, PS |
| Options | Opções | Opções | STEAM, MC |
| Controls | Controles | Controlos | MC |
| Continue | Continuar | Continuar | STEAM, MC, WES |
| Save | Salvar | Guardar | MC, WES, MS |
| Saved data | Dados salvos | Dados guardados | PS |
| Save Game | Salvar o Jogo | Guardar a Partida | WES |
| Load / Loading… | Carregar / Carregando… | Carregar / A carregar… | MC |
| Quit Game / Back to Game | Sair do jogo / Voltar ao jogo | same | MC, WES |
| Delete | Excluir (Apagar, Remover) | Eliminar | STEAM, PS, MC |
| Upload / Download | Enviar, Fazer upload / Baixar | Carregar, Enviar / Transferir | PS, STEAM |
| Screenshot | Captura de tela | Captura de ecrã | STEAM, MC |
| Mouse / Controller / Console | mouse / Controle / o console | rato / Comando / a consola | MC, STEAM, PS |
| Achievements | Conquistas | Proezas | STEAM |
| Inventory | Inventário | Inventário | STEAM, MC |
| Max Health / Experience level | Vida máxima / Nível de experiência | same | MC |
| HP / XP / Lvl | often kept in English | PV / XP / Nível | WES (community) |

**D&D 5e (pt-BR only; no official pt-PT edition):** Pontos de Vida (PV), Classe de Armadura (CA), Dados de Vida, Salvaguarda (also "teste de resistência"), Teste de atributo, Bônus de Proficiência, Espaço de Magia, Truque, Nível de Desafio (ND), CD; Força, Destreza, Constituição, Inteligência, Sabedoria, Carisma (FOR DES CON INT SAB CAR); Ordeiro e bom / Neutro e bom / Caótico e bom; Pequenino (Halfling); Guerreiro, Clérigo, Paladino, Ladino, Mago; coins PC/PP/PE/PO/PL (DND, FVTT). Ranger = Guardião, Warlock = Bruxo, Sorcerer = Feiticeiro come from the community module only. Wizards ended Portuguese releases in 2024; Galápagos holds the licence again from 2025, and its older terms (Leal e Bom, Halfling, Patrulheiro, Teste de Resistência) are unverified here.

## False friends
Confirmed in Brazilian teaching material (todamateria.com.br, UFRN IMD): actually, eventually, pretend, library, college, push, parents, sensible. realize/realizar is only partly false ("realizar um sonho" is right).

## Not yet confirmed by a source checked here
celular/telemóvel, trem/comboio, ônibus/autocarro, time (team), vós for archaic or royal speech, compass letters L/O (BR) vs E/O (PT), the abbreviations Atq., Def., Pts., PM.
