# Redactmark CLI

Check, find and redact personal data in PDFs, Word and Excel files and pictures from the
command line.
Everything runs on your computer: your files are not uploaded anywhere.

- **`check`** finds what a "redacted" file still gives away: text under black boxes, text
  outside the page or in the page's color, notes, tracked changes, hidden Word text, hidden Excel
  tabs, rows and columns, document details and photo details such as GPS position. In text,
  CSV and code files it reports personal data, keys and passwords left in, and characters that do not
  show on screen. Free.
- **`find`** lists personal data and secrets in files: emails, phone numbers, Social Security,
  card, bank and tax ID numbers, national ID, passport and patient or policy numbers from many
  countries, birth dates, addresses, API keys and passwords, and your own words. Add `--add name` for
  people's names and `--add org` for companies. Scanned pages and photos are read with OCR. Free.
- **`fix`** saves redacted copies and checks each one by reading it back. Needs a Pro key.
- **`verify`** confirms a redacted copy holds nothing from the original. Free.

Works on macOS, Windows and Linux, with Node.js 22.13 or later.

## Install

```
npm install -g redactmark
```

Or run it without installing: `npx redactmark check report.pdf`.

## Check a file someone says is redacted

```
redactmark check settlement.pdf
redactmark check ./incoming          # every PDF, Word, Excel file and picture in a folder
```

```
✗ Problems found in 1 file

  settlement.pdf   leak
    leak  Page 2, middle   Text is still under a black box
        The box only covers the words. Anyone can select, copy or search the text beneath it. Redact it properly so the words are removed, not covered.
    risk  File details     Document details still name title, author, subject, keywords

1 file checked, 0 clean
Next: fix these before you share the file, then run redactmark check again.
```

No part of a found value is printed by default, in text, `--json` or `--sarif`: only the file, the
place and the kind. Add `--show-values` to see them. File, tab and picture names are printed, and
can hold a person's name: `--hide-names` prints `file 1`, `tab 2` and `picture 3` instead.

In a folder, everything is looked at, files and folders that start with a dot (`.env`, `.github`)
included. Only `.git` and `node_modules` are not gone into. A file of any other kind, such as a
`Dockerfile` or `terraform.tfstate`, is read when it holds plain text. The output always says how many files
were skipped, and why. `--verbose` names them, and each file as it is read, with the result.

## Find personal data

```
redactmark find contracts/
redactmark find resume.pdf --preset recruiter
redactmark find notes.txt --types ssn,email --term "Project Bluefin"
```

```
✗ 2 private details found in 2 files

  .env
    line 3   Password
  src/db.ts
    line 6   Password

3 files searched, 1 clean, 1 folder skipped (.git or node_modules)
Next: change these passwords, then remove them from the files.
```

## Redact

```
redactmark key set                 # once: paste the key from your receipt email
redactmark fix contracts/ --out redacted/
redactmark fix letter.docx --dry-run
redactmark fix clients.xlsx --drop-tab Archive
redactmark fix customers.csv --style standin
```

- **PDFs** are rebuilt from page pictures with black boxes burned in. No text, form fields,
  notes, attachments, scripts, document details or earlier versions remain.
- **Word files** get the values replaced (`█████` by default, or `--style redacted` or
  `--style type`), and lose tracked changes, comments, hidden text and document properties.
  Embedded files, mail merge lists, macros, form controls and other data no page shows are taken
  out too. Text in their pictures is painted over.
- **Excel workbooks** (.xlsx) are searched on every tab, hidden tabs, rows and columns
  included. Cells with a value get it replaced (their formula is removed), and notes,
  document properties and the saved folder path are removed. Hidden tabs are left out and hidden
  rows and columns are emptied; `--keep-hidden` keeps them, still hidden.
  Excel's data model, Power Query, macros, embedded files and links to other workbooks are taken
  out. Words in text boxes, shapes, chart titles and SmartArt are searched and redacted like cells.
  Pictures are kept as they are and not searched. A chart or shape that can't be read is named in
  the output, so you can look at it.
