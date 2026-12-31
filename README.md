# DL WS 2026/27 Competition: Flower Classification

Every push to main is evaluated on our hidden test set within a few minutes; the result also appears on the pushed commit.

A push whose evaluation succeeds for at least one track is a submission; every team has 5. Teams with a submission before 23.12.2026 get 1 more (Christmas bonus). Failed evaluations do not count.

The tables show the best accuracy of each team per track, and the submission it comes from. Equal accuracies are ranked by which was reached first.

`sample_baseline` is not a team but the model from sample_submission.zip in your repository, to show what a submission scores. It has no rank.

Deadline: 03.02.2027 23:59 CET.

Last change: 2026-12-30 23:59 UTC

## Fast networks (fewer than 100,000 parameters)

| Rank | Team | Best accuracy | Parameters | Submission | Commit | Pushed (UTC) | Submissions used |
|---:|---|---:|---:|---:|---|---|---:|
| 1 | `still-training` | 95.89% | 99,803 | 2 | `058e852` | 2026-12-27 00:53 | 2 of 6 |
| 2 | `lonely-neuron` | 95.59% | 99,299 | 3 | `117b417` | 2026-12-30 22:50 | 3 of 6 |
| 3 | `puranpoli-ani-modak` | 94.86% | 98,785 | 3 | `bc50a37` | 2026-12-28 18:38 | 3 of 6 |
| 4 | `touching-grass-is-necessary` | 93.54% | 98,729 | 5 | `8c58b67` | 2026-12-27 23:23 | 5 of 6 |
| 5 | `pip-install` | 92.95% | 94,252 | 2 | `8e940c7` | 2026-12-27 12:04 | 2 of 6 |
| 6 | `snail` | 90.01% | 97,853 | 2 | `8123fd7` | 2026-12-17 12:05 | 2 of 6 |
| 7 | `doritos` | 83.11% | 94,761 | 2 | `c4b9636` | 2026-12-15 18:15 | 2 of 6 |
| 8 | `dart-lovers` | 76.80% | 97,809 | 1 | `a026765` | 2026-12-23 19:12 | 1 of 6 |
| – | `sample_baseline` | 35.68% | 90,625 | 1 | `db1b72a` | 2026-12-08 10:32 | 1 of 6 |

## Large networks (fewer than 25,000,000 parameters)

| Rank | Team | Best accuracy | Parameters | Submission | Commit | Pushed (UTC) | Submissions used |
|---:|---|---:|---:|---:|---|---|---:|
| 1 | `pip-install` | 99.41% | 22,070,417 | 2 | `8e940c7` | 2026-12-27 12:04 | 2 of 6 |
| 2 | `puranpoli-ani-modak` | 99.12% | 21,643,409 | 1 | `0ee2983` | 2026-12-22 12:14 | 3 of 6 |
| 3 | `snail` | 98.97% | 21,593,489 | 2 | `8123fd7` | 2026-12-17 12:05 | 2 of 6 |
| 4 | `touching-grass-is-necessary` | 98.97% | 21,600,017 | 5 | `8c58b67` | 2026-12-27 23:23 | 5 of 6 |
| 5 | `mr-bean` | 98.83% | 21,750,545 | 1 | `2ecd092` | 2026-12-25 15:52 | 1 of 5 |
| 6 | `dl-dynasty` | 98.83% | 22,069,265 | 1 | `10e097c` | 2026-12-29 01:53 | 1 of 5 |
| 7 | `lonely-neuron` | 98.83% | 22,070,417 | 2 | `0323f21` | 2026-12-29 11:18 | 3 of 6 |
| 8 | `still-training` | 96.92% | 17,949,059 | 2 | `058e852` | 2026-12-27 00:53 | 2 of 6 |
| 9 | `doritos` | 93.54% | 21,293,393 | 2 | `c4b9636` | 2026-12-15 18:15 | 2 of 6 |

## Problems with the latest push

A push counts as a submission only if at least one of its tracks was evaluated. Check your submission before pushing with `python -m src.check_submission`.

| Team | Commit | Counts as submission | Track | Problem |
|---|---|---|---|---|
| `lonely-neuron` | `117b417` | 3 | large | timed out after 900 s |

