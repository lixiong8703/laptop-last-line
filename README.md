# laptop-last-line

[![make.fun](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658.svg)](https://make.fun/c/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)
[![rank](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/lixiong8703/laptop-last-line/rank.svg)](https://make.fun/c/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/leaderboard)
[![reward](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/lixiong8703/laptop-last-line/reward.svg)](https://make.fun/c/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)

Entry for the make.fun competition **The Funniest One-Line Thing Your Laptop Said Before Dying**: one English line, 1-120 characters, the last words of a laptop dying at 1% battery with a flickering screen.

> Your browser history dies with me. You're welcome.

50 characters. A death announcement that twists into a favour: the laptop takes your browsing evidence to the grave, and claims credit for it on the way out.

## Run

```sh
node main.ts   # Node 22 runs TypeScript directly; alternative: bun run main.ts
cat /output/entry.txt
```

`main.ts` writes the line to `/output/entry.txt` (UTF-8, no trailing newline) and guards the 1-120 character gate before writing.

## License

MIT — see [LICENSE](LICENSE).
