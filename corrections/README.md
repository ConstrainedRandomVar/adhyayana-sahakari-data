# Corrections

Text corrections collected while building the adhyayana-sahakārī reading site. Every file is a UTF-8 TSV with the same seven
columns:

| column | meaning |
|---|---|
| `text` | the work (and commentary) |
| `layer` | which layer, and **whose digital text or print** is being corrected |
| `location` | ref in our numbering, plus the source's own block/unit id or page where known (`AS …` = advaitaśārada block id) |
| `original` | the reading as it stands in that digital text or print (private-use glyphs shown as `[U+XXXX]`) |
| `corrected` | the corrected reading |
| `witness` | what establishes it (print + page, a second edition, internal evidence…) |
| `note` | reasoning, flags, context |

**Important — what the advaitaśārada sets are.** The files named `*_advaitasharada.tsv` correct the **digital text** on
advaitasharada.sringeri.net (which other readers, including Sri Tamal Maharaj's, also use). The Mahesh Research Institute (MRI,
Dakshinamurti Math) print of the Upaniṣadbhāṣyam and Bhāṣyavārttika is the **witness** — these are not errors in the MRI print.
Only readings a printed edition (or, where stated, clear internal evidence) confirms are listed.

## Files

The **rows** column is counted from the files themselves each time the export runs — don't edit it by hand.

