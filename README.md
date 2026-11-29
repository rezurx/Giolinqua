# Giolinqua

Giolinqua is a constructed language created by Gio Marron in 2023. It is a bridge between the Germanic languages (English, German) and the Romance languages (Spanish, French, Italian), simplified the way a creole simplifies its parents. It has no grammatical gender, its verbs never change for person, and its dictionary holds more than 10,000 words.

It is free of the history and irregularities of a natural language, which makes it quick to learn. It also suits fiction: a film, game or novel that needs a believable future tongue can use it as it stands.

**Website:** the [Giolinqua Language Guide](https://rezurx.github.io/Giolinqua/) explains the language and has a searchable dictionary.

## The language in one minute

- Word order is subject, verb, object. Adjectives go before the noun.
- No gender. Articles: `lu` (the), `los` (the, plural), `nu` (a), `nos` (some).
- Pronouns: `yo` (I), `tu` (you), `ol` (they: anyone or anything, one or many), `nos` (we), `vos` (you all).
- Verbs do not change for person. The past adds `-ba`, the future adds `-fa`.
- The plural adds `-s`. Negation is `non` before the verb.
- Five special letters: Ç Ñ Ø Ü ß.
- Certain consonant clusters are broken by an inserted `e`. This gives the language its sound: `genete` (people), `woreda` (word), `alete` (high).

| Giolinqua | English |
|---|---|
| Yo es felice. | I am happy. |
| Lu niño kome pan e formatge. | The child eats bread and cheese. |
| Mi matre kanta-ba. | My mother sang. |
| Nos va-fa al mar. | We will go to the sea. |
| Yo non vole kafe. | I do not want coffee. |
| Ol vide nos. | They see us. |

A few words: `casa` (house), `aqua` (water), `libro` (book), `kaufa` (buy), `weter` (weather), `hügel` (hill), `amiko` (friend), `gracie` (thanks).

## A sample

From the Tower of Babel, after Genesis 11:

> Lu total tera habiba un lingua e los samas woredas.
> Lu genete veni-ba del orienete, trova-ba nu plano e vive-ba dar.

*The whole earth had one language and the same words. The people came from the east, found a plain and lived there.*

The full text, and Aesop's "The North Wind and the Sun", are in [texts/sample-texts.md](texts/sample-texts.md).

## What is here

| File | What it is |
|---|---|
| [canonical_dictionary.jsonl](canonical_dictionary.jsonl) | The dictionary: 10,028 entries, one JSON object per line |
| [docs/grammar.md](docs/grammar.md) | The grammar |
| [docs/pronunciation.md](docs/pronunciation.md) | Alphabet, sounds, spelling, stress and the inserted vowel |
| [docs/word-building.md](docs/word-building.md) | How new words are made: sources, affixes, compounds |
| [docs/translating.md](docs/translating.md) | How to translate into Giolinqua |
| [texts/sample-texts.md](texts/sample-texts.md) | Two texts with line-by-line English |
| `index.html`, `dictionary.json` | The website and the compact word list it loads |

## The dictionary

Each entry is one line of JSON:

```json
{"lemma": "kaufa", "pos": "Verb", "pronunciation": "/kaufa/", "definition": "Buy",
 "category": "Actions", "example_giolinqua": "Yo kaufa pan al merekato.",
 "example_english": "I buy bread at the market.", "source": "rework_batch_1",
 "notes": "Germanic: kaufen", "status": "APPROVED"}
```

- `lemma` is the word. Verbs are listed as roots (`parla`, `kome`), never as infinitives.
- `notes` says where the word comes from: a Germanic source, a Romance source, a root shared by both families, or a derivation from another Giolinqua word.
- `pronunciation` repeats the spelling. Giolinqua is spelled as it sounds, so read it with the rules in [docs/pronunciation.md](docs/pronunciation.md).
- Every example sentence uses only words that are in the dictionary.

Where the words come from:

| Origin | Words |
|---|---|
| Shared across both language families | about 4,430 |
| Derived from other Giolinqua words | about 3,360 |
| Germanic | about 820 |
| Romance | about 560 |
| The original 2023 edition | about 570 |
| Technical terms and other earlier work | about 245 |

To load it in Python:

```python
import json

with open("canonical_dictionary.jsonl", encoding="utf-8") as f:
    words = [json.loads(line) for line in f]
```

## Status

Giolinqua is a living project. The grammar and the sound rules are settled. The vocabulary is still growing, and the example sentences are being revised: many are correct but plain.

## Credit

Giolinqua was created by Gio Marron.

## License

The dictionary, the documentation and the sample texts are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). You may use, share and adapt them for any purpose, including commercial work such as films, games and books, as long as you credit Gio Marron and link to this repository. The full terms are in [LICENSE](LICENSE).

The twelve borrowed words listed in [docs/word-building.md](docs/word-building.md) come from other works of fiction and belong to those works.
