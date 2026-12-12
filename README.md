# fok-portal-data

Public client-side SQLite metric pack artifact (`fok_companion.sqlite.gz`) and content-addressed manifest
(`manifest.json`) powering the **Fill or Kill** research portal and Portfolio Companion web app
(https://substack.com/@fillorkillresearch).

## Contents

- `manifest.json` — Schema version, rubric version, dataset coverage, live scoreboard counts, and deterministic `pack_sha256`.
- `fok_companion.sqlite.gz` — Deterministic, vacuumed, gzip-compressed SQLite database containing public-tier audited metrics, strategy autopsies, Kill Ledger rules, and daily benchmark/survivor excess return vectors.
- `LICENSE` — Fill or Kill Proprietary Data & Impersonal Research Notice governing all contents of this repository.

> This repository is maintained as a single flat orphan commit on `main` to avoid binary history bloat.
> All data is provided strictly for impersonal research and educational inspection under [`LICENSE`](./LICENSE).
