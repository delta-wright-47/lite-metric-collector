# lite-metric-collector

> Lightweight Python CLI utility (01dc34) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/delta-wright-47/lite-metric-collector.git
cd lite-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "beacon, relay, nord"
metric-collector --verbose
```

## Highlights

- Build `0.6.8` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 delta-wright-47.