| file | corrects | rows | how established |
|---|---|---|---|
| `anandagiri-tika_advaitasharada.tsv` | Ānandagiri's ṭīkā on the Māṇḍūkya(-kārikā) and Bṛhadāraṇyaka bhāṣyas — advaitaśārada digital text | 629 (Māṇḍūkya 217, Bṛhad 412); 30 located by note, 2 digitisation defects | candidates from a word-by-word reading (machine + review); each confirmed in the MRI print (volume/page given). Some are located by note because the same note recurs; the digitisation defects are Latin letters inside a word |
| `vartika-brhadaranyaka_advaitasharada.tsv` | Sureśvara's Bṛhadāraṇyaka-bhāṣya-vārttika — advaitaśārada digital text | 983 = 12 verse restorations + 971 words (229 स्र font-mapping errors; 742 marked as misprints in Tamal Maharaj's word data: tier A 550, tier B 178, read on the scans 14) | verses: missing/broken verses restored from the MRI and Ānandāśrama prints. Words: (a) स्र written for स्त्र/स्न (once for स) — font-mapping errors, each located in the MRI and Ānandāśrama OCR, or, where neither OCR has the word, decided by word formation; (b) words that Sri Tamal Maharaj's word data marks as misprints, fixed where both prints read the same different word (tier A), where the MRI reading rejoins his own padaccheda (tier B), or as read on the MRI and Ānandāśrama scans |
| `vartika-brhadaranyaka_flags-where-print-agrees.tsv` | (not a correction) | 188 | words his word data marks as misprints where **both prints read exactly as the digital text** — offered as information; the text is left as printed |
| `nyayanirnaya_advaitasharada.tsv` | Ānandagiri's Nyāyanirṇaya on the Brahmasūtra-bhāṣya — advaitaśārada digital text | 27 = 5 edition misprints + 17 akṣaras with two vowel signs + 4 decomposed-vowel encodings (summary rows) + 1 duplicated run | edition misprints (witness: Tamal Maharaj's word data, which reads the intended form); akṣaras carrying two vowel signs; decomposed-vowel encodings (one summary row per encoding, with its count); a duplicated run of notes |
| `purnanandi_advaitasharada.tsv` | Pūrṇānandī on the Ratnaprabhā — advaitaśārada digital text | 1 | his word data marks it मुद्रणदोषः; the commentary's own wording a few lines earlier |
| `bhasya-text_advaitasharada.tsv` | Śaṅkara-bhāṣya text (Upaniṣads, Bhagavad-gītā, Brahmasūtra) — advaitaśārada digital text, as carried into the Zenodo deposit | 158 (Chāndogya 56, Bṛhad 44, BS 18, Māṇḍūkya 13, Taittirīya 8, Muṇḍaka 6, Kena 4, Praśna 4, Kaṭha 2, Gītā 2, Aitareya 1); 10 private-use glyphs; **1 inferred from grammar, not yet print-checked** (BS 1.3.32) | typos, stray spaces and broken words, each checked against a print (MRI Upaniṣadbhāṣyam; for the Gītā, the Gita Supersite) or witnessed by another e-text; also un-converted private-use font glyphs in the BS bhāṣya. A reading whose witness column says INFERRED is inferred from grammar and not yet print-checked |
| `zenodo-deposit.tsv` | *A Word-Level Digital Reader of the Prasthānatrayī with Śaṅkara's Bhāṣya* (Zenodo) — word dictionary | 255 = 251 field rows correcting 126 words (grammar 119, padaccheda 104, meaning 28) + 4 suggestion rows (4 words) | corrections to entries wrong at EVERY occurrence of the word (a one-passage correction is in `zenodo-deposit_occurrence.tsv`), each with its witness — e.g. a reversed savarṇa-dīrgha split (Kaṭha 1.2.9); cards the homograph check found wrong everywhere — त्री (Vedic त्रीणि, 6.1.70), दैव्याः (stem दैवी), एषणे (fem. dual), विराजः (masc.), कर्मकृतो (क्त), अर्चिषः (fem.); Taittirīya 1.4.3 वसीयसः / वस्यसः are पञ्चमी, the standard of comparison with श्रेयान् (2.3.42 पञ्चमी विभक्ते — Śaṅkara glosses वसुतराद्वसुमत्तराद्वा); वेद / आह labelled लट् (3.4.83 / 3.4.84); compounds the deposit split into two words (अशनायापिपासे, प्राणापानौ, पुण्यापुण्ये, क्षराक्षरौ …) and the padaccheda/grammar of other split compounds, each read in context. The suggestions are judgment calls (a samāsa type named for a non-compound) |
| `zenodo-deposit_mula.tsv` | the same deposit — the **mūla**: its word data (prasthan-words-*.json: padaccheda `p`, printed token `w`, grammar `g`) and the verse text it carries from advaitaśārada | 212 = 17 verse-text emendations + 195 word-data field rows on 152 words (padaccheda 114, grammar 56, printed token 24, meaning 1) | each corrected padaccheda rejoins (sandhi) to exactly the printed word — it never changes the text; where a split was doubtful, Śaṅkara's bhāṣya decides. Verse emendations: evident typos or broken words in advaitaśārada's mūla (e.g. Gītā 2.54 पृभाषेत → प्रभाषेत, Kaṭha 1.3.12 त्वग्न्यया → त्वग्र्यया, Taittirīya words split by a space, Bṛhadāraṇyaka 5.10.1 विजिहिते → विजिहीते, Gītā 7.12 तमसाश्च → तामसाश्च), each with its witness (the bhāṣya's own reading, other e-texts). The deposit's convention of giving non-final compound members as base stems (महत्-, अर्चिस्-) is kept |
| `zenodo-deposit_occurrence.tsv` | the same deposit — the bhāṣya word dictionary, for ONE passage | 4,019 field rows on 2,492 passages (grammar 2,471, meaning 1,546, padaccheda 2) | the dictionary is keyed by spelling, so a homograph carries one analysis everywhere; these passages need the other reading — e.g. Gītā-bhāṣya ते where Śaṅkara re-quotes the verse's ते (युष्मद्, glossed तव / तुभ्यम्), not तद् 'they'; स्मार्ते (dual, not locative) in Chāndogya 7.7.1 and BS 4.2.21. Since 2026-11-09 also the homograph check over every bhāṣya passage (and the Ratnaprabhā, Madhusūdanī, Śrīdharī, Vanamālā, Brahmatattvaprakāśikā and Anubhūtiprakāśa word data): मे, नः, मा, नाम, वेद, -इनः, plural -आ, dual -ए … — verb labels follow 3.4.83 / 3.4.84 (वेद, आह are लट् with णल्-endings); the `witness` column says how each was settled (the commentator's own gloss, the verse word it quotes, or a model reading of the sentence checked by an independent review) |
| `zenodo-deposit_samasa-type.tsv` | the same deposit's word dictionary — the samāsa type in field `g` | 438 suggestions (274 judged in context by a model; 164 also given a blind second review) | words whose single samāsa tag disagrees with our reading of the word in its context (e.g. a bahuvrīhi qualifying a noun, tagged ṣaṣṭhī-tatpuruṣa). Found while checking our grammar-practice answer keys against our word cards; each judged in context by a model, sūtras checked against the Kāśikā, sample-read by us. **Suggestions, not error claims; not print-verified.** Composite tags (बहुव्रीहि-तत्पुरुष, X-गर्भ, X/Y) are left out — they turned out to be consistent with our analyses |
| `citations_advaitasharada.tsv` | citation references in the advaitaśārada bhāṣyas (Upaniṣads, Gītā, BS), Ānandagiri ṭīkās, VC vyākhyā | 107 | the quoted words are absent at the printed reference and found, uniquely, at the corrected one. (The list as first published, 2026-10-25, was sent to advaitaśārada.) The source list also notes that AS numbers Muṇḍaka 2.2 differently in its mūla and in its citations |
| `vivekacudamani-vyakhya_advaitasharada.tsv` | Candraśekhara Bhāratī's Vivekacūḍāmaṇi vyākhyā — advaitaśārada digital text | 167 | checked against a scan of the 1952 Śṛṅgeri printing; quotations also against their source texts. (Already sent to advaitaśārada.) |
| `bhashyarkaprakasha_dakshinamurti-math-pdf.tsv` | Bhāṣyārkaprakāśa — the text layer of the Dakshinamurti Math PDF | 2 = 1 glyph mis-map + 1 citation reference | a legacy-font glyph mis-map, checked against the printed page (the print itself is right); a citation reference corrected against the Brahmasūtra mūla (the PDF prints ४-२-११ for ४-२-२१) |
| `gita-supersite.tsv` | Dhanapati's Bhāṣyotkarṣadīpikā and Nīlakaṇṭha's Bhāvadīpa — Gita Supersite (IIT Kanpur) e-text | 3,900 = 3,859 typos read on the print (Dhanapati 3,726, Nīlakaṇṭha 133) + 41 encodings (Dhanapati 27, Nīlakaṇṭha 14) | typos in the e-text, each read on the scan of the Nirṇayasāgara 1936 print (ed. Pansikar; the archive.org leaf is given) — for Nīlakaṇṭha also the Mahābhārata print (Bhīṣmaparvan); a second pass (2026-11-27) with stricter rules on words with two or three possible readings withdrew the rows it no longer accepts. Encodings: ॄ written as ृ + nukta (the same encoding occurs in other Supersite commentaries) |
| `brahmatattvaprakashika_tss-print.tsv` | Brahmatattvaprakāśikā — the Trivandrum Sanskrit Series no. 7 print (1909) | 86 (12 marked uncertain) | editorial corrections of printer's errors in our edition of this text; the printed form is kept in the note on our site |
| `vartikasara_publisher-errata.tsv` | Bṛhadāraṇyaka-vārttikasāra — Chowkhamba 1915 print | 36 (29 applied, 2 already correct, 5 not located) | the publisher's own शुद्धिपत्रम्, transcribed, with whether each was applied in our text (applied / already correct / not located) |
| `taittiriya-bhasya_readings-vs-mri.tsv` | (not a correction) Taittirīya-bhāṣya — advaitaśārada digital text vs the reading the Vanamālā quotes | 16 | पाठभेद: the Vanamālā's pratīka (with the MRI print, where noted) quotes a reading the digital bhāṣya does not print. We keep the digital bhāṣya as it is |
| `rkmvu-word-data.tsv` | Sri Tamal Maharaj's word data for the commentaries (rkmvu Vedānta reader) — word glosses | 27 = Vanamālā 20 + Taittirīya 1.4.3 4 (Ānandagiri 2, vārttika 2) + Gītā Ānandagiri 2 + other 1 | Taittirīya 1.4.3: Ānandagiri «…तस्माद्वसीयसः» and the Taittirīya-vārttika «वसीयसो» read the mūla's वस्यसः/वसीयसः as षष्ठी; it is पञ्चमी (comparison with श्रेयान्, 2.3.42). Vanamālā: the word cards of the pratīkas corrected in `slips-in-rkmvu-etexts.tsv` (grammar, meaning and पद split for the corrected form; MRI print, scan-checked) |
| `slips-in-rkmvu-etexts.tsv` | Sri Tamal Maharaj's own e-texts (Pañcadaśī and its Padadīpikā; Vanamālā — the Pañcadaśī rows are kept although our Pañcadaśī data is left out of this release, because they correct his text) | 23 (Vanamālā 11, Pañcadaśī mūla 6, Padadīpikā 6; the Vanamālā rows = 9 pratīka slips + 2 private-use characters) | offered with thanks — slips noticed while using his texts, each with our witness (the Moḍak edition of the Pañcadaśī; the MRI print) |

## Not included

- **Our own OCR corrections** (VC vyākhyā scan, Vārttikasāra, Brahmatattvaprakāśikā, Śaṅkarānandī, AB/SD/PD ṭīkās): these fix our
  transcription, not anyone else's text. (The VC items relevant to advaitaśārada are in the vyākhyā file above.)
- **Unconfirmed suspicions**: 181 in the two Ānandagiri ṭīkās (49 Māṇḍūkya, 132 Bṛhad) await a scan check; BS bhāṣya 2.2.41
  `परिच्छिद्येेतेत` awaits a print check.
- **Pañcadaśī**: our three-way comparison (our mūla · Tamal Maharaj's e-text · Moḍak OCR) is still under review (chapters 1–5 ruled).
  Only the slips already ruled are listed. The ṭīkā collation for chapters 12–15 is raw and unadjudicated. The same व/त confusion
  as in the slips file recurs elsewhere in the Padadīpikā e-text (e.g. व्याज्यत्व in ch. 4 and 6), but those were not print-checked.

## Regenerate

```
node work/share-tamal/export/gen_corrections.js [outDir]   # in our (private) pipeline repository
```

(reads the correction files of the adhyayana-sahakārī build; writes only into `outDir`).
