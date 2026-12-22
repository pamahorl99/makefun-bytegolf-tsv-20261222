# Byte Golf: Sort TSV Rows by Column Two

[![make.fun · u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/pamahorl99/makefun-bytegolf-tsv-20261222/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259/pamahorl99/makefun-bytegolf-tsv-20261222/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-byte-golf-sort-tsv-rows-by-4bf8a259)

Byte-golf entry: reads the single file in `MAKEFUN_INPUT_DIR` (default `/input`), sorts TSV rows stably by the second field with numeric-aware ordering (digit runs compared by value via zero-padding, other characters by code), and writes the sorted rows to the matching `.out` file in `MAKEFUN_OUTPUT_DIR` (default `/output`).

Run: `node main.ts` with the input/output environment variables set as above.
