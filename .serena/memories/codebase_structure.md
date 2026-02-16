# Codebase Structure

## Directory Layout

```
wellbin/
├── wellbin/                    # Main package
│   ├── __init__.py
│   ├── cli.py                 # CLI entry point (Click framework)
│   ├── commands/              # CLI command implementations
│   │   ├── __init__.py
│   │   ├── config.py         # Configuration file generation
│   │   ├── scrape.py         # Medical data downloading
│   │   └── convert.py        # PDF to Markdown conversion
│   └── core/                  # Core business logic
│       ├── __init__.py
│       ├── scraper.py        # WellbinMedicalDownloader class
│       ├── converter.py      # PDFToMarkdownConverter class
│       └── utils.py          # Utility functions
├── tests/                     # Test suite
│   ├── __init__.py
│   ├── conftest.py           # Pytest configuration and fixtures
│   ├── fixtures/             # Test fixtures
│   │   ├── medical_data/     # Anonymized medical data
│   │   ├── medical_fixtures.py
│   │   └── README.md
│   ├── test_cli.py           # CLI tests
│   ├── test_converter.py     # Converter tests
│   ├── test_integration.py   # Integration tests
│   ├── test_scraper.py       # Scraper tests
│   └── test_utils.py         # Utility tests
├── medical_data/              # Downloaded PDFs (generated)
│   ├── lab_reports/
│   └── imaging_reports/
├── medical_data_markdown/     # Converted markdown (generated)
│   ├── lab_reports_markdown/
│   └── imaging_reports_markdown/
├── medical_data_source/       # Source medical data
│   ├── lab_reports/
│   └── imaging_reports/
├── scripts/                   # Utility scripts
│   └── typecheck.sh
├── htmlcov/                   # Coverage reports (generated)
├── .pre-commit-config.yaml    # Pre-commit hooks configuration
├── pyproject.toml             # Project configuration and dependencies
├── uv.lock                    # Dependency lock file
├── README.md                  # User documentation
├── CLAUDE.md                  # Development guide
├── CONFIG.md                  # Configuration documentation