- **CSV and TSV files** are read as one sheet, so each match says its cell (such as
  `staff!C2`). The copy stays a CSV, with only the changed fields rewritten.
- **Pictures** (PNG, JPG, WebP) get black boxes and are saved fresh, without camera, GPS or
  date details.
- **Text, log and code files** (.txt, .log, .json, .env, .lua, .py and 100 more, or any other
  plain-text file you name) get the values replaced. Everything else stays as it was, including
  line endings and the encoding (UTF-8, or UTF-16 with its byte-order mark).

Each copy is read back before it is saved; a copy that fails the check is not saved. The
original is never changed. Automatic finding can miss things, so look over the copies before
you share them.

## Verify a redacted copy

```
redactmark verify out/letter.redacted.pdf --original letter.pdf
```

## In scripts and CI

| Exit code | Meaning |
| --- | --- |
| 0 | Nothing found, or every copy saved |
| 1 | Something found, or a check failed |
| 2 | A file could not be read, or a usage mistake |
| 3 | `fix` needs a Pro key |

`--json` prints the results as JSON and `--sarif` as SARIF 2.1, which code scanning tools
read. For example, fail a build when a PDF in `docs/` leaks text:

```
npx redactmark check docs/ --sarif > redactmark.sarif
```

On GitHub Actions, `find` and `check` also put a note beside each line with a finding, up to the 10 that
GitHub shows for a step. They never hold the value. With `--hide-names`, or for a finding without a line
number, such as one in a PDF, there is none.

For `fix` in CI, set the key in the `REDACTMARK_LICENSE_KEY` environment variable.

`find` leaves out made-up passwords of one simple word, such as `foobar`, in tests, examples and docs, and
says how many. `--examples` lists them. Keys, tokens and any other password are always listed.

## Options

| Option | For | |
| --- | --- | --- |
| `--preset <id>` | find, fix, verify | `standard` (default), `recruiter`, `finance` |
| `--types <list>` | | Only these finders: `email, phone, name, org, secret, ssn, card, bank, ein, dob, address, natid, ids, refs, intl, data, vin, year` |
| `--add <list>`, `--skip <list>` | | Add finders to the preset, or leave some out |
| `--term <words>` | | Your own words to find (repeatable) |
| `--terms-file <file>` | | Your own words, one per line |
| `--allow <words>` | | Words never to redact, such as your company's name |
| `--config <file>` | | Settings file (default: `redactmark.yml` and `.redactmark.json` in the current folder) |
| `--out <folder>` | fix | Where to save copies (default: next to each file, as `name.redacted.ext`) |
| `--style <style>` | fix | Word, Excel, CSV and text files: `blocks`, `redacted`, `type` or `standin` |
| `--examples` | find | List the simple made-up passwords of tests, examples and docs too |
| `--force` | fix | Replace copies that already exist |
| `--dry-run` | fix | Show what would be redacted, save nothing (free) |
| `--original <file>` | verify | The file the copy was made from |
| `--json`, `--sarif` | all | Machine-readable output |
| `--show-values` | all | Print the values found (refused in CI) |
| `--show-values-in-ci` | all | Print them in a build log too |
| `--hide-names` | all | `file 1`, `tab 2`, `picture 3` instead of file, Excel tab and picture names |
| `--verbose` | all | Name each file as it is read, and each skipped file with the reason. With `--json` or `--sarif`, on the error output |
| `--quiet` | all | Only the summary |

The finders with less obvious names:

| Finder | Finds | On by default |
| --- | --- | --- |
| `natid` | National ID numbers, checked by their check digits or their label, in many countries and languages | yes |
| `ids` | A person's own numbers after a label: patient, member, policy, license, passport | yes |
| `refs` | Order, invoice, booking and ticket numbers, and usernames | no |
| `intl` | Canadian SINs and postal codes, IBANs and passport numbers | no (`bank` finds IBANs) |
| `data` | Values under keys such as `email` or `client_ip` in logs, JSON and config files, and IP addresses | no |
| `vin` | Vehicle numbers | no |

