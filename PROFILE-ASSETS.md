# Profile artwork and data

## Artwork

The [profile images](assets/profile/) are local WebP files. The 1800 × 476 banner shows Khiva in two color schemes. Each 1000 × 486 project illustration links to a case study in the reader’s language. The artwork uses Inter, JetBrains Mono and a few pixel glyphs from Alpha Lyrae. Font licenses are in [assets/licenses](assets/licenses/).

The KEP.uz keyboard shows a line of KEPLang code. The Restoplus receipt, Nexa route and HET meter use sample data. The Khiva and café backgrounds were generated for the portfolio artwork. The lettering, logos, receipt, route and meter were laid out separately.

The Yandex Cup banner uses a photograph of Nazarbek published by [UzNews](https://uznews.uz/uz/news/105428) before the final. The [official standings](https://new.contest.yandex.com/contests/86107/leaderboard) record first place with 158 points in the [Frontend track](https://www.it-park.uz/index.php/en/itpark/news/developers-from-uzbekistan-became-the-winners-of-yandex-cup-2025).

The technology grid and statistics are SVGs with light and dark variants. Technology marks come from [Simple Icons](https://github.com/simple-icons/simple-icons), distributed under CC0. Product names and logos belong to their respective owners.

## Statistics tools

- [GitHub Readme Stats](https://github.com/stats-organization/github-readme-stats) produces the statistics and language cards through its [GitHub Action](https://github.com/stats-organization/github-readme-stats-action), with core version 2.2.0 pinned. Languages use source-byte weighting, not a skill score.
- [GitHub Readme Streak Stats](https://github.com/DenverCoder1/github-readme-streak-stats) produces total, current and longest contribution streaks in `Asia/Tashkent`.
- `scripts/update_metrics.py` produces the contribution calendar and Codeforces history using GitHub GraphQL and the public Codeforces API. Calendar levels come directly from GitHub’s `contributionLevel`.
- `scripts/update_products.py` retrieves registered users, visible problems, contests and submissions from the [KEP.uz public statistics API](https://kep.uz/api/landing-page-statistics). The source, observation time and counter meanings are recorded in `data/products.json`.

The [workflow](.github/workflows/profile-metrics.yml) refreshes twelve cards daily at 03:37 UTC (08:37 in Tashkent) and can run manually. Actions are pinned to commit SHAs. It uses the repository’s `GITHUB_TOKEN`; no personal access token or extra secret is required. Cards are committed locally, so opening the profile does not depend on a public statistics-image service.

## Data scope and failure handling

GitHub Readme Stats uses public repositories visible to the workflow token. Commit, issue, pull-request and contributed-repository totals have distinct API scopes and need not equal the contribution calendar. Language percentages measure source bytes in repositories processed by the tool.

The custom snapshot in `data/metrics.json` separately enumerates public, original repositories owned by `archon1999`; its language inventory excludes archived repositories. Calendar and streak counts can include aggregate private activity exposed by GitHub. No private repository names, URLs, source files or messages are collected.

GitHub retrieval or card-validation failure stops replacement charts from being committed. If Codeforces or KEP.uz is unavailable, the corresponding previous data, cards and observation date are retained. KEP counters are checked for numeric type and range; tests cover malformed counters, failed retrieval and the Tashkent date boundary.

The figure of 200+ restaurant locations comes from the maintainer’s count of Restoplus installations. Competition results link to standings or event reports in the README.
