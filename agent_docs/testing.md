# Testing Guide

## Test Framework

Uses pytest with comprehensive coverage reporting and mocking capabilities.

## Test Structure

- `tests/unit/` - Unit tests (test_utils, test_logging, test_exceptions, test_dataclasses, test_date_parser, test_download_manager, test_formatting, test_scrape_command, test_converter_unit, test_convert_command)
- `tests/integration/` - Integration tests (test_scraper, test_converter, test_cli)
- `tests/e2e/` - End-to-end tests (test_integration)

## Test Categories

- **Unit tests**: Individual function testing with mocking
- **Integration tests**: Component interaction testing with real medical data
- **CLI tests**: Command-line interface testing with Click's TestRunner
- **Real-world validation**: Tests using actual medical PDFs and converted markdown

## Running Tests

```bash
# Run all tests with coverage
uv run pytest --cov=wellbin --cov-report=term-missing

# Run specific test categories
uv run pytest -m "unit"          # Unit tests only
uv run pytest -m "integration"   # Integration tests only
uv run pytest -m "not slow"      # Exclude slow tests

# Debug test failures
uv run pytest -v -s tests/unit/test_utils.py::TestValidateCredentials

# Run real medical data tests (requires medical_data_source/ directory)
uv run pytest tests/e2e/test_integration.py -v
```

## Integration Test Features

- Uses anonymized Spanish medical reports for realistic testing (lab + imaging)
- Tests medical header detection with authentic document patterns
- Validates filename pattern compliance (YYYYMMDD-type-N.pdf format)
- Checks markdown conversion quality and structure
- Includes fixtures based on real medical data with privacy protection

## Test Fixtures

- `tests/fixtures/medical_data/` contains anonymized medical reports
- Lab reports: normal values (recent) and elevated values (older)
- Imaging reports: MRI with findings (recent) and normal CT (older)
- All fixtures maintain authentic Spanish medical terminology
- Safe for public repositories and CI systems

## Test Configuration

- Minimum 65% code coverage required
- Automatic HTML coverage reports in `htmlcov/`
- Strict marker and configuration validation
- Comprehensive fixture setup in `tests/conftest.py`

## Manual Testing Strategies

- Test CLI commands locally with `--dry-run` flag for scraping
- Use visible browser mode with `--no-headless` flag for debugging
- Validate configuration before operations using credential validation