`ids` and `refs` come from labels in the text, so an ID number with no label is found
only when its check digits give it away.

## Allow a false alarm

When a build fails on something that isn't private, run this on your computer, with the place from the log:

```
redactmark allow infra/main.tf:3 --reason "sample value"
```

It adds an exception to `redactmark.yml`, for that text in that file only. Commit the file, and the next run leaves
it out. A text that could be a real password isn't written there unless you add `--text` (this text, in this
file) or `--kind` (every finding of that kind in this file). Nothing is written into your own files.

You can write `redactmark.yml` yourself too:

```yaml
allow:
  text: ["*@example.com"]        # everywhere
  files:
    - path: tests/fixtures/**    # everything in this folder
    - path: docs/payments.md     # only these card numbers, only here
      types: [card]
      text: ["4242 4242 4242 4242", "4111*"]
    - path: tests/cards.csv      # every card number here, except these
      types: [card]
      except: ["5500*"]
      reason: test cards
block:
  text: ["ACME-*", "/PROJ-[0-9]{6}/"]   # always listed, whatever is allowed
```

- `*` stands for any characters. A text between slashes is a regular expression. Spaces and dashes in numbers
  don't matter. A text is compared with the whole value found, not with a part of it.
- Paths start at the folder `redactmark.yml` is in: `*` stays in one folder and `**/` is any folder.
- `block` comes first, then `except`, then what is allowed.
- `types` takes the finder names above. `terms`, `preset` and `finders` work here as in `.redactmark.json`.
- It counts for `find`, `fix` and `verify`, not for `check`. A detail you allow stays in the copy `fix` makes, and
  `fix` says so.
- Don't put a real password or card number in it: the file is saved with your project.

`.redactmark.json` is the same file Redactmark for AI tools reads. Both files are used when both are there:

```json
{
  "preset": "standard",
  "terms": ["Project Bluefin"],
  "allow": ["Redactmark"],
  "finders": { "address": false, "name": true }
}
```

In that file, `ids` also switches `refs`, because the AI tools have one switch for both. Name `refs` as
well to set it on its own.

## What it does not do yet

- Faces in photos are not found or blurred (the web app does this).
- HEIC and TIFF pictures can be checked, but not searched or redacted. Save them as JPG or PNG.
- `find` gives the pictures it comes across in a folder a minute in all, and a hard one a few seconds, so that a build
  stays quick. The rest count as not fully checked. Name a picture (`redactmark find photo.png`) to read it in full.
- In a build on Windows with PowerShell 5, `redactmark find . > out.txt` writes the color codes into the file. Set
  `NO_COLOR=1` to leave them out.
- Old Word (.doc) and Excel (.xls) files are not read. Save them as .docx or .xlsx. An Excel file
  with macros (.xlsm) is read, and its redacted copy is saved as .xlsx, without the macros.
- The web app's box styles, Bates numbers, watermarks, password locking and audit records
  are not in the CLI yet.

## What leaves your computer

Nothing from your files. `check`, `find` and `verify` make no network calls at all. `fix`
checks your license key with Polar, our payment provider (your key, our organization ID and a
label such as `CLI on LAPTOP-1`), at most once a day, and keeps working offline for 30 days
after a successful check. The key is saved in `~/.redactmark/config.json`, readable only by you.

## Plans

`check`, `find`, `verify` and `fix --dry-run` are free. `fix` needs a paid plan: Pro (monthly or
yearly): see [pricing](https://redactmark.app/pricing/). The same key unlocks the web app and
Redactmark for AI tools.

Questions or problems: support@redactmark.app, or open an issue at
https://github.com/Redactmark/redactmark/issues.
