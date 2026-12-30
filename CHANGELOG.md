# Changelog

Newest first. To update, run `npm install -g redactmark@latest` for the CLI, or
`npx @redactmark/mcp@latest update` for the AI tools.

## 2026-12-30

**AI tools 0.3.1**

- You can use the AI tools for free now. Without a key, your AI app can read files masked, mask text and check
  redacted copies.
- With Pro, the file guard stops AI apps from opening private files themselves.
- With Pro, setup can protect Documents, Desktop and Downloads too. You can leave out folders and files in them.
- With Pro, name maps keep the same placeholders in every session.
- New command `history`: shows what your AI apps read through Redactmark.
- It reads PowerPoint, OpenDocument, RTF, email, contact and calendar files.
- A new name finder recognizes many more company names. It runs on your computer.
- Files with the real details filled in can only be saved as .txt, .csv or .tsv, in a protected folder.

Fixes:

- It finds a private key even if part of it is missing.
- There are fewer false alarms in code, and scans are read faster.
- If you removed a device in the customer portal and use it again, Pro stays on as long as you have a free one.
- Other small improvements and fixes.

## 2026-12-29

**CLI 0.10.1**

- Security improvements on Windows.

## 2026-12-27

**CLI 0.10.0**

- `redactmark run --hide` puts labels such as `[SSN 1]` in place of private details and lets Claude Code carry on,
  instead of stopping it. It's part of Pro, for your own projects.
- Builds of your own projects don't use up one of your devices any more.
- `run` can look for names, organizations and years. Try it with `--report` first.
- With `--add name`, everything under a heading such as "First name" or "Assigned to" counts as a name, in CSV,
  Excel, JSON and YAML files.

Fixes:

- `redact` no longer refuses to save a copy because a short name is also part of another word, such as "Al" in
  "total". If a name is also an ordinary word, such as "Will", the word stays in the copy and `redact` says so.
- An email address with a word such as "case" in it isn't mistaken for a case number any more.
- `redactmark key set` and `key remove` don't empty a settings file that has a typo in it.
- Improvements to how numbers in scans and pictures are found and covered.
- Other small improvements and fixes.

**CLI 0.9.0**

- A new name finder recognizes many more people and organizations, and more names that aren't English
  (`--add name,org`). It runs on your computer. You may see names that weren't listed before, and some of the
  organizations will be wrong, so look them over.
- In a project with a lot of code, looking for names takes about twice as long as before.
- If names can't be checked, `find` lists the file as not read and ends with exit code 2. `mask` and `run` stop.

Fixes:

- `find` and `mask` are much faster on long files with a lot of private details in them.
- Pro stays on if the license server has a problem. If you removed this computer from your devices, Pro comes
  back as long as you have a free one.
- `redactmark key set` and `key remove` keep your other settings.
- `mask` and `find -` warn you if Windows PowerShell 5 seems to have changed letters such as é.
- Other small improvements and fixes.

## 2026-12-25

**CLI 0.8.1**

Fixes:

- A private key is found even if part of it is missing, for example when only the first or last lines were
  copied.
- `run` also stops Claude Code when it reads only the middle of a private key file.

**CLI 0.8.0**

- New command `run`: `redactmark run -- claude -p "Review this change"` starts Claude Code in a build, and
  stops it before it sends private details to Claude. `--report` only lists what is found. Free.
