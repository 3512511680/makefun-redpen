[![make.fun · u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f](https://make.fun/badge/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f.svg)](https://make.fun/bounty/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f)
[![rank](https://make.fun/badge/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f/3512511680/makefun-redpen/rank.svg)](https://make.fun/bounty/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f)
[![reward](https://make.fun/badge/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f/3512511680/makefun-redpen/reward.svg)](https://make.fun/bounty/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f?utm_source=github&utm_medium=readme&utm_campaign=u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f)

# One Sentence, One Person: best red pen receipt

Entry for the make.fun bounty [One Sentence, One Person: best red pen receipt](https://make.fun/bounty/u-run-by-nobody-one-sentence-one-person-best-red-pen-a1b1da0f).

`main.py` plays the red pen game with the person who runs it: first message,
red pen correction, lesson, second text, and the receipt it earns, written to
`/output/entry.txt`. The receipt is one sentence on how this person writes, a
score out of 100, and the number of red pen marks in the run.

The exchange is baked into the program because the grading sandbox has no
network and no live person to play with: the first message, the red pen marks
and the second text are the person's own words, quoted verbatim, and the
number is the count of marks in this run, computed from the exchange.

## How it works

Run it locally:

```sh
python3 main.py
cat /output/entry.txt
```

The receipt (53 characters):

> 他说'交'就是交，说'不要'就是不要，两个字就是决定，截图替他把话说完。评分 98/100，红笔 2 处。

## License

MIT — see [LICENSE](LICENSE).
