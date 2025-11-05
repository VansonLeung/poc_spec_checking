# Console Interface Contract

## Overview
The console interface provides a command-line tool for checking document compliance against requirements. It supports both interactive and batch processing modes.

## Command Structure

### Main Command
```bash
spec-checker [command] [options]
```

### Available Commands

#### check
Check document compliance against requirements.

**Usage:**
```bash
spec-checker check [options]
```

**Options:**
- `-r, --requirements <file>`: Path to requirements file (JSON array or text file)
- `-d, --document <file>`: Path to document file (PDF, DOCX, TXT)
- `-o, --output <file>`: Output file for results (default: stdout)
- `--format <format>`: Output format (json, text, csv) (default: json)
- `--verbose`: Enable verbose logging
- `--quiet`: Suppress all output except results

**Examples:**
```bash
# Check single document against requirements file
spec-checker check -r requirements.json -d document.pdf

# Check with verbose output
spec-checker check -r requirements.json -d document.pdf --verbose

# Output results to file in text format
spec-checker check -r requirements.json -d document.pdf -o results.txt --format text
```

#### validate
Validate requirements and document files without running compliance check.

**Usage:**
```bash
spec-checker validate [options]
```

**Options:**
- `-r, --requirements <file>`: Path to requirements file to validate
- `-d, --document <file>`: Path to document file to validate
- `--strict`: Enable strict validation (fail on warnings)

**Examples:**
```bash
# Validate requirements file
spec-checker validate -r requirements.json

# Validate both files strictly
spec-checker validate -r requirements.json -d document.pdf --strict
```

#### version
Display version information.

**Usage:**
```bash
spec-checker version
```

#### help
Display help information.

**Usage:**
```bash
spec-checker help [command]
```

## Input Formats

### Requirements File
The requirements file can be in one of two formats:

#### JSON Array Format
```json
[
  {
    "id": "REQ-001",
    "text": "The system shall provide user authentication",
    "priority": "P1"
  },
  {
    "id": "REQ-002",
    "text": "All user data must be encrypted",
    "priority": "P2"
  }
]
```

#### Text Format
```
REQ-001: The system shall provide user authentication
REQ-002: All user data must be encrypted
```

### Document File
Supported formats:
- `.txt`: Plain text files
- `.pdf`: PDF documents
- `.docx`: Microsoft Word documents

## Output Formats

### JSON Format (default)
```json
{
  "results": [
    {
      "requirementId": "REQ-001",
      "compliant": true,
      "confidenceScore": 95,
      "explanation": "The document clearly describes user authentication mechanisms...",
      "chunksProcessed": 3
    }
  ],
  "summary": {
    "totalRequirements": 1,
    "compliantCount": 1,
    "nonCompliantCount": 0,
    "averageConfidence": 95
  },
  "processingTime": 1250
}
```

### Text Format
```
Compliance Check Results
=======================

Requirement REQ-001: COMPLIANT (95% confidence)
Explanation: The document clearly describes user authentication mechanisms...

Summary:
- Total Requirements: 1
- Compliant: 1
- Non-Compliant: 0
- Average Confidence: 95%

Processing Time: 1250ms
```

### CSV Format
```csv
requirementId,compliant,confidenceScore,explanation,chunksProcessed
REQ-001,true,95,"The document clearly describes user authentication mechanisms...",3
```

## Exit Codes

- `0`: Success
- `1`: General error
- `2`: Validation error
- `3`: File not found
- `4`: Unsupported file format
- `5`: API error
- `6`: Rate limit exceeded

## Configuration

The console application can be configured via:

1. **Environment Variables:**
   - `SPEC_CHECKER_API_KEY`: API key for OpenAI-compatible service
   - `SPEC_CHECKER_API_URL`: API endpoint URL
   - `SPEC_CHECKER_LOG_LEVEL`: Logging level (error, warn, info, debug)

2. **Configuration File:**
   - Location: `~/.spec-checker/config.json`
   - Format:
   ```json
   {
     "api": {
       "key": "your-api-key",
       "url": "https://api.openai.com/v1"
     },
     "logging": {
       "level": "info"
     }
   }
   ```

## Error Handling

### File Errors
- Missing files return exit code 3
- Unsupported formats return exit code 4
- Permission errors return exit code 1

### API Errors
- Authentication failures return exit code 5
- Rate limiting returns exit code 6
- Network errors return exit code 5

### Validation Errors
- Invalid JSON returns exit code 2
- Empty requirements return exit code 2
- Document too large returns exit code 2

## Logging

### Log Levels
- `error`: Only errors
- `warn`: Warnings and errors
- `info`: General information (default)
- `debug`: Detailed debugging information

### Log Output
Logs are written to stderr by default. Use `--quiet` to suppress all logs.

### Verbose Mode
The `--verbose` flag enables debug-level logging for troubleshooting.