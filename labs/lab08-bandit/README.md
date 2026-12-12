# Lab 8 — Bandit 0–12, and my first bash script

Pair: Kim / — · Date: 2026-12-12

## Levels

| Level | Command | Reasoning (one sentence) |
| :--- | :--- | :--- |
| 0 → 1 | `cat readme` | The level goal states the password is stored in `readme` inside the home directory, which `ls` confirmed and `cat` prints directly. |
| 1 → 2 | `cat ./-` | Because `cat` interprets a standalone `-` as standard input, prefixing the relative path `./-` forces `cat` to open the file literally named `-`. |
| 2 → 3 | `cat "./--spaces in this filename--"` | Double-quoting the filename keeps the shell from splitting on spaces, and the `./` prefix stops leading dashes from being parsed as command flags. |
| 3 → 4 | `ls -la inhere && cat "inhere/...Hiding-From-You"` | Plain `ls` hides dot-prefixed entries, so `ls -la inhere` exposed the hidden file inside `inhere` so `cat` could read it. |
| 4 → 5 | `file ./inhere/* && cat ./inhere/-file07` | Running `file ./inhere/*` inspected the content headers of every dash-prefixed file and pinpointed the single `ASCII text` entry among binary data files. |
| 5 → 6 | `find ./inhere -type f -size 1033c ! -executable -exec cat {} +` | `find` filters regular files under `inhere` matching the exact size of 1033 bytes (`1033c`) and non-executable permission (`! -executable`), passing the match to `cat`. |
| 6 → 7 | `find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null -exec cat {} +` | Searching from `/` by owner `bandit7`, group `bandit6`, and 33-byte size locates the target file system-wide while `2>/dev/null` hides permission errors on restricted directories. |
| 7 → 8 | `grep "millionth" data.txt` | `grep` filters `data.txt` down to the single line containing the clue word `millionth`, where the password appears right beside it. |
| 8 → 9 | `sort data.txt \| uniq -u` | Because `uniq -u` only detects unique lines when duplicates are adjacent, `sort` groups identical lines first so `uniq -u` prints the sole non-repeating line. |
| 9 → 10 | `strings data.txt \| grep "===="` | `strings` extracts printable ASCII sequences from the binary `data.txt`, and `grep "===="` narrows them to the readable markers preceding the password. |
| 10 → 11 | `base64 -d data.txt` | Since the goal specifies `data.txt` is Base64-encoded, `base64 -d` decodes the encoded text back into readable plain text. |
| 11 → 12 | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | ROT13 shifts uppercase and lowercase Latin letters by 13 positions, so `tr` maps `A-Za-z` to `N-ZA-Mn-za-m` to reverse the substitution cipher. |
| 12 → 13 | `cd "$(mktemp -d)" && xxd -r ~/data.txt \| gunzip -c \| bunzip2 -c \| gunzip -c \| tar -xOf - \| tar -xOf - \| bunzip2 -c \| tar -xOf - \| gunzip -c` | Working inside a writable `mktemp -d` directory and checking each unpacked stage with `file` revealed the exact sequence of `xxd -r`, `gzip`, `bzip2`, and `tar` layers down to plain ASCII text. |

## The script

`scripts/bandit.sh` connects to `bandit.labs.overthewire.org` on port `2220` as `bandit<level>` and lets `ssh` ask for the password interactively so no credentials are ever stored in the script. Call it after `chmod +x scripts/bandit.sh` by passing a single level number: `./scripts/bandit.sh <level>` (for example, `./scripts/bandit.sh 5`).

It performs three validation checks before invoking `ssh`, writing every refusal message to standard error (`>&2`) and exiting with status `1`:
1. **Argument count (`$# -ne 1`):** refuses missing or extra arguments instead of connecting with a malformed username or silently ignoring extra inputs.
2. **Numeric pattern (`[[ ! "$level" =~ ^[0-9]+$ ]]`):** ensures the argument contains only digits before using it in arithmetic evaluation or building the SSH username.
3. **Valid level range (`(( 10#$level > 34 ))`):** rejects numbers above Bandit's maximum level (`34`), while `10#` forces base-10 evaluation so leading zeros like `08` or `09` do not fail as invalid octal numbers in Bash.

The script replaces the manual `ssh bandit<N>@bandit.labs.overthewire.org -p 2220` command that had to be retyped between every row in the table above with only `<N>` changing.

## What did not work the first time

On **Level 4 → 5**, I first entered `cd inhere` and ran `file *`, which immediately failed with an `invalid option` usage error from `file`. Because the files in `inhere` were named `-file00` through `-file09`, the shell expanded `*` before running `file`, causing `-file00` to be parsed as command-line flags instead of a path; fixing it with `file ./inhere/*` taught me that prefixing paths with `./` prevents leading dashes in filenames from being treated as options.

## Evidence

- `evidence/script-run-level-5.txt` — recorded `script` session of `./scripts/bandit.sh 5` connecting as `bandit5`, running `whoami`, and exiting cleanly
- `evidence/script-run-no-argument.txt` — refusal message on `stderr` and `exit code: 1` when called with no arguments
- `evidence/shellcheck-clean.txt` — clean `shellcheck scripts/bandit.sh` verification with zero warnings and `exit code: 0`
