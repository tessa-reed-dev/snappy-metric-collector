# snappy-metric-collector

> Lightweight Python CLI utility (4c4c27) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/tessa-reed-dev/snappy-metric-collector.git
cd snappy-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "bravo| cobalt| relay"
metric-collector --verbose
```

## Highlights

- Build `0.8.7` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 tessa-reed-dev.
