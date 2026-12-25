# b-side-rudolph-skips

[![make.fun · u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![rank](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/GGOY123/b-side-rudolph-skips/rank.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)
[![reward](https://make.fun/badge/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce/GGOY123/b-side-rudolph-skips/reward.svg)](https://make.fun/bounty/u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-santa-s-backup-reindeer-the-one-line-naming-ec9b84ce)

One line naming Santa's backup reindeer. This program writes
that entry to `/output/entry.txt` for pairwise judging:
naming Santa's backup reindeer first, then wit, originality,
economy and voice.

## Output

```text
B-Side, Santa's backup reindeer — played only when Rudolph skips.
```

65 characters. The B-side is the track nobody plays until the
hit stops; Rudolph skips, in both senses, and the backup
finally gets played.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit,
the B-Side name, the backup-reindeer naming and the Rudolph
mention before writing, and fails loudly rather than
emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
