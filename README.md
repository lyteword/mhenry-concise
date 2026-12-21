# Matthew Henry's Concise Commentary on the Whole Bible

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A complete Markdown edition of Matthew Henry's *Concise Commentary on the Whole Bible*, the classic one-volume devotional abridgment of his six-volume exposition covering all 66 books of Scripture. Preserving the entire concise commentary and book introductions while reformatting the text into clean, structured Markdown with Hugo-compatible YAML front matter, this repository makes the work accessible for daily reading, personal devotion, Bible study, and integration with Markdown editors, note-taking apps, and static site generators.

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Matthew Henry (1662–1714) |
| **Composition Date** | 1838 (abridged from Matthew Henry's 1706–1721 *Exposition of the Old and New Testament*) |
| **Original Language** | English |
| **Edition / Translator** | One-Volume Concise Edition, originally published as *Short Comments on Every Chapter of the Holy Bible* (London: The Religious Tract Society, 1838; condensed from George Stokes's 1831–1835 *Henry and Scott* abridgment); Markdown digital edition |
| **Repository Type** | Commentary |

## File Structure

All 66 books of the Bible are organized directly at the repository root by lowercase book slug (`1,256` Markdown content files excluding `README.md`: `67` `_index.md` files—root plus 66 book introductions—and `1,189` chapter/psalm files):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── genesis/
│   ├── _index.md                # Book introduction
│   ├── chapter-1.md
│   └── ... (chapter-50.md)
├── psalms/
│   ├── _index.md
│   ├── psalm-1.md
│   └── ... (psalm-150.md)
├── matthew/
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-28.md)
├── revelation/
│   ├── _index.md
│   ├── chapter-1.md
│   └── ... (chapter-22.md)
└── ... (66 book directories in total: 1,039 chapter-<n>.md + 150 psalms/psalm-<n>.md)
```

## Original Sources

* **Primary Source Edition:** Matthew Henry, *Concise Commentary on the Whole Bible* — originally published as *Short Comments on Every Chapter of the Holy Bible* (London: The Religious Tract Society, 1838; Google Books [`Fl8EAAAAQAAJ`](https://books.google.com/books?id=Fl8EAAAAQAAJ)), condensed from *A Commentary upon the Holy Bible, from Henry and Scott* (ed. George Stokes, 1831–1835), abridged from Matthew Henry's *An Exposition of the Old and New Testament* (1706–1721). CCEL LCCN `BS490 .H5`.
* **Digital Facsimile / Upstream Corpus:** [Christian Classics Ethereal Library (CCEL) — *Concise Commentary on the Whole Bible* (`mhcc.html`)](https://www.ccel.org/ccel/henry/mhcc.html)

## Editorial & Transcription Methodology

* **Digitization Method:** Derived from the public-domain CCEL edition (`mhcc.html`) and reformatted into structured Markdown with Hugo YAML front matter.
* **Spelling & Punctuation:** Preserves British English orthography (e.g., *honour*, *favour*, *labour*, *Saviour*, *colour*, *endeavour*, *behaviour*, *skilful*, *practise*, *fulfilment*). Punctuation uses Unicode en-dashes (`–`) for verse ranges, occasional Unicode curly quotes (`“`, `”`, `‘`, `’`) alongside straight apostrophes, and occasional em-dashes (`—`).
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; text is indexed by biblical book, chapter/psalm, and verse range.
* **Omissions & Alterations:** No textual abridgment beyond the underlying concise edition has been performed; only formatting has been updated into Markdown headings, outline lists, and Hugo YAML front matter.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `group`, `listStyle`, `meta`, `author`, `year`, and `cascade` where applicable).
* **Reference System:**
  * Flat book-slug directory structure: `<book-slug>/chapter-<n>.md` for 65 books and `psalms/psalm-<n>.md` for Psalms, with each book's `_index.md` containing a brief book introduction.
  * Standard chapter files open with `# <Book> <n>` (or `# Psalm <n>`), followed by `## Chapter Outline` (`1,018` files) or `## Psalm Outline` (`149` files) with a bulleted summary of verse groups, and then `## Verses <start>–<end>` (or `## Verse <n>`) commentary sections.
  * Twenty-two chapters (e.g., *Amos 1* and chapters of *Proverbs* such as *Proverbs 11–31*) omit the outline heading and open with `# Chapter <n>` followed directly by an introductory summary or individual `## Verse <n>` headings.
  * Inline Scripture references use compact traditional abbreviations (e.g., `1Jo 5:20`, `Ec 7:29`).
* **Annotations & Apparatus:**
  * `- ... (<verse range>)` unordered lists under `## Chapter Outline` / `## Psalm Outline` summarize chapter pericopes.
  * Unlike the complete commentary, full Scripture texts are not reproduced in blockquotes; short quoted phrases are integrated inline in prose.
  * No Markdown footnotes (`[^1]`), square-bracket editorial apparatus, HTML tags/entities, inline page comments, or Markdown hyperlinks are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Matthew Henry's Concise Commentary on the Whole Bible (Digital Edition). GitHub.
https://github.com/lyteword/mhenry-concise
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical work (*Concise Commentary on the Whole Bible*, originally published as *Short Comments on Every Chapter of the Holy Bible*, London: The Religious Tract Society, 1838, condensed from Matthew Henry, d. 1714, via George Stokes, d. 1847) is in the **Public Domain** worldwide (published prior to 1931 in the United States and all authors/editors deceased well over 70 years ago).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
