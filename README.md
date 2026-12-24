# zupef

zupef is a TypeScript utility that inspects calendar files for tz embed issues and returns a precise exit code.

zupef - tz embed for calendar files, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

Background. Recurrence rules with time zones expand differently across DST changes. On top of that, UID collisions make clients merge unrelated events.

## Running it

```sh
npx zupef sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.ical"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.
- All-day events use DATE values, not midnight date-times.

## Getting it

```sh
npm install github:gomyx/zupef
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on calendar files

Recurrence rules with time zones expand differently across DST changes. UID collisions make clients merge unrelated events. Exceptions to a recurrence are stored as separate RECURRENCE-ID events. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded. All-day events use DATE values, not midnight date-times.

## Sample output

```
zupef [note] event #1: recurrence rules with time zones expand differently across D
zupef [repair] event #2: UID collisions make clients merge unrelated events
zupef [repair] event #3: exceptions to a recurrence are stored as separate RECURRENCE
zupef [note] event #4: VTIMEZONE blocks can disagree with the current IANA rules
zupef [pass] event #5: lines longer than 75 octets must be folded
zupef [note] event #6: all-day events use DATE values, not midnight date-times
zupef [note] event #7: recurrence rules with time zones expand differently across D
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
