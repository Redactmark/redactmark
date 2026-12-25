# Redactmark CLI

Check, find and redact personal data in PDFs, Word and Excel files and pictures from the
command line.
Everything runs on your computer: your files are not uploaded anywhere.

- **`find`** finds passwords and private details in files: API keys, emails, phone numbers, Social Security,
  card, bank and tax ID numbers, national ID, passport and patient or policy numbers from many
  countries, birth dates, addresses, and your own words. Add `--add name` for people's names and
  `--add org` for companies. Scanned pages and photos are read with OCR. Free.
- **`check`** checks a redacted file for what is still hidden in it: text under black boxes, text
  outside the page or in the page's color, notes, tracked changes, hidden Word text, hidden Excel
  tabs, rows and columns, document details and photo details such as GPS position. In text,
  CSV and code files it reports personal data, keys and passwords left in, and characters that do not
  show on screen. It does not look for private details that anyone can see on the page: that is `find`. Free.
- **`redact`** saves redacted copies and checks each one by reading it back. Needs a Pro key.
- **`mask`** swaps private details in piped text, such as a build log, for labels. Free.
- **`run`** starts Claude Code in a build, and stops it before it sends private details to Claude. Free.
- **`verify`** confirms a redacted copy holds nothing from the original. Free.

`redactmark` alone shows what it can do. `redactmark find --help` explains one command, and `redactmark help --since` one option.

Works on macOS, Windows and Linux, with Node.js 22.13 or later.

## Install

```
npm install -g redactmark
```

Or run it without installing: `npx redactmark find .`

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
redactmark redact contracts/ --out redacted/
redactmark redact letter.docx --dry-run
redactmark redact clients.xlsx --drop-tab Archive
redactmark redact customers.csv --style standin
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
  The names of tabs, tables and defined names are searched too. One that holds a value gets a new name, and formulas follow.
  Pictures are kept as they are and not searched. A chart or shape that can't be read is named in
  the output, so you can look at it.
- **CSV and TSV files** are read as one sheet, so each match says its cell (such as
  `staff!C2`). The copy stays a CSV, with only the changed fields rewritten.
- **Pictures** (PNG, JPG, WebP) get black boxes and are saved fresh, without camera, GPS or
  date details.
- **Text, log and code files** (.txt, .log, .json, .env, .lua, .py and 100 more, or any other
  plain-text file you name) get the values replaced. Everything else stays as it was, including
  line endings and the encoding (UTF-8, or UTF-16 with its byte-order mark).

When nothing to redact is found, `redact` says so. A text, code, CSV or TSV file then gets no copy, because it would be the
same as the original. Other files get one without their hidden data, and everything you can see is still in it.

The copy is called `name.redacted.ext`. A private detail in the name itself is swapped too: `Jane Example 536-22-8145.pdf`
becomes `Person SSN.redacted.pdf` when names are looked for (`--add name`). Such a copy gets a number (`Person SSN 2`)
when the name is taken, also with `--force`.

A formula in a CSV file still works in the copy. `redact` and `find` say how many there are, because what Excel shows for
them is not searched.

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
| 0 | Nothing found. For `redact`: every file was read, and each copy it needed was saved |
| 1 | Something found, or a check failed |
| 2 | A file could not be read, a usage mistake, or `allow` added nothing |
| 3 | `redact` needs a Pro key |

`--json` prints the results as JSON and `--sarif` as SARIF 2.1, which code scanning tools
read. For example, fail a build when a PDF in `docs/` leaks text:

```
npx redactmark check docs/ --sarif > redactmark.sarif
```

On GitHub Actions, `find` and `check` also put a note beside each line with a finding, up to the 10 that
GitHub shows for a step. They never hold the value. With `--hide-names`, or for a finding without a line
number, such as one in a PDF, there is none.

### Only what changed

```
redactmark find --staged --preset code
redactmark find --since main --preset code
```

`--staged` searches the lines you are about to commit, as `git add` saved them. `--since` searches the lines added since a
commit, or since your branch left another one. The whole file is read, so the words around a value are seen, but only
findings on added lines are listed. Word, Excel, PDF and picture files have no lines, so a changed one is searched in full.

To stop a commit with a password in it, put this in `.git/hooks/pre-commit` and make the file executable:

```
#!/bin/sh
npx --no-install redactmark find --staged --preset code
```

`git commit --no-verify` skips a hook, so keep the check in your build too. In a pull request on GitHub, set
`fetch-depth: 2` on the checkout step and use `--since HEAD~1`. `--since` compares the start with the end: a password
added in one commit and removed in the next is not listed, but it is still in the history.

### Fail only on new problems

```
redactmark baseline . --preset code
```

