# crypto-portfolio

Crypto Portfolio Bot is a command-line utility for crypto portfolio bot workflows,
combining local CLI tooling with API integration and offline-safe execution. It keeps
runs deterministic, inspectable, and easy to script.

## Download

| Platform | Archive | Link |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/crypto-portfolio-win-x64.zip) |
| macOS | zip | [Download](../../releases/latest/download/crypto-portfolio-macos-universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/crypto-portfolio-linux-x86_64.tar.gz) |

Archive hashes are published in [CHECKSUMS.md](CHECKSUMS.md).

## What's New

Version 1.0.0 delivers a stable crypto portfolio bot release with cleaner command
handling, safer local execution, and more predictable output formatting. It adds
clearer diagnostics around API requests and offline runs.

<img src="screenshots/crypto-portfolio-windows-b9d2e3.jpg" width="660" alt="crypto-portfolio Windows">

| Linux | macOS |
| --- | --- |
| <img src="screenshots/crypto-portfolio-linux-56cd1d.webp" width="310" alt="crypto-portfolio Linux"> | <img src="screenshots/crypto-portfolio-macos-a4f8f2.jpg" width="310" alt="crypto-portfolio macOS"> |

- Cleaner command-line flags and consistent exit codes.
- Improved local caching for repeatable offline execution.
- Refined output formatting for scripts and logs.

## Output

![crypto-portfolio result view](screenshots/crypto-portfolio-view1-6889c6.webp)

Output keeps the summary and detailed records separate so operators can scan results
quickly. Structured files remain easy to parse while the console view stays readable.

## Changelog

Release notes for v1.0.0 are recorded in [CHANGELOG.md](CHANGELOG.md). Package hashes
and verification details live in [CHECKSUMS.md](CHECKSUMS.md).

## License

Released under the MIT License. See [LICENSE](LICENSE) for details.
