# Contributing

Thanks for your interest in PersianTextKit.

## Development setup

```bash
git clone https://github.com/bafnayeygian/PersianTextKit.git
cd PersianTextKit
python -m pip install -e ".[dev]"
```

Run the checks:

```bash
ruff check .
pytest -q
```

## Pull requests

Please keep pull requests focused and include tests for behavior changes.

Useful contribution areas include:

- Unicode normalization edge cases
- additional real-world Persian test cases
- performance improvements
- benchmarks
- documentation
- integrations and examples

## Reporting bugs

When reporting normalization bugs, include:

1. original input
2. actual output
3. expected output
4. Python version
5. why the normalization matters in the real-world use case

Please avoid including private or sensitive text in bug reports.
