# Arbitrage Scanner Bot

Arbitrage Scanner Bot is an open-source release for arbitrage scanner bot workflows. It combines CLI tooling, API integration, and offline-safe execution for repeatable market inspection.

## Download

| Platform | Archive | Link |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/arbitrage-scanner-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/arbitrage-scanner-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/arbitrage-scanner-linux-x86_64.tar.gz) |

Local validation checks strategy fields, order limits, and required input files.

## What's New

The release improves spread detection, normalized pair output, and batch scanning from local snapshots or explicit API feeds.

<img src="screenshots/arbitrage-scanner-windows-ff6b6c.png" width="720" alt="arbitrage-scanner Windows">

| Linux | macOS |
| --- | --- |
| <img src="screenshots/arbitrage-scanner-linux-72d10d.png" width="310" alt="arbitrage-scanner Linux"> | <img src="screenshots/arbitrage-scanner-macos-08031d.webp" width="310" alt="arbitrage-scanner macOS"> |

Export reports as JSON when another script needs to consume the results.

## Output

Provide market inputs, select the pair set, and scan spreads to produce a ranked opportunity list for review.

The scanner prints normalized bid, ask, spread, and route details in a deterministic table or JSON report.

![arbitrage-scanner verification output](screenshots/arbitrage-scanner-view1-1f8083.png)

Strategy files stay explicit so changes to parameters are easy to review. Reports preserve consistent field names across runs for straightforward comparison.

## Changelog

Release notes and checksum details live in [CHANGELOG.md](CHANGELOG.md) and [CHECKSUMS.md](CHECKSUMS.md).

- Added normalized pair snapshots for repeatable scans.
- Improved spread ranking and JSON output fields.
- Refreshed release archives and checksum records.
- Review every planned action against current conditions before connecting a live adapter.

## License

Released under the MIT license. See [LICENSE](LICENSE).
