# best_lineup

A Jupyter notebook that uses **simulated annealing** to pick the best outfield lineup
per formation from FIFA-18 player ratings. The included demo optimizes Argentina's
2018 World Cup squad across three formations (4-4-2, 4-5-1, 3-4-3).

## What it does

Each player has positional ratings drawn from the FIFA-18 dataset. The notebook:

1. Maps each player's preferred positions to three position groups (`def`, `mf`, `fw`).
2. Defines candidate formations as `(group counts, named slots)`.
3. Runs simulated annealing: it repeatedly shuffles a candidate lineup, scores it by
   summing the players' ratings in their assigned slots, and accepts or rejects the
   move with a temperature-dependent probability. The best-seen lineup is tracked and
   returned.

## Data

The notebook reads `CompleteDataset.csv`, the public
[FIFA 18 Complete Player Dataset](https://www.kaggle.com/datasets/thec03u5/fifa-18-demo-player-dataset)
from Kaggle (~18k players, ~7 MB). It is **not** committed to this repo (see
`.gitignore`). Download it and place `CompleteDataset.csv` in the repository root:

```bash
# Requires a Kaggle account + API token (~/.kaggle/kaggle.json)
kaggle datasets download -d thec03u5/fifa-18-demo-player-dataset
unzip fifa-18-demo-player-dataset.zip CompleteDataset.csv
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook build_formation.ipynb
```

Then run the cells top to bottom.

## How it works

- **Position mapping** — each player's `Preferred Positions` are bucketed into
  `def` / `mf` / `fw` (`get_positions`, `insert_positions`).
- **Formations** — `formation_dict` holds per-group counts and the named slot list
  for each formation.
- **Scoring** — `get_squad` sums each player's rating for the base position of their
  slot.
- **Annealing** — `anneal` accepts better lineups always and worse ones probabilistically
  (`acceptance_probability`), cooling the temperature over iterations while tracking the
  best lineup seen.

The RNG is seeded (`random.seed(42)`) so runs are reproducible.

## Limitations

- **No goalkeeper / only 10 slots.** Formations model the 10 outfield positions only,
  so the "best lineup" is not a legal 11-player XI. This is a known modeling
  simplification, not a bug.
- **No team chemistry / tactical fit** — players are scored independently by raw rating.
- Scope is the Argentina 2018 demo squad; adapting to other squads means editing the
  `squad` list and the nationality filter.

## License

[MIT](LICENSE)
