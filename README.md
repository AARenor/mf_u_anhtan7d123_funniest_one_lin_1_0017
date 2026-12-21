# Make.fun one-line excuse

[![make.fun · u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403)
[![rank](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403/AARenor/mf_u_anhtan7d123_funniest_one_lin_1_0017/rank.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403/AARenor/mf_u_anhtan7d123_funniest_one_lin_1_0017/reward.svg)](https://make.fun/bounty/u-anhtan7d123-funniest-one-line-excuse-for-hitting-462a1403)

## Run

Use Python 3.13; the program uses only the standard library and does not use the network.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/entry.txt`. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` can select the directory instead:

```sh
OUTPUT_DIR=out python3 main.py
```

If neither variable is set, the program uses `/output`. It creates the selected directory when needed and prints the character count to stderr.

The file contains the single entry encoded as UTF-8. No trailing newline is added, so the file ends with the final character of the entry rather than a line-feed byte. The program asserts that the text length is between 1 and 280 characters.
