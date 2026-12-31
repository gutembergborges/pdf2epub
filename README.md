# pdf2epub

Turns a design-heavy PDF (cover, divider pages, running footers, code blocks, boxes) into a reflowable, Kindle-friendly EPUB 3 file. The book-specific rules, such as the footer pattern, which pages are dividers and which headings are sub-sections, live in a small TOML profile, so the converter itself contains nothing book-specific. When it finishes, it checks the EPUB (structure, links, navigation, alt text) and prints PASS or FAIL for each check.

No real books are included. The only tracked files in `input/` and `output/` are the synthetic demo files `sample.pdf` and `sample.epub`, whose text is invented.

## Requirements

- **Python 3.11** or newer
- [pdfminer.six](https://pypi.org/project/pdfminer.six/) (installed by pip)
- **poppler's `pdftoppm`**: a system tool and not a pip package, used for the cover and figure images:
  - macOS: `brew install poppler`
  - Debian/Ubuntu: `sudo apt install poppler-utils`
  - Windows: install the poppler binaries and put their `bin` folder on the `PATH`

## Virtual environment

Install the project inside a virtual environment, so `pip`, `pdf2epub` and `pytest` use this project's packages and not the system Python's. The folder `.venv/` is already ignored by git.

### Create it (once)

From the repository root:

```bash
python3 -m venv .venv
```

On Windows, use `py -3 -m venv .venv`.

### Activate it (in every new terminal)

```bash
# macOS / Linux
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Windows (Command Prompt)
.venv\Scripts\activate.bat
```

The prompt now starts with `(.venv)`, and `python -m pip --version` shows a path inside `.venv`. Run `deactivate` to leave it.

## Install

```bash
pip install -e .
```

### Development
Add `[dev]` (`pip install -e ".[dev]"`) to also install pytest and reportlab, which the tests and the demo files use. Run `pytest` with the venv active, so it uses the venv's Python: a `pytest` installed elsewhere cannot see reportlab and skips some tests, so you can use the `hash -r` command to guarantee the .venv `pytest` use. Without installing, `pip install -r requirements.txt` gets the one runtime dependency and `python -m pdf2epub` works with `PYTHONPATH=src`.

```bash
pip install -e ".[dev]"
hash -r
pytest
```

## Workflow

1. Put the PDF in `input/`.
2. Run `pdf2epub input/<book>.pdf -p profiles/<profile>.toml -o output/` (or `python -m pdf2epub ...`).
3. Find the EPUB in `output/`. The file name comes from `out_name` in the profile, or from the PDF name.

`input/` and `output/` are only a convention for keeping files tidy. The command accepts any paths, and `-o` still defaults to `out`.

## Writing a profile

Copy `profiles/example.toml`, rename it and edit it. Every key is optional and the comments in that file explain each one. Keys that are not in the list are rejected with an error. A profile for a real book that you do not want to publish can be named `profiles/<name>.local.toml`: git ignores `profiles/*.local.toml`.

### Draft a profile automatically

`pdf2epub-profile` reads the PDF and writes a first draft, so you start from measured values instead of a blank file:

```bash
pdf2epub-profile input/book.pdf                       # -> profiles/book.local.toml (ignored by git)
pdf2epub-profile input/book.pdf -o profiles/draft.local.toml --force # custom path, overwrite if it exists
pdf2epub-profile input/book.pdf -o profiles/book.local.toml # same as the default
pdf2epub input/book.pdf -p profiles/book.local.toml -o output/
```

What it measures from text statistics:

| Key | How |
|---|---|
| `footer_y`, `footer_res` | lines that repeat in the bottom 12% of at least 30% of pages; numbers become `\d{1,4}` |
| `divider_size` | sparse pages (≤ 8 segments, page 1 excluded) whose biggest text is ≥ 3× body size; needs 2+ pages |
| `column_pages` | pages where both halves hold ≥ 30% of the text segments |
| `code_max_size` | largest monospace size at or below body size |
| `skip_pages` | an early page titled "Contents" |

It also lists heading-size candidates as comments. Judgement calls (`heading_fonts`, `eyebrow_re`, `h3_labels`, figures, `expected_nav`) stay manual. The draft is a starting point: review it, convert, look at the EPUB, adjust.

## Try it

```bash
pdf2epub input/sample.pdf -p profiles/example.toml -o output/
```

This reads the synthetic demo PDF with the example profile and writes `output/Harbour-Almanac.epub` (the `out_name` in the example profile), then prints the checks. All of them should say PASS. The committed `output/sample.epub` is the same conversion saved under another name. When the converter's output changes, regenerate it:

```bash
pdf2epub input/sample.pdf -p profiles/example.toml -o output/
mv output/Harbour-Almanac.epub output/sample.epub
```

`input/sample.pdf` can be rebuilt with `python tests/helpers.py input/sample.pdf` (needs reportlab).

## Tests

```bash
python3 -m unittest discover -s tests -v
```

or, with the venv active and the dev extra installed:

```bash
pytest
```

The tests are written with `unittest`, which is all they need. `pytest` is only an optional, friendlier runner for the same tests, so both commands run the same tests and give the same result.

The tests use only `unittest` and temporary directories; they never write into `input/` or `output/`. They are skipped, with a message, when reportlab or `pdftoppm` is missing.

### Check the EPUB on your computer

pdf2epub already checks every EPUB it writes. To see the result yourself, quickly or without a Kindle, open it in one of these free tools:

| Tool | Runs on | Use it to |
|---|---|---|
| [Kindle Previewer](https://kdp.amazon.com/en_US/help/topic/G202131170) (Amazon) | Windows 10+, macOS 12+ | See the book as a Kindle e-reader, Fire tablet or Kindle app shows it. Closest to the real target, so try it first. |
| [Thorium Reader](https://www.edrlab.org/software/thorium-reader/) (EDRLab) | Windows, macOS, Linux | Read the EPUB 3 in a standards-based reader and click through the table of contents. Use it on Linux, where Kindle Previewer does not run. |
| [EPUBCheck](https://www.w3.org/publishing/epubcheck/) (W3C) | Any system with Java | Validate the file against the EPUB specification: `java -jar epubcheck.jar output/<book>.epub`. It reports errors; it does not display the book. |

## Folders and git

- `input/` holds the PDFs to convert and `output/` receives the EPUBs.
- Everything in those two folders is ignored by git except `input/sample.pdf` and `output/sample.epub`. Never commit anything else there. Check `git status` before each commit.
- `profiles/*.local.toml` is for private profiles and is ignored by git.

## Known limits

- The conversion depends on the layout of each PDF. Rules for headings, footers, boxes and code are heuristics driven by the profile, so a new book usually needs its own profile and some trial and error.
- Scanned PDFs without a text layer are not supported (there is no OCR).
- Figures are exported as PNG images from the page; text in diagrams is only kept in the alt text.
- The optional epubcheck and PyYAML checks run only if those tools are installed.
- The demo files exercise only part of the converter: there are no figures, two-column pages or tables.

## Legal

Use this tool only on documents you have the right to use. It comes with no warranty; see `LICENSE` (MIT).
