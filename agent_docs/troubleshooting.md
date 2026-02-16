# Troubleshooting Guide

## ChromeDriver and Selenium Issues

**Installation Problems:**
```bash
# Check Chrome/Chromium installation
google-chrome --version  # or chromium --version

# Selenium automatically manages ChromeDriver, but verify installation
uv run python -c "from selenium import webdriver; print('Selenium installed correctly')"
```

**Common ChromeDriver Errors:**
- **"ChromeDriver not found"**: Selenium 4.15+ auto-manages drivers, ensure Chrome is installed
- **Version mismatch**: Update Chrome browser to latest version
- **Permission errors**: Run with appropriate permissions, avoid running as root
- **Display issues on headless systems**: Use `DISPLAY=:99` or ensure Xvfb is available

**Browser Session Problems:**
```bash
# Test browser creation manually
uv run python -c "
from selenium import webdriver
from selenium.webdriver.chrome.options import Options
options = Options()
options.add_argument('--headless')
driver = webdriver.Chrome(options=options)
print('Browser created successfully')
driver.quit()
"
```

## Authentication and Credential Issues

**Credential Validation Failures:**
- **Default values detected**: Ensure `.env` doesn't contain `your-email@example.com`
- **Special characters in password**: Wrap password in quotes: `WELLBIN_PASSWORD="pass@word!"`
- **Environment variables not loaded**: Check `.env` file location (must be in working directory)
- **Case sensitivity**: Verify exact email address (case matters for some systems)

**Authentication Flow Problems:**
```bash
# Debug authentication step-by-step
uv run wellbin scrape --no-headless --dry-run

# Check login form detection
uv run wellbin scrape --no-headless --limit 1  # Watch browser manually
```

**Session Management:**
- **Session timeouts**: Reduce `--limit` for long operations
- **Multiple login attempts**: Clear browser data, restart scraping process
- **Redirect loops**: Check if account requires 2FA or additional verification

## Network and Connection Issues

**Download Failures:**
```bash
# Test network connectivity to Wellbin
curl -I https://wellbin.co

# Check S3 access (if you have a sample URL)
curl -I "https://wellbin-uploads.s3.amazonaws.com/"
```

**Connection Timeouts:**
- **Slow networks**: Increase timeout values in `scraper.py` if needed
- **Intermittent failures**: Enable debug mode to see retry attempts
- **Proxy issues**: Configure browser proxy settings if behind corporate firewall
- **DNS resolution**: Verify access to `wellbin.co` and AWS S3 endpoints

**S3 URL Expiration:**
- **Pre-signed URL expired**: Retry the entire scraping process
- **Invalid S3 URLs**: Check if study page structure changed
- **403 Forbidden errors**: Verify Wellbin session is still active

## Memory and Performance Issues

**Large PDF Processing:**
```bash
# Monitor memory usage during conversion
top -p $(pgrep -f "wellbin convert")

# Process files individually for memory-constrained systems
uv run wellbin convert --file-type lab  # Process only lab reports first
uv run wellbin convert --file-type imaging  # Then imaging reports
```

**Memory Exhaustion:**
- **Enhanced mode memory issues**: Disable enhanced mode: `WELLBIN_ENHANCED_MODE=false`
- **Large datasets**: Use `--limit 10` for testing, batch process larger datasets
- **Browser memory leaks**: Restart scraping process periodically for large operations
- **PDF conversion crashes**: Process PDFs in smaller batches

**Browser Resource Issues:**
```bash
# Clean up any stuck browser processes
pkill -f chrome
pkill -f chromium

# Monitor browser resource usage
ps aux | grep -E "(chrome|chromium)"
```

## File System and Permission Issues

**Directory Creation Failures:**
```bash
# Check write permissions
ls -la $(dirname "$PWD/medical_data")

# Create directories manually if needed
mkdir -p medical_data_source/lab_reports medical_data_source/imaging_reports
```

**File Access Problems:**
- **Permission denied**: Ensure write access to output directories
- **Disk space**: Check available space: `df -h`
- **Path length limits**: Use shorter directory names on Windows
- **Special characters**: Avoid special characters in file paths

## Recovery Strategies

**Partial Download Recovery:**
1. **Check existing files**: `ls -la medical_data_source/*/`
2. **Resume with smaller limit**: `uv run wellbin scrape --limit 5`
3. **Skip completed studies**: Manually remove successfully downloaded PDFs from consideration

**Browser Session Recovery:**
```bash
# Kill all browser processes
pkill -f chrome

# Clear temporary files
rm -rf /tmp/.org.chromium.* 2>/dev/null || true

# Restart scraping with clean session
uv run wellbin scrape --limit 5
```

**Configuration Reset:**
```bash
# Backup current config
cp .env .env.backup

# Regenerate clean configuration
uv run wellbin config

# Restore credentials from backup
```

## Debugging Command Reference

**Essential Debugging Commands:**
```bash
# Debug with visible browser
uv run wellbin scrape --no-headless --limit 1

# Network and authentication debugging
uv run wellbin scrape --dry-run

# PDF conversion debugging
uv run wellbin convert --file-type lab

# System resource monitoring
htop  # or top
df -h  # disk space
```