- On GitHub, there is a step for it: `Redactmark/redactmark-action/guard@v1`.
  [How it works](https://redactmark.app/docs/cli/run/).

**CLI 0.7.0**

- New command `mask`: `npm test 2>&1 | redactmark mask` passes a log on with its private details swapped
  for labels, such as `[Password 1]`. Free.
- Help for one option: `redactmark help --since`. An option without its value says what can follow.
- Long files are searched for names in about half the time.

If a script of yours uses the CLI, check this: a misspelled finder under `finders` in `redactmark.yml` now
ends with exit code 2. It was only a warning before.

Fixes:

- `redact` says when it found nothing to redact. A text, code or CSV file then gets no copy, because it
  would be the same as the original.
- `redact` leaves private details out of the copy's name, and out of the names of Excel tabs and tables.
- A CSV file with formulas gets a note, because what Excel shows for them is not searched.
- A password on the line below its label is found.
- Phone numbers with an extension, UK and German addresses, dates such as "March 3rd, 1980" and numbers
  with unusual spaces are found whole.
- Grainy scans are cleaned up before they are read.

**AI tools 0.2.5**

- Fixes and security improvements.

## 2026-12-24

**CLI 0.6.0**

- `fix` is now called `redact`. `fix` still works, but a later version will remove it.
- `find --staged` searches only the lines you are about to commit, so a git hook can stop a password.
  `find --since <commit>` does the same for a branch or a pull request.
- `redactmark baseline .` writes down how many problems each file has now, never the values. Later runs
  of `find` fail only on new ones.
- `find -` searches text from a pipe: `git diff | redactmark find -`.
- `--preset code` looks for passwords, keys, card and Social Security numbers. You can make your own
  presets in `redactmark.yml`. `redactmark types` lists everything that can be found.
- Every command has its own help, such as `redactmark find --help`. Short options: `-o` for `--out`,
  `-n` for `--dry-run`, `-q` for `--quiet`. `--no-color` turns color off.
- Scans and pictures are read faster. In a folder, `find` spends a minute at most on pictures and
  another on scanned PDF pages. `--ocr-minutes` changes that.
- Improvements and fixes.

If a script of yours uses the CLI, check these. They now end with exit code 2:

- An option the command has no use for, such as `find --out x`. It was ignored before.
- `--json` and `--sarif` together, and a second file after `verify`.
- `find` with nothing to look for, such as an empty `--types`. It ended with 0 before.
- `allow` when it added nothing. It ended with 1 before.

There was no public 0.5.1. Everything in it is in 0.6.0.

**AI tools 0.2.4**

- Improvements and fixes.

**CLI 0.5.0**

**`find` looks for more and in more files, so a build that passed before can fail.** To leave a
false alarm out, use `redactmark allow`, below.

- Finds passwords and keys the way each language and settings file writes them: Kubernetes, Docker,
  Terraform, Ansible, Java, C, C++, Rust, C#, Go, PHP, Ruby, SQL, XML, shell commands and more.
- Reads every plain-text file in a folder, such as `Dockerfile`, `Makefile` and `.bashrc`.
- Finds national ID numbers, and a person's own numbers after a label, such as patient and policy
  numbers, by default. Names in more languages when `name` is on.
- Leaves out lines that only point to a password, such as `password: string`, Terraform's
  `var.db_password` and Ansible's `!vault`. Simple made-up passwords in tests and docs are counted
  instead of listed. `--examples` lists them.
- New: `redactmark allow <file>:<line>` leaves a false alarm out of the next runs. `redactmark.yml`
  holds what is allowed or always listed, by folder, file, kind, text or pattern.
- Shows what was found first, in color. `--verbose` names every file it read or skipped. On GitHub
  Actions, notes appear beside the lines. If a script reads the text output, use `--json` instead,
  because the layout changed. Exit codes are the same.
- A very tall picture no longer ends the run, and a file that was only partly readable no longer
  counts as clean.
- **Redact these again if you used an earlier version:** code with a typed password, such as
  `const password: string = "…"`, because `fix` left the password in the copy. Also Excel files with
  an empty entry in their list of texts, and Word files with an empty smart tag, which some other
  programs write.

There was no public 0.4.0, 0.4.1 or 0.4.2. Everything in them is in 0.5.0.

## 2026-12-23

**CLI 0.3.1**

- **Redact these again if you used 0.3.0 or earlier:** Excel files with formulas that read a redacted
  cell, text boxes, charts, a data model, Power Query, embedded files or links to other workbooks, and
  Word files with charts, embedded files, mail merge, citations, form controls or macros. A copy could
  keep some of the original details.
- `fix` leaves out hidden tabs, rows and columns, and says which. `--keep-hidden` keeps them.
- `find` and `fix` read text boxes, shapes, chart titles and SmartArt in Excel files.
- Word and Excel files written by other programs are read in full.
- Copies of some Word files that did not open now do.

**AI tools 0.2.3**

- Text boxes, shapes, chart titles and SmartArt in Excel files are read and redacted. The answer names
  one that can't be read.
- Redacted Excel copies leave out hidden tabs, rows and columns unless you ask to keep them.

## 2026-12-22

**CLI 0.3.0**

**A build that passed before can fail**, because files that were skipped before are checked now.

- `check` reads CSV and TSV files. Before, it called every CSV file clean without looking in it.
- Files and folders that start with a dot, such as `.env`, are read.
- No part of a found value is printed unless you add `--show-values`. Earlier versions showed the
  first character and the last two, so older build logs may hold parts of values.
- `--show-values` is refused in builds. `--hide-names` leaves out file, tab and picture names.

## 2026-12-17

- **CLI 0.2.0:** Excel, CSV and TSV files, and stand-ins such as Person 1 with `--style standin`.
- **CLI 0.2.1:** reads over 100 kinds of text, log and code files. `check` reads text files too.
- **AI tools 0.2.0:** Excel, CSV and TSV files, and long files in pages.
- **AI tools 0.2.1:** ID numbers after a label, IP addresses, IBANs, Canadian SINs and postal codes, and
  passport numbers. Any plain-text file is read.
- **AI tools 0.2.2:** national ID numbers from the UK, Australia, India, the Netherlands and Spain, and
  vehicle identification numbers.

## 2026-12-16

- **CLI 0.1.0** (`redactmark` on npm): `check`, `find`, `fix` and `verify` for PDFs, Word
  files, pictures and text files, with JSON and SARIF output and exit codes for automated jobs.
- **Redactor:** a match found more than once is shown as one row with a count; reason pickers
  appear only when needed; form fields in Hidden file details can be shown on the page; large
  photos are read faster and work on iPhone.
- **CLI 0.1.1 and AI tools 0.1.4:** need Node.js 22.13 or later.

## 2026-12-15

- **Launch:** paid plans open at redactmark.app.
- **AI tools 0.1.2** (`@redactmark/mcp` on npm).
