---
type: Reference
date: 2026-12-13
tags: [ website, reference, bash ]
url: https://hofstede.it/shell-tricks-that-actually-make-life-easier-and-save-your-sanity/
---

# shell tricks that make your life easier

A collection of [[bash-bourne-again-shell]] tips.
These mostly consist of keybindings in the default readlline emacs-mode, which do not apply to my vi-mode shell.

Here are the tricks I did not know about.

## Tricks

### Generic bash

#### `> file.txt`

This empties a file completely without deleting and recreating it.
Why does this matter?
It preserves file permissions, ownership, and doesn’t interrupt processes that already have the file open.
It’s much cleaner than `echo "" > file.txt` (which actually leaves a newline character) or `rm file && touch file`.

#### `fc`

This is the same as my `<v>` keybinding, except that its for the previous command, opening it in an editor.

The Renaming Trick & Brace Expansion

Brace expansion is pure magic for avoiding repetitive typing, especially when doing quick backups or renames.

#### The Backup Expansion

Need to edit a critical config file and want to make a quick backup first?

```bash
cp pf.conf{,.bak}
```

The shell expands this seamlessly into:

```bash
cp pf.conf pf.conf.bak
```

#### The Rename Trick

```bash
mv filename.{txt,md}
```

This expands to:

```bash
mv filename.txt filename.md
```

Fast, elegant, and makes you look like a wizard.

#### `command |& tee file.log`

This logs everything a `command` outputs on stdin and stderr to the screen and a file.

### Bash scripts

- `set -e`:
  Exit on error.
  Very useful, but notoriously weird with edge cases (especially inside conditionals like `if` statements, `while` loops, and pipelines).
  Don't rely on it blindly as it can create false confidence.
  (Pro-tip:
  consider `set -euo pipefail` for a more robust safety net, but learn its caveats first.)

- `set -u`:
  Treats referencing an unset variable as an error.
  This protects you from catastrophic disasters like `rm -rf /usr/local/${MY_TYPO_VAR}/*` accidentally expanding into `rm -rf /usr/local/*`.

## References

<https://hofstede.it/shell-tricks-that-actually-make-life-easier-and-save-your-sanity/>
