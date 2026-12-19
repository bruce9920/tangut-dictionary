# Tangut Dictionary

A digital dictionary for learners and researchers working with the Tangut language and script. The project brings Tangut entries, Chinese and English glosses, lexical metadata, and historical phonological reconstructions into one searchable interface.

> **Scope:** lexical lookup and phonological reference. This is not a sentence-level machine translation system.

**中文：** [README.md](README.md) · **User guide:** [docs/user-guide.md](docs/user-guide.md) · **Data dictionary:** [docs/data-dictionary.md](docs/data-dictionary.md)

## Features

- **Chinese → Tangut lookup:** exact lookup through a Chinese-to-Tangut index, followed by text matching across Chinese glosses, English glosses, and keywords.
- **Tangut → Chinese lookup:** search for entries containing an input Tangut character or character sequence.
- **Browse all entries:** filter by Tangut form, Chinese gloss, English gloss, or keyword; 50 entries per page.
- **Two reconstruction datasets:** switch between GHC and GX202411 pronunciation fields.
- **Entry details:** display available glosses, phonetic transcription, part of speech, dictionary number, homophone information, and reconstruction fields.
- **Copy Tangut text:** select a result card to copy its Tangut form.
- **Optional local pronunciation:** the interface can call local eSpeak-NG API endpoints. Playback depends on the bundled local runtime and is synthetic speech, not a historical recording.

## Data at a glance

| File | Records / keys | Purpose |
| --- | ---: | --- |
| `all_entries.json` | 6,245 records | Main entry collection |
| `chinese_to_tangut.json` | 2,576 keys | Chinese-to-Tangut index |
| `tangut_to_chinese.json` | 3,396 keys | Tangut-to-Chinese index |
| `tangut_to_pronunciation.json` | 5,862 keys | Pronunciation index |

The main collection contains 6,000 records tagged `LiFanwenTangutList` and 245 records tagged `TangutCompoundWordsProposed`. Record counts, index-key counts, and distinct Tangut strings are different measures. See the [Data Dictionary](docs/data-dictionary.md).

## Getting started

1. Download `TangutTranslator2.0.zip` from this repository.
2. Extract the complete archive.
3. On Windows, launch `TangutTranslator.exe` from the extracted folder.
4. To preview the static interface, open a terminal in the extracted folder and run:

   ```bash
   python -m http.server 8000
   ```

   Then visit <http://localhost:8000>.

A static HTTP server serves the web interface and JSON files; it does not implement the local pronunciation API. The archive includes a Windows executable and eSpeak-NG runtime files, but does not include independently reviewable backend source code for the API endpoints. The included macOS script references `main.py`, which is not present in the archive, so it is not a verified complete macOS launch path.

See the [User Guide](docs/user-guide.md) for details and troubleshooting.

## Repository layout

```text
tangut-dictionary/
├── README.md
├── README_EN.md
├── TangutTranslator2.0.zip
└── docs/
    ├── user-guide.md
    └── data-dictionary.md
```

The application source, JSON data, font assets, and runtime files are currently distributed inside the release ZIP rather than as separate top-level source directories.

## Data provenance and licensing

The data contains source categories `LiFanwenTangutList` and `TangutCompoundWordsProposed`. The application identifies Li Fanwen's *Xia-Han Zidian* (《夏汉字典》) and Gong Hwang-cherng's reconstruction data; the dataset also includes GX202411 fields. The project maintainer has confirmed permission to publish the dictionary data. For academic use, verify individual entries, numbering, and reconstructions against the original publications and cite them appropriately.

The archive also contains third-party font and eSpeak-NG components. Their licenses and attribution requirements are separate and must be respected. No repository-wide open-source license is currently provided; public availability should not be interpreted as unrestricted permission to modify or commercially redistribute every bundled component.

## Feedback

Please use [GitHub Issues](https://github.com/bruce9920/tangut-dictionary/issues) to report entry corrections, pronunciation questions, search problems, rendering issues, or documentation suggestions. For scholarly corrections, include a verifiable source, edition, and page number whenever possible.
