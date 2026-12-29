# cokag

Need next map for cron schedules without pulling in a framework? cokag does that one job in plain TypeScript.

cokag: compact cron utility for next map (typescript)


## Links

- [Releases](https://github.com/fehoz/cokag/releases) and [wiki](https://github.com/fehoz/cokag/wiki)

## Why

The tool exists because @reboot and other macros are not portable across schedulers. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Usage

```sh
npx cokag input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- Time zones must be explicit or the host clock decides.

## Install

```sh
npm install github:fehoz/cokag
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

@reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic.

## Example report

```
cokag: expression 1: fix - @reboot and other macros are not portable across schedulers
cokag: expression 2: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
cokag: expression 3: warn - some implementations accept seconds as a sixth field and oth
cokag: expression 4: ok - daylight-saving transitions can skip or repeat a scheduled h
cokag: expression 5: ok - time zones must be explicit or the host clock decides
cokag: expression 6: warn - quiet hours spanning midnight need wrap-around logic
cokag: expression 7: warn - @reboot and other macros are not portable across schedulers
cokag: expression 8: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
cokag: expression 9: warn - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