This writes how many problems each file has now to `redactmark-baseline.yml`. Commit that file. From then on `find`, run
from the same folder, fails only when a file has more of a kind than before, and says how many known ones it left out.

- It holds counts, never values. So when a file has one more, all of that kind in it are listed.
- With `--staged` or `--since`, a finding on an added line always fails. That catches an old password swapped for a new
  one, which a full run can't notice.
- A renamed file counts as new. Run `redactmark baseline .` again to update the list.
- `--no-baseline` lists everything.

For a false alarm use `redactmark allow`. The baseline is for real problems you haven't got to yet.

For `redact` in CI, set the key in the `REDACTMARK_LICENSE_KEY` environment variable.

### Text from a pipe

```
git diff | redactmark find - --preset code
```

In Windows PowerShell 5, letters such as é turn into `??` in a pipe. Save the text to a file and check that,
or use PowerShell 7.

### Keep private details out of a log

```
npm test 2>&1 | redactmark mask
```

The text comes through with its private details swapped for labels: `password: [Password 1]`. The same value gets the
same label in the whole run. `mask` looks for what `find` does; `--types password` limits it to passwords and keys. The
number of values replaced goes to the error output, and the exit code is 0 however many there were. If something goes
wrong, the rest is not written and the exit code is 2.

In a build, the shell only looks at the last program in a pipe, so a failed test would pass. Turn that off:

```yaml
# GitHub Actions: shell: bash is enough
- run: npm test 2>&1 | npx redactmark mask
  shell: bash
```

```
# any other bash script
set -o pipefail
npm test 2>&1 | redactmark mask
```

`mask` reads the text as it comes. It keeps the last lines back until the next ones arrive, or for a moment when the
program is quiet. A password is known by what stands next to it, so one that is printed on its own first, and only named
later, has already gone through.

Don't use `mask` with `2>&1` in Windows PowerShell 5, the one that comes with Windows. It can print error text, passwords
included, before `mask` sees it. Use PowerShell 7, Command Prompt or Git Bash. On GitHub Actions, `shell: bash` takes care
of it. Without `2>&1`, `mask` works there too, but nothing shows until the program ends, letters such as é turn into `??`,
and a number with special spaces between its digits can be missed. To avoid that, run
`$OutputEncoding = [Text.UTF8Encoding]::new()` first.

### Made-up passwords

`find` leaves out made-up passwords of one simple word, such as `foobar`, in tests, examples and docs, and
says how many. `--examples` lists them. Keys, tokens and any other password are always listed.

### Check what Claude Code sends

```
npm install -g @anthropic-ai/claude-code redactmark
redactmark run -- claude -p "Review this change" --allowedTools "Read,Grep"
```

Everything Claude Code sends to Claude is searched on the build machine first: the prompt, the files it reads, `CLAUDE.md`,
and the output of commands. When a private detail is in it, that request and all later ones are not sent, and the build
fails. The log says which file and line, and never the value.

- It looks for passwords, keys, card and Social Security numbers. `--preset`, `--types`, `--add` and `redactmark.yml`
  change that, and `redactmark allow` works for false alarms.
- A pull request can change `redactmark.yml`. So that file can add kinds, but not leave out passwords, keys, card and Social
  Security numbers. Only `--types` and `--skip` do that. What it allows, and its `run` settings, do count, so have changes to
  it approved, for example with a CODEOWNERS file.
- `--report` sends everything and lists what was found. Start with it to see what your project would run into.
- Pictures and PDFs are not searched, so they stop Claude Code too. `--allow-pictures` lets them through.
- A setting in the project that would send Claude Code to another address does not get past the check.
- If the check itself does not work, nothing is sent and the exit code is 2.

In `redactmark.yml`:

```yaml
run:
  when_found: report     # or stop, which is the default
  pictures: allow        # or stop, which is the default
```

What it does not do:

- It does not see what a command sends somewhere by itself, such as an upload, or what goes to connected tools (MCP).
- Text that is encrypted or packed is not recognized. Base64 and hex are read back one level deep.
- Settings that your organization gives Claude Code come before everything else. When they are files on the machine and lead
  past the check, nothing is started. Ones set in the claude.ai console, the Windows registry or a macOS profile can't be
  seen.
- It works with Claude's own API and with gateways set in `ANTHROPIC_BASE_URL`, not with Amazon Bedrock, Google Cloud or
  Microsoft Foundry.
- Behind a company proxy (`HTTPS_PROXY`) it needs Node.js 24.5 or later, or 22.21 or later in the 22 line.

`--listen <file>` starts only the check, for a build where another step starts Claude Code. The GitHub Action uses it.

| Exit code of `run` | Meaning |
| --- | --- |
| Claude Code's own | Nothing found, or `--report` |
| 1 | A private detail or a picture was about to be sent |
| 2 | The check did not work, or nothing went through it |

