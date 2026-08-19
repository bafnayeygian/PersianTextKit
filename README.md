# PersianTextKit

A small, dependency-free Python toolkit for normalizing Persian (Farsi) and mixed Persian-English text.

PersianTextKit is designed for preprocessing text before search, NLP, embeddings, RAG pipelines, deduplication, analytics, or storage.

## Features

- Normalize common Arabic code points to Persian equivalents (`ي` → `ی`, `ك` → `ک`)
- Normalize Persian, Arabic-Indic, and English digits
- Clean zero-width non-joiner (ZWNJ) usage
- Collapse irregular whitespace
- Optionally remove Arabic/Persian diacritics and tatweel
- Preserve mixed Persian-English text
- Dependency-free core
- Simple Python API
- Command-line interface
- Type hints and automated tests

## Installation

Clone the repository and install it locally:

```bash
git clone https://github.com/bafnayeygian/PersianTextKit.git
cd PersianTextKit
python -m pip install .
```

For development:

```bash
python -m pip install -e ".[dev]"
```

## Quick start

```python
from persian_text_kit import normalize_text

text = "  سلام   دنيا! شماره ١٢٣ و كد 456  "
print(normalize_text(text))
```

Output:

```text
سلام دنیا! شماره ۱۲۳ و کد ۴۵۶
```

By default, digits are normalized to Persian digits.

### Keep digits unchanged

```python
normalize_text("قیمت ۱۲۳ / 123", digits="keep")
```

### Convert all digits to English

```python
normalize_text("شماره ۱۲۳ و ١٢٣", digits="english")
```

### Remove diacritics

```python
normalize_text("عَلِی", remove_diacritics=True)
```

### Use a reusable normalizer

```python
from persian_text_kit import Normalizer, NormalizerConfig

normalizer = Normalizer(
    NormalizerConfig(
        digits="english",
        remove_diacritics=True,
        normalize_zwnj=True,
    )
)

print(normalizer("  مي‌روم  ۱۲۳  "))
```

## CLI

```bash
persian-text-kit "  سلام   دنيا ١٢٣  "
```

Use English digits:

```bash
persian-text-kit --digits english "شماره ۱۲۳"
```

Read from stdin:

```bash
echo "  سلام   دنيا  " | persian-text-kit
```

See all options:

```bash
persian-text-kit --help
```

## Why this project?

Persian text frequently arrives with a mixture of Persian and Arabic Unicode characters, inconsistent digits, irregular whitespace, and different zero-width non-joiner usage.

Those differences can reduce exact-match quality, create duplicate records, and hurt retrieval quality in search and RAG systems.

PersianTextKit provides a conservative normalization layer without requiring a full NLP framework.

## Design principles

1. **Conservative by default** — avoid aggressive linguistic rewriting.
2. **Dependency-free core** — easy to embed in services and scripts.
3. **Predictable output** — normalization rules are explicit and tested.
4. **Mixed-language friendly** — English text is preserved.
5. **Composable** — each normalization behavior can be enabled or disabled.

## API

### `normalize_text`

```python
normalize_text(
    text,
    *,
    normalize_chars=True,
    digits="persian",
    normalize_whitespace=True,
    normalize_zwnj=True,
    remove_diacritics=False,
    remove_tatweel=True,
    strip=True,
)
```

`digits` accepts:

- `"persian"` — convert all recognized digits to Persian digits
- `"english"` — convert all recognized digits to ASCII digits
- `"keep"` — do not change digits

## What PersianTextKit does not do

PersianTextKit intentionally does not perform stemming, tokenization, spell correction, morphological analysis, or semantic rewriting. Those tasks are context-dependent and should be handled by dedicated NLP tools.

## Running tests

```bash
python -m pytest
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Good contribution ideas include:

- additional Unicode normalization cases
- real-world test fixtures
- performance benchmarks
- optional tokenization helpers
- documentation improvements
- integrations and examples for search/RAG pipelines

## Security

See [SECURITY.md](SECURITY.md).

## License

MIT License. See [LICENSE](LICENSE).
