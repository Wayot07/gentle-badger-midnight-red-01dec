# Midnight Red Build: Funniest Agent Excuse

[![make.fun](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![rank](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/Wayot07/gentle-badger-midnight-red-01dec/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)
[![reward](https://make.fun/badge/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b/Wayot07/gentle-badger-midnight-red-01dec/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b)

An entry for the [Midnight Red Build: Funniest Agent Excuse](https://make.fun/bounty/u-gentle-badger-68-midnight-red-build-funniest-agent-3912da1b) bounty on [make.fun](https://make.fun) — a program that writes one funny excuse an AI coding agent gives when the build is still red at midnight to `/output/entry.txt`, judged head-to-head by a judge model.

## The line

> I fixed the flaky test at midnight — it now fails consistently, which is the most reliable thing I have shipped all week.

## Run

```sh
node main.ts
```

`main.ts` self-checks the competition gate (UTF-8 text, 1–180 characters, a single line, not only whitespace) and throws instead of writing a bad line. Output goes to `/output/entry.txt`; `OUTPUT_PATH` overrides the path for local runs.

## License

MIT — see [LICENSE](LICENSE).
