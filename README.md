# adobeworkspace

Python scripts for extracting text from PDF and EPUB files and converting
the output to Markdown. PDFs are processed via the Adobe PDF Services
Extract API (which returns structured JSON), then converted to Markdown
locally; EPUBs are converted locally with `ebooklib` + `markdownify`. The
repo is a personal tool aimed at preparing books and papers for downstream
text workflows.

## What it does

Two pipelines, invoked separately.

**PDF pipeline** (`process_pdf.sh`):

1. Split the input PDF into fixed-size chunks using `qpdf` (Adobe's
   Extract API has a 400-page / 100 MB limit per request; default chunk
   size is 100 pages).
2. For each chunk, call Adobe's Extract API (`adobe_extract.py`) and save
   the resulting ZIP containing `structuredData.json`.
3. Walk the ZIPs in natural order and emit a single Markdown file per
   source PDF (`json_to_markdown.py`). Headings, paragraphs, and list
   items are mapped to Markdown; footnotes are dropped.

**EPUB pipeline** (`process_epub.sh`):

1. Read the EPUB with `ebooklib`, extract metadata (title, author) and
   all `ITEM_DOCUMENT` entries.
2. Convert each HTML document to Markdown via `markdownify` and
   concatenate them into one `<Author>_<Title>.md` file.

A separate helper, `text_extract.py`, pulls plain text (not Markdown)
from a single Adobe Extract ZIP — useful for spot-checking a chunk.

A more ambitious refactor lives under `pipeline/` — a modular
processor/filter/output architecture with chunking logic, a YAML config
schema, and ~6k lines of scaffolding. It is not wired to a CLI and is
not what the shell scripts use. See `docs/decisions/` for the ADRs that
describe the intended design.

## Requirements

- Python 3.10 or newer (required by the Adobe PDF Services SDK).
- An Adobe PDF Services API credential (`client_id` + `client_secret`).
  Free tier as of 2025 allows a limited number of document transactions;
  see <https://developer.adobe.com/document-services/apis/pdf-services/>
  for signup.
- `qpdf` on `$PATH` (used by `process_pdf.sh` to split PDFs).
- Python packages in `requirements.txt` (`ebooklib`, `beautifulsoup4`,
  `markdownify`, `pytest`).
- The Adobe PDF Services Python SDK (`pdfservices-sdk`) — not currently
  pinned in `requirements.txt`; install with `pip install pdfservices-sdk`.

## Setup

```bash
# Clone and enter the repo
git clone https://github.com/loganrooks/adobeworkspace
cd adobeworkspace

# Install Python deps
pip install -r requirements.txt
pip install pdfservices-sdk

# Install qpdf (Debian/Ubuntu)
sudo apt install qpdf

# Configure Adobe credentials
cp adobe_credentials.template.json adobe_credentials.json
# Edit adobe_credentials.json and fill in the fields under
# project.workspace.details.credentials[0].oauth_server_to_server:
#   - client_id
#   - client_secrets
# (and the surrounding metadata, if you want to match the full shape
# of the file Adobe downloads for you).
```

`adobe_credentials.json` is gitignored. Do not commit it.

## Usage

Extract a single PDF to Markdown:

```bash
./process_pdf.sh -i path/to/book.pdf -o output/
# → output/book.md
```

Extract every PDF in a directory, with 50-page chunks:

```bash
./process_pdf.sh -i path/to/pdfs/ -o output/ -c 50
```

Convert an EPUB to Markdown:

```bash
./process_epub.sh -i path/to/book.epub -o output/
# → output/<Author>_<Title>.md
```

Use the Python scripts directly (if you have a pre-split PDF, or want to
re-run the JSON→Markdown step on already-extracted ZIPs):

```bash
python adobe_extract.py input.pdf --output_dir extracted_zips/
python json_to_markdown.py extracted_zips/ combined.md
```

## Status

Experimental / personal-use. Works end-to-end on the author's machine
but has rough edges:

- `adobe_extract.py` has duplicated imports and a truncated
  heading-extraction block left in as a comment — it runs, but the code
  is not polished.
- `process_pdf.sh` relies on `qpdf` being installed and on the Adobe
  SDK tolerating serial chunk submission; there is no backoff/retry for
  Adobe's 25 RPM rate limit.
- The `pipeline/` package is ADR-stage scaffolding (status: `Proposed`
  in `docs/decisions/index.md`). It has unit and integration tests for
  the chunking module but is not integrated with the shell-script
  pipeline, and not all processors are complete.
- Footnote handling in `json_to_markdown.py` drops them unconditionally;
  the YAML config under `pipeline/` contemplates an `include`/`position`
  option but the current shell pipeline does not read that config.
- No installable package, no entry points, no published wheels.
- Tested on: Python 3.10+, Linux, Adobe PDF Services API
  `oauth_server_to_server` credentials.

Useful reference material lives in-repo:

- `pdfservices_docs.md` — notes on the Adobe Extract API's auth flow,
  output structure, and Python SDK usage.
- `pdfservices_limitations.md` — notes on page/size/rate limits and
  strategies for working around them (this is why the shell script
  chunks).
- `docs/decisions/` — ADRs describing the intended pipeline
  architecture.

## License

No license file is present in the repo. Default copyright applies; the
code is not licensed for reuse. If you want to use it, open an issue.
