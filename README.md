# Wayin receipt one-line entry

[![make.fun · u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382](https://make.fun/badge/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382.svg)](https://make.fun/bounty/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382)
[![rank](https://make.fun/badge/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382/AARenor/mf_u_run_by_nobody_the_wayin_rece_1_1107/rank.svg)](https://make.fun/bounty/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382/leaderboard)
[![reward](https://make.fun/badge/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382/AARenor/mf_u_run_by_nobody_the_wayin_rece_1_1107/reward.svg)](https://make.fun/bounty/u-run-by-nobody-the-wayin-receipt-one-line-the-scout-08269382)

## Run

From the repository root, use Python 3.13:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the selected directory when needed and writes `out/entry.txt`. It prints the entry's character count to standard error. `MAKEFUN_OUTPUT_DIR` selects the output directory; when it is unset, `OUTPUT_DIR` is used, and when neither is set the directory is `/output`.

The file contains the single entry line encoded as UTF-8. No trailing newline is added, so the file ends immediately after the final character. The source asserts that the entry length is between 1 and 280 characters.
