# Quickstart Guide

## Overview
This guide will get you up and running with the Specification Compliance Checker in under 5 minutes.

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- OpenAI API key (or compatible service)

## Installation

### Option 1: Clone and Install
```bash
git clone <repository-url>
cd spec-compliance-checker
npm install
```

### Option 2: Quick Setup Script
```bash
# Download and run setup script
curl -fsSL https://example.com/setup.sh | bash
```

## Configuration

### 1. Set API Key
```bash
# Set environment variable
export OPENAI_API_KEY="your-api-key-here"

# Or create config file
mkdir -p ~/.spec-checker
cat > ~/.spec-checker/config.json << EOF
{
  "api": {
    "key": "your-api-key-here",
    "url": "https://api.openai.com/v1"
  }
}
EOF
```

### 2. Verify Installation
```bash
# Check version
npm run version

# Run health check
npm run health
```

## Basic Usage

### Console Interface

#### Check Single Document
```bash
# Create sample requirements
cat > requirements.json << EOF
[
  {
    "id": "SEC-001",
    "text": "All user passwords must be hashed",
    "priority": "P1"
  }
]
EOF

# Create sample document
cat > document.txt << EOF
Our system implements secure password storage using bcrypt hashing
with salt rounds of 12. User passwords are never stored in plain text.
EOF

# Run compliance check
npm run check -- -r requirements.json -d document.txt
```

#### Check Multiple Requirements
```bash
# Create comprehensive requirements
cat > security-reqs.json << EOF
[
  {
    "id": "SEC-001",
    "text": "All user passwords must be hashed",
    "priority": "P1"
  },
  {
    "id": "SEC-002",
    "text": "User sessions must timeout after 30 minutes",
    "priority": "P2"
  },
  {
    "id": "SEC-003",
    "text": "All data in transit must use TLS 1.3",
    "priority": "P1"
  }
]
EOF

# Run check with verbose output
npm run check -- -r security-reqs.json -d security-doc.pdf --verbose
```

### API Interface

#### Start the Server
```bash
# Development mode
npm run dev

# Production mode
npm run build
npm start
```

#### API Usage Examples

**Health Check:**
```bash
curl http://localhost:3000/api/v1/health
```

**Compliance Check (JSON):**
```bash
curl -X POST http://localhost:3000/api/v1/compliance/check \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-api-key" \
  -d '{
    "requirements": [
      {
        "id": "REQ-001",
        "text": "System must provide user authentication"
      }
    ],
    "document": {
      "content": "Our application includes JWT-based authentication..."
    }
  }'
```

**Compliance Check (File Upload):**
```bash
curl -X POST http://localhost:3000/api/v1/compliance/check \
  -H "X-API-Key: your-api-key" \
  -F "requirements=[{\"id\":\"REQ-001\",\"text\":\"System must provide authentication\"}]" \
  -F "document=@requirements.pdf"
```

## Output Examples

### Successful Compliance Check
```json
{
  "results": [
    {
      "requirementId": "SEC-001",
      "compliant": true,
      "confidenceScore": 92,
      "explanation": "The document explicitly mentions bcrypt hashing with salt rounds, indicating compliance with password hashing requirements.",
      "chunksProcessed": 2
    }
  ],
  "summary": {
    "totalRequirements": 1,
    "compliantCount": 1,
    "nonCompliantCount": 0,
    "averageConfidence": 92
  },
  "processingTime": 850
}
```

### Non-Compliant Result
```json
{
  "results": [
    {
      "requirementId": "SEC-002",
      "compliant": false,
      "confidenceScore": 88,
      "explanation": "The document does not mention session timeout mechanisms. While authentication is covered, automatic session expiration after 30 minutes is not specified.",
      "chunksProcessed": 3
    }
  ],
  "summary": {
    "totalRequirements": 1,
    "compliantCount": 0,
    "nonCompliantCount": 1,
    "averageConfidence": 88
  },
  "processingTime": 920
}
```

## Troubleshooting

### Common Issues

**API Key Not Set:**
```
Error: OPENAI_API_KEY environment variable not set
Solution: export OPENAI_API_KEY="your-key-here"
```

**File Not Found:**
```
Error: ENOENT: no such file or directory
Solution: Check file paths and permissions
```

**Rate Limit Exceeded:**
```
Error: 429 Rate limit exceeded
Solution: Wait and retry, or reduce request frequency
```

**Large Document Error:**
```
Error: Document too large (>1MB)
Solution: Split document into smaller sections
```

### Debug Mode
```bash
# Enable debug logging
DEBUG=spec-checker:* npm run check -- -r reqs.json -d doc.pdf

# Check API connectivity
curl -v http://localhost:3000/api/v1/health
```

## Next Steps

1. **Explore Advanced Features:**
   - Batch processing multiple documents
   - Custom confidence thresholds
   - Integration with CI/CD pipelines

2. **Integration Examples:**
   - GitHub Actions workflow
   - Jenkins pipeline
   - Custom scripts

3. **API Documentation:**
   - Full OpenAPI specification
   - Authentication details
   - Rate limiting information

## Support

- **Documentation:** See `/docs` directory
- **Issues:** GitHub Issues
- **Discussions:** GitHub Discussions

---

**Time to complete:** ~5 minutes
**Next:** Try the advanced features or integrate into your workflow!