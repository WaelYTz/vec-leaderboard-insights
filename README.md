# VEC Leaderboard Insights

<p>
  <img alt="top language" src="https://img.shields.io/github/languages/top/WaelYTz/vec-leaderboard-insights?style=flat-square">
  <img alt="last commit" src="https://img.shields.io/github/last-commit/WaelYTz/vec-leaderboard-insights?style=flat-square">
  <img alt="repo size" src="https://img.shields.io/github/repo-size/WaelYTz/vec-leaderboard-insights?style=flat-square">
  <img alt="license" src="https://img.shields.io/github/license/WaelYTz/vec-leaderboard-insights?style=flat-square">
</p>


**Which metric is holding a team back, and what is it worth in rank?**

A small, dependency-free tool for the [Virtual Embryo Challenge](https://virtualembryo.ai/challenge) (NeurIPS 2026),
where models predict how embryo cells develop. It reads the **public leaderboard** and answers three questions the
leaderboard page does not:

1. **Where are points still left?** For each board and metric: the field median, the top-10 median, the best score,
   and how many headline points even the leading teams leave on the table.
2. **Where do I stand?** Enter your score on each metric to get an estimated rank, your percentile on each metric,
   and the rank you would reach by gaining *N* points on one of them.
3. **How did the field move?** A GitHub Action stored one anonymised snapshot a day during the challenge.

**Live dashboard:** https://waelytz.github.io/vec-leaderboard-insights/ (no install; the calculator runs in your browser and sends nothing anywhere)

Submissions are closed and the board has not changed since 26 November 2026, so the dashboard shows the final board.

![Dashboard on the final board: spread of the scores, points left per metric, and the where-do-I-stand calculator](docs/screenshot.png)

It needs **no Challenge data and no account**. It only uses the numbers the public leaderboard
already shows, so it complements the data-side tools (veckit, validators, local scorers) and
does not duplicate them.

## What it shows on the final boards

From the newest snapshot in [`snapshots/`](snapshots/). Each board lists 200 teams, on a scale where 50 is the floor and
100 the ceiling. Run `vec-insights headroom` for the full tables.

| Board (hidden test set) | Best | 10th | Median listed | Metric with the most points left |
|---|---:|---:|---:|---|
| T1:test, single cells over time | 89.0 | 85.0 | 80.1 | `mmd_u`, 4.8 headline points |
| T2:heart:test_extrap, heart, extrapolation | 81.4 | 78.7 | 69.9 | `neighborhood_mmd`, 4.9 |
| T2:embryo:test_interp, embryo, interpolation | 84.2 | 81.5 | 76.3 | `neighborhood_mmd`, 4.5 |
| T3:bcatenin, beta-catenin knockout | 79.9 | 77.8 | 72.9 | `de_score`, 8.9 |

- **Finding the right genes after a knockout stayed the hardest part.** On T3, the top-10 median for `de_score` is
  only 70.3, and the metric carries 30% of the score. The size of the response (`severity_slope`) is nearly solved,
  with a top-10 median of 96.5.
- **Local tissue structure is the biggest gap on both T2 boards.** `neighborhood_mmd` carries 25% of the score, and the
  top-10 medians are 80.4 (heart) and 82.0 (embryo).
- **Overall growth is not the problem.** 48% of the listed teams reach 100 on `scale_log_ratio` for the heart board,
  and 32% for the embryo board.

## Install and use

Python 3.9+, no third-party dependencies.

```bash
pip install git+https://github.com/WaelYTz/vec-leaderboard-insights
# or: git clone ... && cd vec-leaderboard-insights && pip install .

vec-insights snapshot                 # fetch the public board -> snapshots/snapshot_<time>Z.json
vec-insights overview                 # one line per board
vec-insights headroom --board T1:test # per-metric table (omit --board for all boards)
vec-insights whereami --board T3:bcatenin \
    --metrics de_score=62 de_direction=66 severity_slope=95 mmd_u=70 variogram=72
vec-insights dashboard                # write docs/index.html (self-contained, works offline)
```

Add `--live` to `overview`, `headroom` or `whereami` to read the board directly instead of the
latest snapshot. `python -m vec_insights ...` works too.

Example `whereami` output (final board, shortened):

```text
Headline 73.01 -> estimated rank 100 of 200 listed teams
Points needed: top 1 +6.93, top 10 +4.83, top 50 +1.78

| Metric                          | Weight | Yours | Percentile | Headline gain (+5) | New est. rank |
| DE gene recovery (de_score)     | 0.300  | 62.0  | 10%        | +1.50              | 65            |
| Change direction (de_direction) | 0.250  | 66.0  | 2%         | +1.25              | 74            |
| Response magnitude              | 0.250  | 95.0  | 54%        | +1.25              | 74            |
| ...
```

Older snapshots still work: `vec-insights headroom --snapshot snapshots/<file>`. Until late October they hold the
validation boards (`T1:val`, `T3:gata4` and others).

Metric names per task:

| Task | Metrics (weight) |
|---|---|
| T1 | `de_score` .25, `de_direction` .25, `mmd_u` .30, `variogram` .20 |
| T2 | `de_score` .125, `de_direction` .125, `mmd_u` .15, `variogram` .10, `d2_shape` 1/12, `occupancy_dice` 1/12, `scale_log_ratio` 1/12, `neighborhood_mmd` .25 |
| T3 | `de_score` .30, `de_direction` .25, `severity_slope` .25, `mmd_u` .12, `variogram` .08 |

## How it works

- **Headline formula.** The weights come from the group weights on the
  [task pages](https://virtualembryo.ai/challenge/tasks). On the final boards they reproduce **every** published
  headline (800 of 800 rows). On two of the October validation boards for the heart, 181 and 199 of 200 rows matched;
  the rest sat up to about 1 point below the formula, so a component the public API does not show probably played a
  part. Every `headroom` report prints this check. `whereami` accepts `--headline` if you want to use the exact value
  the site gave you.
- **Missing metrics count as 50**, following the FAQ ("counts as zero skill").
- **Estimated rank** = 1 + the number of listed teams with a strictly higher headline.
- **Unclaimed** = weight × (100 − top-10 median). **Spread** = weight × (p90 − p10) over listed teams.
- **Scope.** The public board lists up to 200 teams per board, so percentiles and ranks are
  relative to those teams.

## Privacy and data use

- Only public, unauthenticated endpoints are read: the ones the leaderboard page itself uses.
  A snapshot is about 7 small requests.
- **Team names, affiliations and model strings are dropped before anything is written.** A snapshot
  row keeps only `rank, track, headline, metrics, scored_at`. A test (`test_fetch_snapshot_anonymises`)
  enforces this.
- No Challenge dataset files are read, stored or redistributed.

## Limitations

- It explains the leaderboard. It is not a scorer: use [veckit](https://github.com/aristoteleo/veckit) to score
  `.h5ad` files locally.
- Ranks are estimates against the up to 200 teams the public board lists.
- The weights are fixed in `weights.py`. If the organisers ever change them, the formula check shows mismatches.

## Development

```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[test]"
pytest -q        # 22 offline tests with synthetic fixtures; no network needed
```

The snapshot workflow is in [`.github/workflows/snapshot.yml`](.github/workflows/snapshot.yml). It ran daily during the
challenge and is now started by hand.
GitHub Pages serves `docs/` from the `main` branch.

## En bref (français)

**VEC Leaderboard Insights** lit le classement public du Virtual Embryo Challenge et indique, pour
chaque tableau, **sur quelle métrique il reste le plus de points à gagner**. Saisissez vos scores par
métrique (page de votre soumission) dans le tableau de bord pour obtenir votre **rang estimé** et le
gain de rang si vous amélioriez une seule métrique de *N* points. Aucune donnée du challenge ni compte
n'est nécessaire. Le challenge est terminé : le tableau de bord montre le classement final. Les noms d'équipes et affiliations sont supprimés avant tout enregistrement.
Installation : `pip install git+https://github.com/WaelYTz/vec-leaderboard-insights`, puis
`vec-insights overview`.

## Acknowledgements

Built for the Virtual Embryo Challenge community. The challenge, its metrics and the leaderboard
belong to the organisers (Qiu Lab, Stanford University, and collaborators). The data are credited
to Dr. Neil Chi's group at UC San Diego. This project is unofficial and not endorsed by the
organisers. Development was AI-assisted (Claude Code). The analysis and every number above were
produced by running the code in this repository.

MIT licence.
