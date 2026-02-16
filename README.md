# Wellbin Medical Data Downloader

A CLI tool for downloading and processing medical data from the Wellbin platform. Supports both lab reports (FhirStudy) and medical imaging (DicomStudy) with PDF-to-Markdown conversion optimized for LLM consumption.

## Features

- **Universal Medical Data Downloader**: Download lab reports and medical imaging from Wellbin
- **Intelligent PDF Processing**: Convert medical PDFs to LLM-optimized markdown via pymupdf4llm
- **Enhanced Mode**: Page chunking, table detection, and word-level extraction
- **Medical-Optimized Headers**: Automatic detection of medical report sections
- **Flexible Configuration**: Environment variables + command-line arguments with clear precedence
- **Structured Output**: Organized directories with proper categorization

## Requirements

- Python 3.12+
- Chrome/Chromium browser (for Selenium)
- ChromeDriver (automatically managed by Selenium 4.15+)
- [uv](https://docs.astral.sh/uv/) package manager

## Installation

```bash
# Clone the repository
git clone https://github.com/feniix/wellbin-downloader.git
cd wellbin-downloader

# Install dependencies
uv sync
```

## Quick Start

### 1. Create Configuration

```bash
# Generate .env configuration file with defaults
uv run wellbin config
```

Edit the generated `.env` file with your Wellbin credentials:

```env
WELLBIN_EMAIL=your-email@example.com
WELLBIN_PASSWORD=your-password
```

### 2. Download Medical Data

```bash
# Download lab reports (default)
uv run wellbin scrape

# Download all types of studies
uv run wellbin scrape --types all

# Download with limits
uv run wellbin scrape --limit 10 --types FhirStudy

# Dry run to validate settings
uv run wellbin scrape --dry-run
```

### 3. Convert to Markdown

```bash
# Basic conversion
uv run wellbin convert

# Enhanced mode with advanced features
uv run wellbin convert --enhanced-mode

# Convert specific file types
uv run wellbin convert --file-type lab --enhanced-mode
```

## Commands

### `wellbin config`

Create a comprehensive `.env` configuration file with detailed comments.

```bash
uv run wellbin config
```

### `wellbin scrape`

Download medical data from Wellbin platform.

```bash
uv run wellbin scrape [OPTIONS]

Options:
  -e, --email TEXT              Email for Wellbin login
  -p, --password TEXT           Password for Wellbin login
  -l, --limit INTEGER           Limit number of studies (0 = all)
  -t, --types TEXT              Study types: FhirStudy, DicomStudy, or "all"
  -o, --output TEXT             Output directory
  --headless / --no-headless    Browser mode
  --dry-run                     Show what would be downloaded
```

### `wellbin convert`

Convert medical PDFs to markdown format optimized for LLM consumption.

```bash
uv run wellbin convert [OPTIONS]

Options:
  -i, --input-dir TEXT          Input directory with PDFs
  -o, --output-dir TEXT         Output directory for markdown
  -t, --file-type [lab|imaging|all]  File type filter
  --enhanced-mode               Enable advanced features
  --preserve-structure          Maintain directory structure
```

## Configuration

All commands support both environment variables and command-line arguments. Command-line arguments take precedence.

For detailed configuration options, see [CONFIG.md](CONFIG.md).

### Quick Configuration

```env
# Authentication (Required)
WELLBIN_EMAIL=your-email@example.com
WELLBIN_PASSWORD=your-password

# Basic settings
WELLBIN_OUTPUT_DIR=medical_data
WELLBIN_STUDY_TYPES=FhirStudy
WELLBIN_ENHANCED_MODE=false
```

### Configuration Precedence

1. Command-line arguments (highest)
2. Environment variables (`.env` file, `WELLBIN_` prefix)
3. Built-in defaults (lowest)

## Enhanced Mode Features

When using `--enhanced-mode` for PDF conversion:

- **Page Chunks**: Each page embedded as a section in single markdown files
- **Table Detection**: Automatic table recognition with position metadata
- **Word Positions**: Word-level extraction with coordinates (hidden in footer)
- **Medical Headers**: Optimized detection of medical report sections
- **Text-Only Processing**: Images disabled for faster, focused extraction

## Output Structure

### Downloaded Files

```text
medical_data/
├── lab_reports/
│   ├── 20240604-lab-0.pdf
│   ├── 20240605-lab-0.pdf
│   └── ...
└── imaging_reports/
    ├── 20240604-imaging-0.pdf
    ├── 20240605-imaging-0.pdf
    └── ...
```

### Converted Markdown

```text
markdown_reports/
├── lab_reports_markdown/
│   ├── 20240604-lab-0.md
│   ├── 20240605-lab-0.md
│   └── ...
└── imaging_reports_markdown/
    ├── 20240604-imaging-0.md
    ├── 20240605-imaging-0.md
    └── ...
```

## LLM Usage Examples

After conversion, use the markdown files with LLMs:

```bash
# Read a specific report
cat markdown_reports/lab_reports_markdown/20240604-lab-0.md

# Search across all reports
grep -r "keyword" markdown_reports/

# Count total reports
find markdown_reports -name "*.md" | wc -l

# Feed to LLM for analysis
cat markdown_reports/**/*.md | llm "analyze trends in lab values"

# Extract specific lab values
grep -h "mg/dL\|g/dL" markdown_reports/**/*.md

# Find abnormal values
grep -i "alto\|bajo\|high\|low" markdown_reports/**/*.md
```

## Project Structure

```text
wellbin/
├── cli.py                   # Main CLI entry point (Click)
├── commands/
│   ├── config.py            # Configuration file generation
│   ├── scrape.py            # Medical data downloading
│   └── convert.py           # PDF to Markdown conversion
└── core/
    ├── scraper.py           # WellbinMedicalDownloader (Selenium + S3 downloads)
    ├── converter.py         # PDFToMarkdownConverter (pymupdf4llm)
    ├── download_manager.py  # PDFDownloadManager (filename generation + downloads)
    ├── date_parser.py       # Date extraction and parsing
    ├── utils.py             # Configuration management and credential validation
    ├── exceptions.py        # Exception hierarchy (auth, network, browser, PDF)
    ├── formatting.py        # Output formatting with emoji support
    └── logging.py           # Structured logging with LogLevel enum
```

## Development

```bash
# Install dev dependencies
uv sync --dev

# Lint and format (Ruff)
uv run ruff check --fix wellbin/
uv run ruff format wellbin/

# Type check (Pyright, strict mode)
uv run pyright wellbin/

# Run tests
uv run pytest
uv run pytest --cov=wellbin --cov-report=term-missing

# Pre-commit hooks
uv run pre-commit run --all-files
```

## License

MIT License - see LICENSE file for details.
