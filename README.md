# lt-categories

Categories of Lithuanian words: months, colours, family members, countries and other topics. Each category lists its member words as text and part of speech, in the category's own order.

The files are generated. Do not edit them here: changes are overwritten by the next publication.

## Files

```
schemes/<scheme id>.json
categories/<category id>.json
```

### Scheme

A scheme is a kind of grouping, such as topics.

| Field | Meaning |
|---|---|
| `id` | The scheme's id, also the file name. |
| `names` | The scheme's name in English (`en`), Russian (`ru`) and Lithuanian (`lt`). |

### Category

| Field | Meaning |
|---|---|
| `id` | The category's id, also the file name. |
| `scheme` | The id of the scheme the category belongs to. |
| `position` | The category's place within its scheme, from 1. |
| `names` | The category's name in English (`en`), Russian (`ru`) and Lithuanian (`lt`). |
| `members` | The member words in the category's own order. Each has `text`, the base form in Lithuanian letters, with stress marks where they are known, and `pos`, its part of speech. |

A member is a word, not a dictionary entry: a category may name words that the dictionary [lt-dictionary](https://github.com/lt-dictionary/lt-dictionary) does not have yet.

## Licence

The data is dedicated to the public domain under [CC0 1.0 Universal](LICENSE). You may copy, change and use it for any purpose without asking and without credit.
