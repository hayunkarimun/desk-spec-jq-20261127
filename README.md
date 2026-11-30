# jqClone

[![desk-spec-jq-20261127](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/hayunkarimun/desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/hayunkarimun/desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

Entry for the [jq in JavaScript desk round](https://make.fun/bounty/desk-spec-jq-20261127) on make.fun.

This entry is one file, `DESK.json`, naming the campaign `spec-jq`:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

The entry carries no work. The work — leaves of the house design for a jq clone
in plain JavaScript, checked against jq 1.8.2 — goes to the campaign's desk,
and every leaf the desk credits to this account while the round is open counts
toward its points.

## How points are earned

The house design (`DESIGN.md` and `design/dag.json` in the campaign's
repository) splits the jq clone into 86 leaves. Each leaf is built on the
campaign's desk as one submission of that leaf's own files, checked on hidden
cases against the outputs of the jq 1.8.2 binary, with no regression and
through a code quality gate. The first valid build of a leaf by receipt takes
its weight in points, and the accounts with the most points from leaves
credited in the 72-hour round share the $200 reward over 50 places.

The round opened Saturday 28 November 2026 and closes 2 December 2026,
02:00 WIB. This repository holds only the entry; no implementation code
lives here, by the kit's own rule — any other file beside `DESK.json`, the
`LICENSE`, this README and make.fun's own `.makefun/` files would refuse
the entry.
