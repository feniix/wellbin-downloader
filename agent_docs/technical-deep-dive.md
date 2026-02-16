# Technical Implementation Deep Dive

## Complex Date Extraction System (date_parser.py)

The date extraction (in `wellbin/core/date_parser.py`) uses a sophisticated multi-pattern approach with fallbacks:

**Primary extraction patterns:**
- `MM/DD/YYYY` or `DD/MM/YYYY` format detection with ambiguity resolution
- `YYYY/MM/DD` ISO format parsing
- Natural language formats (`DD Mon YYYY`, `Mon DD, YYYY`)
- Study ID embedded timestamp extraction

**Fallback mechanisms:**
- Page content scanning for date-like patterns
- Study ID parsing for timestamp components
- Default fallback to `20240101` when no date found
- Container text analysis from parent DOM elements

## S3 Pre-signed URL Handling

Downloads bypass authentication using pre-signed S3 URLs:
- Direct S3 bucket access (`wellbin-uploads.s3`) without session cookies
- Automatic URL expiration handling with retry mechanisms
- Streaming downloads with chunk processing (8KB chunks)
- Response validation and error handling for failed downloads

## Study Type Filtering Logic

URL-based filtering system maps study types to medical categories:
- **FhirStudy**: `type=FhirStudy` -> lab reports -> `lab_reports/` directory
- **DicomStudy**: `type=DicomStudy` -> imaging reports -> `imaging_reports/` directory
- **"all"**: Processes both FhirStudy and DicomStudy types
- Link discovery uses CSS selectors: `//a[contains(@href, '/study/')]`

## Filename Deduplication System

Counter-based naming prevents overwrites:
- Pattern: `YYYYMMDD-{type}-{counter}.pdf`
- Deduplication key: `{study_type}_{study_date}`
- Per-type counters maintained in `date_counters` dictionary
- Sequential numbering: `20240604-lab-0.pdf`, `20240604-lab-1.pdf`

## Medical Header Detection (converter.py)

Custom PyMuPDF4LLM header recognition for medical documents:

**Main sections (H2):** PATIENT INFORMATION, LABORATORY RESULTS, CLINICAL FINDINGS
**Subsections (H3):** CHEMISTRY, HEMATOLOGY, LIPID PANEL, CBC
**Parameters (H4):** Any text ending with colon and appropriate font size

Uses font size and styling cues to determine header hierarchy for optimal markdown structure.

## Medical Data Processing Pipeline

1. **Authentication**: Login to Wellbin platform using Selenium WebDriver
2. **Discovery**: Navigate to explorer page and filter studies by type
3. **Date Extraction**: Extract study dates from page content and metadata
4. **Download**: Retrieve PDF files from S3 pre-signed URLs
5. **Organization**: Sort files into structured directories by study type
6. **Conversion**: Process PDFs to LLM-optimized markdown with medical headers

## Error Handling Patterns

### Common Failure Points and Recovery Strategies

**Authentication Failures:**
- Check credentials with `validate_credentials()` function before operations
- Look for "Login failed" messages in output
- Verify `.env` file contains correct `WELLBIN_EMAIL` and `WELLBIN_PASSWORD`
- Test with `--dry-run` flag first

**ChromeDriver/Selenium Issues:**
- Browser crashes: Check Chrome/Chromium installation
- WebDriver exceptions: Selenium automatically manages ChromeDriver versions
- Headless mode problems: Use `--no-headless` flag for debugging
- Timeout errors: Increase implicit wait times in `setup_driver()`

**Network and Download Issues:**
- S3 URL failures: Pre-signed URLs may expire, retry the scraping process
- Connection timeouts: Built-in delays (0.5s between studies, 0.2s between downloads)
- Partial downloads: Check file sizes and retry failed downloads
- Rate limiting: Respect the platform's request limits

**PDF Processing Issues:**
- Memory errors with large files: Process files individually or reduce `--limit`
- PyMuPDF4LLM failures: Check PDF file integrity and permissions
- Enhanced mode crashes: Fall back to standard mode conversion

## Performance and Limitations

### Memory Usage Patterns

- Medical PDF files can consume significant RAM during conversion
- Enhanced mode increases memory usage due to word-level extraction and metadata
- PyMuPDF4LLM loads entire documents into memory for processing
- Recommendation: Use `--limit` parameter for testing with large datasets
- Chrome/Chromium browser instances consume ~100-200MB RAM each
- PDF conversion processes files sequentially to manage memory usage

### Built-in Rate Limiting

- 0.5 seconds between study page processing
- 0.2 seconds between individual PDF downloads
- 1-3 second delays during authentication and page navigation
- WebDriver implicit wait set to 10 seconds, explicit waits up to 15 seconds

### Concurrency Limitations

- Sequential processing of studies and downloads (no parallel execution)
- One browser session per scraping operation
- Single Chrome instance per downloader session
- Design prevents overwhelming target servers and ensures data integrity
