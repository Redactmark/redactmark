# Redactmark CLI

Check, find and redact personal data in PDFs, Word files and pictures from the command line.
Everything runs on your computer: your files are not uploaded anywhere.

- **`check`** finds what a "redacted" file still gives away: text under black boxes, text
  outside the page or in the page's colour, notes, tracked changes, hidden Word text, document
  details and photo details such as GPS position. Free.
- **`find`** lists personal data and secrets in files: names, emails, phone numbers, Social
  Security, card, bank and tax ID numbers, birth dates, addresses, API keys and passwords, and
  your own words. Scanned pages and photos are read with OCR. Free.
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
redactmark check ./incoming          # every PDF, Word file and picture in a folder
```

```
settlement.pdf  LEAK
  leak  Page 2, middle  Text is still under a black box  1••-••-••89
      The box only covers the words. Anyone can select, copy or search the text beneath it. Redact it properly so the words are removed, not covered.
  risk  File details  Document details still name title, author, subject, keywords
```

Values are hidden in the output by default, so logs stay clean. Add `--show-values` to see them.

## Find personal data

```
redactmark find contracts/
redactmark find resume.pdf --preset recruiter
redactmark find notes.txt --types ssn,email --term "Project Bluefin"
```

## Redact

```
redactmark key set                 # once: paste the key from your receipt email
redactmark fix contracts/ --out redacted/
redactmark fix letter.docx --dry-run
```

- **PDFs** are rebuilt from page pictures with black boxes burned in. No text, form fields,
  notes, attachments, scripts, document details or earlier versions remain.
- **Word files** get the values replaced (`█████` by default, or `--style redacted` or
  `--style type`), and lose tracked changes, comments, hidden text and document properties.
  Text in their pictures is painted over.
- **Pictures** (PNG, JPG, WebP) get black boxes and are saved fresh, without camera, GPS or
  date details.
- **Text files** get the values replaced.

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

For `fix` in CI, set the key in the `REDACTMARK_LICENSE_KEY` environment variable.

## Options

| Option | For | |
| --- | --- | --- |
| `--preset <id>` | find, fix, verify | `standard` (default), `recruiter`, `finance` |
| `--types <list>` | | Only these finders: `email, phone, name, org, secret, ssn, card, bank, ein, dob, address, year` |
| `--add <list>`, `--skip <list>` | | Add finders to the preset, or leave some out |
| `--term <words>` | | Your own words to find (repeatable) |
| `--terms-file <file>` | | Your own words, one per line |
| `--allow <words>` | | Words never to redact, such as your company's name |
| `--config <file>` | | Settings file (default `.redactmark.json` in the current folder) |
| `--out <folder>` | fix | Where to save copies (default: next to each file, as `name.redacted.ext`) |
| `--style <style>` | fix | Word and text files: `blocks`, `redacted` or `type` |
| `--force` | fix | Replace copies that already exist |
| `--dry-run` | fix | Show what would be redacted, save nothing (free) |
| `--original <file>` | verify | The file the copy was made from |
| `--json`, `--sarif` | all | Machine-readable output |
| `--show-values` | all | Print the values found |
| `--quiet` | all | Only the summary line |

`.redactmark.json` is the same file Redactmark for AI tools reads:

```json
{
  "preset": "standard",
  "terms": ["Project Bluefin"],
  "allow": ["Redactmark"],
  "finders": { "address": false, "name": true }
}
```

## What it does not do yet

- Faces in photos are not found or blurred (the web app does this).
- HEIC and TIFF pictures can be checked, but not searched or redacted. Save them as JPG or PNG.
- Old Word files (.doc) are not read. Save them as .docx.
- The web app's box styles, Bates numbers, watermarks, password locking and audit records
  are not in the CLI yet.

## What leaves your computer

Nothing from your files. `check`, `find` and `verify` make no network calls at all. `fix`
checks your license key with Polar, our payment provider (your key, our organization ID and a
label such as `CLI on LAPTOP-1`), at most once a day, and keeps working offline for 30 days
after a successful check. The key is saved in `~/.redactmark/config.json`, readable only by you.

## Plans

`check`, `find`, `verify` and `fix --dry-run` are free. `fix` needs Pro (monthly or yearly) or
Lifetime: see [pricing](https://redactmark.app/pricing/). The same key unlocks the web app and
Redactmark for AI tools.

Questions or problems: support@redactmark.app, or open an issue at
https://github.com/Redactmark/redactmark/issues.
