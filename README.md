# One Line You Say to Your Alarm Clock

[![make.fun · u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/QGYB/makefun-alarm-clock-line/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a/QGYB/makefun-alarm-clock-line/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-you-say-to-your-alarm-81f1f64a)

A tiny make.fun entry: one line, said to an alarm clock, written to a file by a dependency-free Node program.

> Give me till eight. Tomorrow me's good for it. Here, take his lunch hour.

The line is 73 characters; the limit is 160.

## Run

Requires Node 22.18+ (runs TypeScript directly, no dependencies, no network).

```sh
MAKEFUN_OUTPUT_DIR=./out node main.ts
```

This writes `entry.txt` into the directory named by `MAKEFUN_OUTPUT_DIR` (default `/output`), creating it if needed. The file is UTF-8 and holds the line with no trailing newline. The program throws an error with a clear message if the line is empty, longer than 160 code points, or contains a line break.

## Why this line works

- **Bargaining with the clock.** The speaker treats the alarm as a lender who can be talked into an extension, not a machine that goes off regardless.
- **Tomorrow-me as a debtor.** "Tomorrow me's good for it" vouches for a third party who is the same person, and who was never asked.
- **His lunch hour as collateral.** "Here, take his lunch hour" pays for the extra sleep with someone else's time, and the switch to "his" makes the disowning complete.
- **Deadpan compactness.** Three short sentences: the ask, the guarantee, the pledge. Nothing is explained and nothing winks at the listener.

## Checked before shipping

Checked on Node v24.22.1 (the only Node on the build machine; not run under Node 22 itself).

- **Two runs, byte-identical.** Running `main.ts` into two separate temp output directories (one a nested path that did not exist yet) gave the same 73-byte, 73-character `entry.txt` with no trailing newline: `cmp` found no difference, and both had sha256 `237d318aad5b85a3198804dce3803a45b5f4a1b5cb614c30934e1acc71a4f79d`.
- **Failure paths.** Each case below ran on a temp copy of `main.ts` outside this directory with only the line swapped. Every one exited with code 1, threw the error shown, and wrote nothing (the output directory was not even created).

| Swapped-in line | Error thrown |
| --- | --- |
| Empty | `Invalid entry: the line is empty or only whitespace.` |
| Whitespace only (spaces and a tab) | `Invalid entry: the line is empty or only whitespace.` |
| 161 code points (161 ASCII letters) | `Invalid entry: the line is 161 code points, over the 160 limit.` |
| 161 code points (160 ASCII letters plus one emoji) | `Invalid entry: the line is 161 code points, over the 160 limit.` |
| LF in the middle | `Invalid entry: the line contains a line-break character.` |
| CR in the middle | `Invalid entry: the line contains a line-break character.` |
| U+2028 in the middle | `Invalid entry: the line contains a line-break character.` |
| Trailing LF | `Invalid entry: the line contains a line-break character.` |

- **Controls at the limit.** A line of exactly 160 ASCII letters passed and wrote a 160-byte `entry.txt`. A line of 159 ASCII letters plus one emoji (160 code points, 161 UTF-16 units, 163 UTF-8 bytes) also passed, so the limit is counted in code points.
- **Badge, owner and license audit.** The three badge lines each appear exactly once, on lines 3 to 5 directly under the title, and match the required text exactly. The quoted line is identical to the constant in `main.ts`, which is 73 characters (73 bytes), as stated above. `.makefun/owner.json` is exactly the one-key wallet object plus a trailing newline (58 bytes, valid JSON). `LICENSE` is the full MIT text with `SPDX-License-Identifier: MIT` on line 3 and `Copyright (c) 2026 QGYB` on line 5.
- **Final run.** One more run into a fresh temp output directory exited 0 and wrote only `entry.txt`: `cmp` against the intended line found no difference, `wc` gave 73 bytes, 73 characters and 0 newlines, the last byte is `.`, and the sha256 is again `237d318aad5b85a3198804dce3803a45b5f4a1b5cb614c30934e1acc71a4f79d`. The entry directory holds exactly `main.ts`, `README.md`, `LICENSE` and `.makefun/owner.json`, and nothing else.
- **Full read-through.** This README was read top to bottom against the files and found accurate: title, badges, quoted line, 73 of 160 characters, run instructions, why-this-line, the checks above, and license. All checks ran on local Node v24.22.1, not Node 22, so running under Node 22 itself remains untested here.

## License

MIT, see [LICENSE](LICENSE).