## Options

| Option | For | |
| --- | --- | --- |
| `--preset <name>` | find, redact, mask, run, verify | `standard` (default), `recruiter`, `finance`, `code` (passwords, keys, card and Social Security numbers), or your own |
| `--types <list>` | | Only these finders: `email, phone, name, org, secret, ssn, card, bank, ein, dob, address, natid, ids, refs, intl, data, vin, year`. `password`, `key` and `token` mean `secret`. `redactmark types` explains each |
| `--add <list>`, `--skip <list>` | | Add finders to the preset, or leave some out |
| `--term <words>` | | Your own words to find (repeatable) |
| `--terms-file <file>` | | Your own words, one per line |
| `--allow <words>` | | Words never to redact, such as your company's name |
| `--staged` | find | Only the lines you are about to commit |
| `--since <commit>` | find | Only the lines added since a commit or branch |
| `--no-baseline` | find | List the known problems in `redactmark-baseline.yml` too |
| `--ocr-minutes <n>` | find | Minutes for the pictures in folders, and as many for scanned pages (default 1, or `all`) |
| `--config <file>` | | Settings file (default: `redactmark.yml` and `.redactmark.json` in the current folder) |
| `-o`, `--out <folder>` | redact | Where to save copies (default: next to each file, as `name.redacted.ext`) |
| `--style <style>` | redact | Word, Excel, CSV and text files: `blocks`, `redacted`, `type` or `standin` |
| `--examples` | find | List the simple made-up passwords of tests, examples and docs too |
| `--force` | redact | Replace copies that already exist |
| `-n`, `--dry-run` | redact | Show what would be redacted, save nothing (free) |
| `--original <file>` | verify | The file the copy was made from |
| `--report` | run | List what is found, and send it all the same |
| `--allow-pictures` | run | Send pictures and PDFs, which are not searched |
| `--listen <file>` | run | Start only the check, and write its address to this file |
| `--json`, `--sarif` | all | Machine-readable output |
| `--show-values` | all | Print the values found (refused in CI) |
| `--show-values-in-ci` | all | Print them in a build log too |
| `--hide-names` | all | `file 1`, `tab 2`, `picture 3` instead of file, Excel tab and picture names |
| `--verbose` | all | Name each file as it is read, and each skipped file with the reason. With `--json` or `--sarif`, on the error output |
| `-q`, `--quiet` | all | Only the summary |
| `--no-color` | all | No color. `NO_COLOR=1` does the same |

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
- It counts for `find`, `redact` and `verify`, not for `check`. A detail you allow stays in the copy `redact` makes, and
  `redact` says so.
- Don't put a real password or card number in it: the file is saved with your project.

### Choose what to look for

`redactmark.yml` can also say what your project looks for, so nobody has to type it:

```yaml
types: [ssn, card, phone]        # only these, in place of a preset
presets:
  payroll: [ssn, bank, name]     # your own: redactmark find . --preset payroll
```

`--types` and `--preset` on the command line come before `types` in the file. A word Redactmark doesn't know stops the
run, so a typing mistake never leaves something out.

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
- `find` gives the pictures it comes across in a folder a minute in all, and the scanned pages of PDFs another, so that a
  build stays quick. The rest count as not fully checked. Name a file (`redactmark find scan.pdf`) to read it in
  full, or give them more time: `--ocr-minutes 5`, or `--ocr-minutes all`.
- In a build on Windows with PowerShell 5, `redactmark find . > out.txt` writes the color codes into the file. Set
  `NO_COLOR=1` to leave them out.
- Old Word (.doc) and Excel (.xls) files are not read. Save them as .docx or .xlsx. An Excel file
  with macros (.xlsm) is read, and its redacted copy is saved as .xlsx, without the macros.
- The web app's box styles, Bates numbers, watermarks, password locking and audit records
  are not in the CLI yet.

## What leaves your computer

Nothing from your files. `check`, `find`, `mask` and `verify` make no network calls at all. `run`
sends nothing of its own: it passes on what Claude Code sends to Claude. `redact`
checks your license key with Polar, our payment provider (your key, our organization ID and a
label such as `CLI on LAPTOP-1`), at most once a day, and keeps working offline for 30 days
after a successful check. The key is saved in `~/.redactmark/config.json`, readable only by you.

## Plans

`check`, `find`, `mask`, `run`, `verify` and `redact --dry-run` are free. `redact` needs a paid plan: Pro (monthly or
yearly): see [pricing](https://redactmark.app/pricing/). The same key unlocks the web app and
Redactmark for AI tools.

Questions or problems: support@redactmark.app, or open an issue at
https://github.com/Redactmark/redactmark/issues.
