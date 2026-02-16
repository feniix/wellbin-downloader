# Configuration Guide

## Configuration System

The application uses a precedence-based configuration system:
1. Command-line arguments (highest priority)
2. Environment variables (.env file)
3. Built-in defaults (lowest priority)

Key environment variables are prefixed with `WELLBIN_`.

## Step-by-Step Credential Configuration

**1. Generate Configuration Template:**
```bash
uv run wellbin config
```

**2. Alternative: Use .env.example Template:**
```bash
cp .env.example .env
```

**3. Essential Configuration (Minimum Required):**
```env
WELLBIN_EMAIL=your-actual-email@example.com
WELLBIN_PASSWORD=your-actual-password
WELLBIN_OUTPUT_DIR=medical_data_source
WELLBIN_STUDY_TYPES=FhirStudy
WELLBIN_STUDY_LIMIT=0
```

**4. Validate Configuration:**
```bash
uv run wellbin scrape --dry-run
```

## Environment Variables Reference

### Authentication (REQUIRED)
```env
WELLBIN_EMAIL=your-email@example.com
WELLBIN_PASSWORD=your-password
```

### Scraper Options
```env
WELLBIN_OUTPUT_DIR=medical_data_source
WELLBIN_STUDY_TYPES=FhirStudy  # or "all" for both
WELLBIN_STUDY_LIMIT=0           # 0 = no limit
WELLBIN_HEADLESS=true
```

### Converter Options
```env
WELLBIN_INPUT_DIR=medical_data_source
WELLBIN_MARKDOWN_DIR=medical_data_markdown
WELLBIN_PRESERVE_STRUCTURE=true
WELLBIN_FILE_TYPE=all           # or "lab", "imaging"
WELLBIN_ENHANCED_MODE=false
```

## Configuration File Templates

**Basic Lab Reports Only (.env):**
```env
WELLBIN_EMAIL=user@example.com
WELLBIN_PASSWORD=mypassword
WELLBIN_STUDY_TYPES=FhirStudy
WELLBIN_ENHANCED_MODE=false
```

**Complete Medical Data with Enhanced Processing (.env):**
```env
WELLBIN_EMAIL=user@example.com
WELLBIN_PASSWORD=mypassword
WELLBIN_STUDY_TYPES=all
WELLBIN_STUDY_LIMIT=50
WELLBIN_ENHANCED_MODE=true
WELLBIN_HEADLESS=true
WELLBIN_OUTPUT_DIR=medical_data_source
WELLBIN_MARKDOWN_DIR=medical_data_markdown
```

## Browser Configuration

**Development (Visible Browser):**
```bash
uv run wellbin scrape --no-headless
uv run wellbin scrape --no-headless --limit 5
```

**Production (Headless Mode):**
```env
WELLBIN_HEADLESS=true
```

**Browser Performance Notes:**
- Headless mode: Faster, less resource usage, no visual feedback
- Visible mode: Slower, more resources, allows visual debugging
- User agent: Automatically set to realistic Chrome user agent string
- Window size: Fixed at 1920x1080 for consistency

## Configuration Troubleshooting

**Common Issues:**
- **Empty .env values**: Use quotes for values with spaces: `WELLBIN_EMAIL="user@domain.com"`
- **Boolean values**: Use `true`/`false`, `1`/`0`, `yes`/`no`, or `on`/`off`
- **Path separators**: Use forward slashes on all platforms: `WELLBIN_OUTPUT_DIR=data/medical`
- **Special characters**: Escape special characters in passwords or use quotes
