# IEEE Reference Checker

Paste or upload a reference list from a research paper. Each reference is checked against open bibliographic databases, corrected where the published record differs, and rewritten in IEEE style.

**Use it online:** https://cjleonard.github.io/refchecker/

## What it does

- **Reads** numbered or unnumbered lists in Vancouver, APA, Harvard or IEEE style, plus BibTeX (`.bib`), RIS (`.ris`), Word (`.docx`) and plain text.
- **Verifies** each reference:
  - Looks up the DOI in [Crossref](https://www.crossref.org/), or searches Crossref by the reference text when there is no DOI.
  - Falls back to [PubMed](https://pubmed.ncbi.nlm.nih.gov/) and [OpenAlex](https://openalex.org/) when the Crossref match is weak.
  - Uses PubMed for official journal abbreviations and full page ranges.
- **Corrects** authors, title, journal, volume, issue, pages, year and DOI. It flags DOIs that point to a different paper.
- **Shows its work:** each reference gets a status (Verified, Corrected or Unverified). Your original appears next to the IEEE version, with the changed fields highlighted.
- **Handles uncertain matches:** a reference without a confident match keeps your version, formatted in IEEE, and lists the closest records so you can pick one.
- **Exports** the final list as formatted text for Word or Google Docs, plain text, `.rtf` or `.txt`, plus a `.csv` change log.

## IEEE conventions applied

- References are numbered `[1]`, `[2]`, … in the order you supplied them.
- Author initials come before surnames. With more than six authors, only the first is listed, followed by *et al.*
- Article titles are in quotation marks, and journal and proceedings names are abbreviated and italicized.
- `vol.`, `no.` and `pp.` are used, with en-dash page ranges and abbreviated months.
- A DOI is added to every reference that has one.

## Running it locally

The tool is one self-contained HTML file. Open `index.html` in any modern browser. It needs an internet connection to reach the databases. Your reference list is sent only to Crossref, PubMed and OpenAlex.

## Settings

Under **Settings** you can add:

- **A contact email.** Crossref and OpenAlex give more reliable service to requests that include one.
- **An NCBI API key**, for faster PubMed lookups.
- **An OpenAlex API key.**

Settings are stored only in your browser.

## Limitations

- Titles are kept as each database publishes them, so some are in Title Case.
- When PubMed has no abbreviation for a journal, a built-in ISO 4 / IEEE word list is used. Results are close to IEEE's official abbreviations but may not match them exactly.
- Lens.org is not queried, because its API requires a personal access token.
- Always review references marked **Unverified**.
