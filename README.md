# Reference Checker

Paste or upload a reference list from a research paper. Each reference is checked against open bibliographic databases, corrected where the published record differs, and rewritten in IEEE or AMA no-et-al style.

**Use it online:** https://cjleonard.github.io/refchecker/

## What it does

- **Reads** numbered or unnumbered lists in Vancouver, APA, Harvard or IEEE style, plus BibTeX (`.bib`), RIS (`.ris`), Word (`.docx`) and plain text.
- **Verifies** each reference:
  - Looks up the DOI in [Crossref](https://www.crossref.org/), or searches Crossref by the reference text when there is no DOI.
  - Falls back to [PubMed](https://pubmed.ncbi.nlm.nih.gov/) and [OpenAlex](https://openalex.org/) when the Crossref match is weak.
  - Uses PubMed for official journal abbreviations and full page ranges.
- **Screens for retractions and expressions of concern**, the same check that Guillaume Cabanac's *Feet of Clay* detector in the [Problematic Paper Screener](https://dbrech.irit.fr/pls/apex/f?p=9999:1) runs on reference lists. Details are under [Retraction and concern check](#retraction-and-concern-check).
- **Corrects** authors, title, journal, volume, issue, pages, year and DOI. It flags DOIs that point to a different paper.
- **Shows its work:** each reference gets a status (Verified, Corrected or Unverified). Your original appears next to the IEEE/AMA version, with the changed fields highlighted.
- **Handles uncertain matches:** a reference without a confident match keeps your version, formatted in IEEE/AMA, and lists the closest records so you can pick one.
- **Exports** the final list as formatted text for Word or Google Docs, plain text, `.rtf` or `.txt`, plus a `.csv` change log.

## Retraction and concern check

The Problematic Paper Screener has no public API, so this tool checks the same underlying data directly:

- **Retraction Watch database.** The Feet of Clay detector is built on this database. Crossref now publishes it as part of each paper's record (the `updated-by` field).
- **Publisher notices registered in Crossref:** retractions, withdrawals, removals, partial retractions and expressions of concern.
- **PubMed links:** "Retraction in" and "Expression of concern in" links, plus the *Retracted Publication* type.
- **OpenAlex** `is_retracted` flag, for papers found through OpenAlex.

Flagged references are marked on their card with links to each notice and its source. They are also counted in a summary banner and a "Retracted or concern" filter, and marked in the final list. A checkbox adds a note such as `[Retracted. Retraction notice: doi: …]` to copied and downloaded lists. The `.csv` change log includes the flags.

When a search lands on a retraction or concern notice rather than the article itself, the tool cites the article the notice applies to.

## IEEE conventions applied

- References are numbered `[1]`, `[2]`, … in the order you supplied them.
- Author initials come before surnames. With more than six authors, only the first is listed, followed by *et al.*
- Article titles are in quotation marks, and journal and proceedings names are abbreviated and italicized.
- `vol.`, `no.` and `pp.` are used, with en-dash page ranges and abbreviated months.
- A DOI is added to every reference that has one.

## AMA (no et al.) style

The **Style** menu above the final list switches all output between IEEE and AMA style. The AMA option uses the AMA Manual of Style 11th edition, with every author listed instead of the usual three followed by et al. The cards, copied text, downloads and `.csv` all follow the chosen style, and your choice is remembered in your browser.

- Authors appear as surname plus initials, with no periods or spaces: `LeCun Y, Bengio Y, Hinton G.`
- Journal names use NLM abbreviations without periods, in italics: `N Engl J Med`, `JAMA`.
- Journal articles follow this pattern: `Year;Vol(Issue):pages. doi:10.xxxx`. Page ranges are given in full with a hyphen.
- Conference papers and chapters use `In: Proceedings…` and `In: Editors, eds. Book Title. Publisher; Year:pages`.
- References are numbered `1.`, `2.`, …
- If your own reference ended with "et al." and no database match supplied the full author list, "et al" is kept, because the missing names aren't known.

## Running it locally

The tool is one self-contained HTML file. Open `index.html` in any modern browser. It needs an internet connection to reach the databases. Your reference list is sent only to Crossref, PubMed and OpenAlex.

## Settings

Under **Settings** you can add:

- **A contact email.** Crossref and OpenAlex give more reliable service to requests that include one.
- **An NCBI API key**, for faster PubMed lookups.
- **An OpenAlex API key.**

Settings are stored only in your browser.

## Limitations

- Titles are kept as each database publishes them, so some are in Title Case. AMA asks for sentence case, so check titles in that style.
- When PubMed has no abbreviation for a journal, a built-in ISO 4 / IEEE word list is used. Results are close to IEEE's official abbreviations but may not match them exactly.
- Lens.org is not queried, because its API requires a personal access token.
- The retraction check can only flag references it matches to a database record. References marked **Unverified** are not screened.
- Always review references marked **Unverified**.
