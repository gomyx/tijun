# tijun

tijun is a TypeScript tool that checks Git commit logs for commit subjects that break the usual rules and prints a short report you can diff in CI.

Reads `git log --oneline` output and reports long subjects, trailing periods, lowercase starts and fixup commits.

## Install

```sh
git clone https://github.com/gomyx/tijun
cd tijun
```

It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.txt
```

Pass several files at once, or `-` to read standard input. From your own code:

```ts
import { readFileSync } from "node:fs";
import { check } from "./index.ts";

for (const f of check(readFileSync("sample.txt", "utf8"))) console.log(f.line, f.message);
```

## What it checks

- A subject longer than 72 characters, or one that ends with a period.
- A subject that starts with a lowercase letter, unless it uses a `type(scope):` prefix.
- A `WIP`, `fixup!` or `squash!` commit that was meant to be squashed.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.txt` file in this repository prints:

```text
sample.txt:3: subject ends with a period
sample.txt:4: work-in-progress or fixup commit
sample.txt:5: subject is 92 characters (limit 72)
sample.txt:5: subject starts with a lowercase letter
sample.txt:6: subject starts with a lowercase letter
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when tijun finds commit subjects that break the usual rules in your Git commit logs, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. tijun only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

Git shows only the subject line in many views, and tools truncate it around 72 characters. fixup! and squash! commits are meant to be folded in by git rebase --autosquash before merging. Conventional Commits prefixes such as feat: and fix: start in lowercase by design. The leading hash from --oneline output is stripped before any check.

## Limitations

It checks subjects only, not message bodies.

## License

MIT. See [LICENSE](LICENSE).
