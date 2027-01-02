# archive-gazettes

An open, verifiable archive of Sri Lanka's **extraordinary gazettes**, as published by the Department of Government Printing at [documents.gov.lk](https://documents.gov.lk/web/extra_gazettes). It covers every listed issue since 2010, in Sinhala, Tamil and English.

It is maintained by the [Lanka Data Layer](https://github.com/prabhavalabs/lanka-data-layer) harvester (`lanka docs harvest`) and published here by `lanka docs mirror`. **This repository is the only public home of the PDFs** (all but the designation lists, below): the Lanka Data Layer server keeps the database and the extracted text, and links here for every file. This README's statistics are rewritten on every mirror run.

## Layout

Every PDF is its own release asset, so each has one stable public link.

| Path | What |
|---|---|
| Release `gazettes-YYYY-MM-<lang>` | The PDFs of one month in one language (`en`, `si`, `ta`), one asset per file, named `<doc_id>_<lang>.pdf`. A release never holds more than 950 assets; a busier month continues in `gazettes-YYYY-MM-<lang>-2`, `-3`, … |
| Release `text-YYYY-MM` | `text-YYYY-MM.tar.gz` (UTF-8 text of the month's files, pages separated by form feeds, except the title-only kinds below) and `manifest-YYYY-MM.jsonl` (every file of the month with its SHA-256, size, link and source URL) |
| `metadata/documents/<year>.jsonl` | One line per gazette: number, date, titles, upstream id, first and last seen, withdrawn date, and its files (language, SHA-256, bytes, pages, status, source URL and, once archived, the GitHub `url`, `release` and `asset`). Sorted by `doc_id`, so changes diff cleanly. |
| `metadata/revisions/<year>.jsonl` | Every change the publisher made to a gazette's listing, when it was seen, and the record as it then stood |
| `months/<YYYY-MM>.json` | The month's releases, asset counts, and the checksums of the text and manifest assets |
| `.github/workflows/verify.yml` | A weekly check of every asset against the metadata (see below) |

**Text of the title-only kinds is not published.** Land acquisition and land title settlement notices, designation lists and the weekly gazette's sections other than General and Provincial Councils carry personal data of private people. Their titles and metadata stay here, but their extracted text is not in the `text-YYYY-MM.tar.gz` tarballs, and the manifest lists those files without a text checksum. The text is kept in a private archive for the record and is never searched by body.

**Designation and freezing-order lists are not published here.** These gazettes name individuals in connection with offences. Their titles and metadata stay here with the publisher's `source_url`, but their PDFs are not release assets of this repository and their lines carry no `url`, `release` or `asset`: read the official copy at documents.gov.lk.

A file's link has the form `https://github.com/lanka-data-layer/archive-gazettes/releases/download/<release>/<doc_id>_<lang>.pdf`. It redirects to a time-limited download URL; keep the stable link, not the one it redirects to.

## Verifying a file

```bash
# the link and checksum of a gazette
jq -c 'select(.doc_id == "gze-2515-01") | .files[] | {lang, sha256, url}' metadata/documents/2026.jsonl

# download and compare
curl -sL -o g.pdf "<url from above>"
shasum -a 256 g.pdf
```

GitHub computes a SHA-256 `digest` for every release asset. `lanka docs mirror` records a file as archived only after that digest and the size matched its own checksum, and `verify.yml` repeats the comparison every week for every file; a mismatch or a missing asset fails the workflow.

## Licence

See [NOTICE.md](NOTICE.md). In short: the gazettes are official texts and not under copyright, and the metadata is CC BY 4.0.

<!-- stats:start -->
Last mirrored: 2027-01-02 10:02 UTC.

| Year | Documents | Files ok | On GitHub | Missing | Corrupt | Pending | Months published |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2010 | 760 | 1440 | 1440 | 0 | 0 | 0 | 6 |
| 2011 | 1195 | 2243 | 2243 | 0 | 0 | 0 | 10 |
| 2012 | 1228 | 2422 | 2422 | 0 | 0 | 0 | 9 |
| 2013 | 2033 | 4766 | 4766 | 0 | 0 | 0 | 12 |
| 2014 | 2341 | 6546 | 6546 | 0 | 0 | 0 | 12 |
| 2015 | 2342 | 6598 | 6598 | 0 | 0 | 0 | 12 |
| 2016 | 2498 | 6937 | 6937 | 0 | 0 | 0 | 12 |
| 2017 | 2512 | 7035 | 7035 | 0 | 0 | 0 | 12 |
| 2018 | 2708 | 7715 | 7715 | 0 | 0 | 0 | 12 |
| 2019 | 2923 | 8406 | 8406 | 0 | 0 | 0 | 12 |
| 2020 | 1940 | 5594 | 5594 | 0 | 0 | 0 | 12 |
| 2021 | 2676 | 7805 | 7805 | 0 | 0 | 0 | 12 |
| 2022 | 3108 | 8894 | 8894 | 0 | 0 | 0 | 12 |
| 2023 | 3011 | 8618 | 8618 | 0 | 0 | 0 | 12 |
| 2024 | 2551 | 7289 | 7289 | 0 | 0 | 0 | 12 |
| 2025 | 2973 | 8398 | 8398 | 0 | 0 | 0 | 12 |
| 2026 | 3025 | 8168 | 8168 | 0 | 0 | 0 | 12 |
| 2027 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| **Total** | **39825** | **108877** | **108874** | **0** | **0** | **0** | **193** |

Archive total: 39825 documents, 108877 archived files (27.3 GiB of PDFs), 108874 of them on GitHub.
<!-- stats:end -->
