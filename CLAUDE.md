# Wellbin Medical Data Downloader

Python 3.12+ CLI tool for downloading and processing medical data from the Wellbin platform. Uses Selenium for web scraping, Click for CLI, and pymupdf4llm for PDF-to-Markdown conversion optimized for LLM consumption. Package management exclusively through `uv`.

## Commands

```bash
uv sync --dev                    # Install dependencies
uv run ruff check --fix wellbin/ # Lint with auto-fix
uv run ruff format wellbin/      # Format code
uv run pyright wellbin/          # Type check
uv run pytest                    # Run tests
uv run pytest --cov=wellbin --cov-report=term-missing  # Tests with coverage
uv run pytest -m "not slow"      # Fast tests only
uv run wellbin config            # Generate .env config
uv run wellbin scrape            # Download medical data
uv run wellbin scrape --dry-run  # Validate without downloading
uv run wellbin convert           # Convert PDFs to markdown
uv run pre-commit run --all-files # Run all pre-commit hooks
```

## Architecture

```
wellbin/
  cli.py                  # Main CLI entry point (Click)
  commands/
    config.py             # Configuration file generation
    scrape.py             # Medical data downloading
    convert.py            # PDF to Markdown conversion
  core/
    scraper.py            # WellbinMedicalDownloader (Selenium scraping + S3 downloads)
    converter.py          # PDFToMarkdownConverter (pymupdf4llm with medical headers)
    download_manager.py   # PDFDownloadManager (filename generation + download logic)
    date_parser.py        # Date extraction and parsing functions
    utils.py              # Configuration management and credential validation
    exceptions.py         # Exception hierarchy (auth, network, browser, PDF errors)
    formatting.py         # Output formatting with emoji support
    logging.py            # Structured logging with LogLevel enum
tests/
  unit/                   # Unit tests with mocking
  integration/            # Component interaction tests with real medical data
  e2e/                    # End-to-end tests
  fixtures/medical_data/  # Anonymized Spanish medical reports
```

### Study Types

- **FhirStudy**: Lab reports -> `lab_reports/` directory
- **DicomStudy**: Medical imaging -> `imaging_reports/` directory
- File naming: `YYYYMMDD-{type}-{counter}.pdf` (e.g., `20240604-lab-0.pdf`)

### Configuration Precedence

1. CLI arguments (highest)
2. Environment variables (`.env` file, `WELLBIN_` prefix)
3. Built-in defaults (lowest)

## Conventions

- ALWAYS use `uv run` for all Python execution -- never bare `python`, `pip`, or `pytest`
- Follow PEP 8 enforced by Ruff (line length: 120)
- Use type hints throughout (strict Pyright mode)
- Named exports, PascalCase classes, snake_case functions/variables, UPPER_SNAKE_CASE constants
- Graceful error handling with informative messages; use the exception hierarchy in `exceptions.py`

## Rules

- NEVER include references to Claude or AI assistance in commit messages
- NEVER use `pip`, `python`, `python3`, or `pipenv` directly -- always `uv run`
- NEVER commit `.env` files or credentials
- Do not modify migration files or pre-commit config without explicit request
- Use conventional commit format; keep messages concise and technical
- Credentials handled through environment variables, never hardcoded
- No sensitive data logged or exposed in debug output

## Reference Docs

Read whichever of these are relevant to the current task:

- @agent_docs/configuration.md -- Environment variables, .env setup, browser config
- @agent_docs/testing.md -- Test structure, fixtures, coverage, running tests
- @agent_docs/technical-deep-dive.md -- Date extraction, S3 handling, header detection, pipeline
- @agent_docs/troubleshooting.md -- ChromeDriver, auth, network, memory, recovery strategies
- @CONFIG.md -- User-facing configuration guide
