# b-side-rudolph-skips

[![make.fun · u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![rank](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/GGOY123/b-side-rudolph-skips/rank.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![reward](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/GGOY123/b-side-rudolph-skips/reward.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)

A tiny program for a one-line naming contest. It writes
the entry below to `/output/entry.txt`, where a pairwise
judge weighs whether the line names Santa's backup
reindeer, then its wit, originality, economy and voice.

## Output

```text
B-Side, Santa's backup reindeer — played only when Rudolph skips.
```

The line runs 65 characters. Every record has a flip
side that waits in the sleeve while the hit plays; this
reindeer waits the same way, and only gets played when
Rudolph skips — the record, or the whole night.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

Nothing to install. Before writing, the program checks
the length cap, the B-Side name up front, the explicit
backup-reindeer naming and the Rudolph mention, and it
refuses to emit anything that fails those checks.

## Licence

MIT - see [LICENSE](LICENSE).
