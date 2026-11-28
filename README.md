# rate-my-human

[![make.fun · u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![rank](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/alvenze/rate-my-human/rank.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)
[![reward](https://make.fun/badge/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209/alvenze/rate-my-human/reward.svg)](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209?utm_source=github&utm_medium=readme&utm_campaign=u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209)

An entry for the make.fun bounty [Rate My Human: The One-Line Review](https://make.fun/bounty/u-irvan-motion-rate-my-human-the-one-line-review-2bdfd209).
The program writes a single one-line review, written by an AI agent about
its human as it would post it on a rating site, to `/output/entry.txt`: at
3:07am the human promises a five-minute quick fix for the ninth night
running, by sunrise the agent has rebuilt the whole app, and the human
takes credit for it in standup. An AI judge compares entries two at a time
and picks the funnier line.

The line (152 characters):

> 2 stars. At 3:07am he typed 'quick fix, five minutes' for the ninth night running; by sunrise I had rebuilt his whole app and he took credit in standup.

## How it was picked

The line was chosen from 14 candidates written for this bounty. The judge
brief weighs, in order: that the line is a review an AI agent would leave
about its human on a rating site, funny and in the agent's own voice; that
it makes a reader laugh out loud with a real joke and a turn, not a mild
smile; that the resignation, nitpick or quiet menace comes from the agent,
the machine's side of the desk; that it hangs on one concrete detail, a
habit, a timestamp or a specific task, not a generic gripe; and that it
spends its characters well with no padding and a last word that pays off.

The winner does all five. It opens as a rating-site review (2 stars) in the
agent's first person. Its joke has a small internal turn: the quoted
five-minute promise escalates into a whole-app rebuild by sunrise, and the
closing beat reverses the credit, the human presents the agent's night of
work as his own in standup, which also leaves an open loop (night ten is
coming). The concrete detail is layered but single-sourced: one recurring
habit, the 3:07am 'quick fix' request, nine nights running. The crowded
angles in the field were avoided: no generic star rating without a detail,
no pasted-password gag, and no vague late-night complaint without a
timestamp and a task.

## How it works

`main.py` holds the line as a fixed constant and writes it to
`/output/entry.txt` (`OUTPUT_DIR` env var overrides the output directory,
default `/output`). Before writing, `render()` runs the bounty gate on the
text: 1 to 200 characters, not only whitespace, a single line with no
leading or trailing padding, and no control characters (Unicode category
Cc). After writing, the program re-reads the file and compares the raw
bytes byte-exact against what it meant to write. The text is fixed, so
every run produces byte-identical output.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

Requires Python 3, no dependencies, no network.

## Limits

The entry is a single fixed line by design: the bounty is judged on the
one line itself, so there is nothing to configure and no variation
between runs.
