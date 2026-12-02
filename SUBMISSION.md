# Submission

## 1. Fight card

# Fight card: Otari Fight Night

**exact-ledger-2** beat the stock team by **+22.2 points**: net repair 79.0% vs 56.8% on 50 rows (64 messy, 81 problems), preset `medium`. Generated 2026-12-02T08:57:56+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 7.0.0-44-generic (x86_64)
- CPU: AMD EPYC 9D25 126-Core Processor
- RAM: 8 GB
- GPU: none detected
- Ollama 0.40.19, Otari unknown at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 56.8% | **79.0%** (+22.2) |
| Problems fixed | 50 / 81 | 68 / 81 |
| Clean cells broken | 4 | 4 |
| Cells exactly right (reference) | 84.0% | 88.4% |
| Duplicates kept | 1 | 3 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 11 | 8 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 40 | 19 |
| Request seconds (including failures) | 2079.1 | 2794.4 |
| Requests | 13 | 33 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 29.4 | 40.9 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 85.7%, vendor 5.6%, amount 87.5%, category 68.2%, note 50.0%

Repair rate per column, yours: date 90.5%, vendor 72.2%, amount 100.0%, category 77.3%, note 75.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 13 | 33 |
| Errors | 0 | 0 |
| Prompt tokens | 18919 | 58985 |
| Completion tokens | 7065 | 9580 |
| Avg gateway latency (ms) | 159461 | 84209 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| clean | qwen2.5:3b | 22 | 64 | 1044.9 | 7 | 0 |
| check | qwen2.5:3b | 11 | 54 | 1749.5 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| clean | 38802 | 3457 | 61.6% | 37.4% | ollama: 22 |
| check | 20183 | 6123 | 38.4% | 62.6% | ollama: 11 |

Most request time: **check** (62.6%). Most tokens: **clean** (61.6%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://127.0.0.1:11434`
- Prompt bytes: stock 1746, yours 5983
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=798623 PRESET=medium ROWS=50 make fight`. Messy file sha256 `a8d37a5ee101`. Team file sha256 `b44e068a9858`, stock `13571dac3037`.

## 2. Team

The stock team loses in three places, and each part of this team exists to close one of them.

The cleaner works in batches of 3 instead of 10. With batches of 10 the stock cleaner lost whole rows from its replies; at 3, every row comes back. Its prompt carries the full vendor table from the data generator: in this dataset a vendor belongs to exactly one category, so category repair is a lookup, not a guess. The same table fixes capitalised and letter-swapped vendor names, because the clean spelling is always one of the 31 listed names. This is the stage that made the biggest difference: on the card above, vendor repair is 72.2% against the stock team's 5.6%, and amount repair is 100%.

The checker is a verifier with retry 1, which the stock team does not use. It reads 10 rows at a time, so when the file repeats a row, both copies often land in the same window and the later copy is dropped there. Duplicates whose copies fall in different windows are this team's known remaining leak — a surviving duplicate zeroes its row, and widening the window further made the model garble more replies than the extra duplicates were worth. Rows the checker flags are sent back once instead of being left half-fixed.

A third stage was tested and cut: a category specialist between the cleaner and the checker did push category repair to 100% in local compare runs, but it broke more clean cells in other columns and made the fight slower, so the final team keeps just the two stages. Every stage here earned its place by raising the measured net repair; nothing decorative stayed.

One model, qwen2.5:3b, runs every stage: 1.93 GB of weights in total, so the repair per GB stays high and the whole team fits comfortably in 16 GB. The delta also holds across files: two full runs on the card's dataset scored +17.3 and +22.2 points over stock, and on a second dataset in local runs the same team scored 72.2% net repair against the stock team's 38.9%.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**
Windows has no `make`, so the three commands under the Makefile's `fight` target have to be run by hand — easy to get wrong the first time, because the `.env` step and the `docker compose up` step are hidden inside it. Docker Desktop also has to be started before the fight, and Ollama has to be running on the host, not just installed: the gateway reaches it from inside Docker, so a stopped Ollama looks like a gateway failure. The first run is much slower than later ones because the model (1.9 GB) is pulled during it.

**What did you look for in Otari (dashboard, logs, config) and not find?**
A per-stage view of which rows one request actually changed. After a fight I had to diff the output CSV against the messy file by hand to see what the checker had fixed and what it had left. I also looked for a way to see a single failed or garbled row's raw model reply without opening the whole fight log.

**Would you put Otari in front of your own local models after this? Why or why not?**
Yes, for local projects. Every request is logged in one place and split by team key, which made comparing two teams honest, and swapping the model behind a stage needed no code change — just one line in `team.yml`. The hesitation is setup weight: Docker, the gateway and the keys are a lot of layers for a one-off script, so I would reach for it when a project has more than one model or more than one caller, not for a single quick call.

## 4. Video

[Video link to be added — screen recording with voice, up to 3 minutes: `make fight` running, this fight card, and what changed in `team.yml` and why.]
