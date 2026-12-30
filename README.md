# Slag

Slag was the workshop where the anneal and collet plugins for coding agents were developed. It also held an SDK eval runner and its own collet harness. This repository is kept as a record and takes no new work.

## What happened

- 2026-11-14: the owner decided to move both plugins out of Slag.
- 2026-11-15: anneal and collet got their own repositories. Their history came across with `git subtree split`.
- 2026-11-16: the Foundry marketplace listed both plugins, and the first release there was 0.8.0-alpha. The same day, commit `327a47f` removed `anneal/`, `collet/`, Slag's two marketplace catalogs and its release skills.
- 2026-11-16: the commit that wrote this page removed everything else except this README, the license and `.gitignore`. The eval runner is no longer published here.

## Where everything is now

Both plugins are retired and get no updates. The marketplace that listed them is no longer available.

- anneal: [V-Songbird/anneal](https://github.com/V-Songbird/anneal)
- collet: [V-Songbird/collet](https://github.com/V-Songbird/collet)

Each README says how to run the last version from a copy. If you added the `slag` marketplace, remove it with Claude Code's plugin manager.

## The earlier tree

The full earlier tree is in this repository's Git history. The last commit that holds everything but the two plugin folders is `327a47f`. Its parent, `9ae0f3d`, still holds `anneal/` and `collet/`. Check one out to read the old files.

## License

MIT. See [LICENSE](LICENSE).
