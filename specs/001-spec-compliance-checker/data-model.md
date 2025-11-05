# Data Model: Specification Compliance Checker

**Date**: 2025-01-05
**Feature**: 001-spec-compliance-checker

## Entity Definitions

### Requirement
Textual specification to check against documents.

**Attributes**:
- `id`: String (UUID) - Unique identifier
- `text`: String (required) - The requirement specification text
- `priority`: String (optional) - Priority level (P1, P2, P3)
- `createdAt`: DateTime - Creation timestamp

**Validation Rules**:
- `text` must be non-empty string, max 10,000 characters
- `priority` must be one of: P1, P2, P3 (if provided)

**Relationships**:
- One-to-many with ComplianceResult (one requirement can be checked against multiple documents)

### Document
Large content to analyze for compliance.

**Attributes**:
- `id`: String (UUID) - Unique identifier
- `filename`: String (optional) - Original filename
- `content`: String (required) - Extracted text content
- `format`: String (required) - File format (pdf, docx, txt, json)
- `size`: Number (optional) - File size in bytes
- `ownerId`: String (optional) - User/API key identifier for access control
- `createdAt`: DateTime - Creation timestamp

**Validation Rules**:
- `content` must be non-empty string, max 1,000,000 characters (10k words)
- `format` must be one of: pdf, docx, txt, json
- `size` must be positive number under 50MB (if provided)

**Relationships**:
- One-to-many with ComplianceResult (one document can be checked against multiple requirements)
- One-to-many with ProcessingChunk (one document splits into multiple chunks)

### ComplianceResult
Assessment outcome from checking a requirement against a document.

**Attributes**:
- `id`: String (UUID) - Unique identifier
- `requirementId`: String (UUID, required) - Reference to requirement
- `documentId`: String (UUID, required) - Reference to document
- `compliant`: Boolean (required) - Overall compliance assessment
- `confidenceScore`: Number (required) - Confidence level (70-100)
- `explanation`: String (required) - Detailed explanation of assessment
- `chunksProcessed`: Number (required) - Number of chunks analyzed
- `processingTime`: Number (optional) - Processing time in milliseconds
- `timestamp`: DateTime (required) - When assessment was completed

**Validation Rules**:
- `confidenceScore` must be between 70 and 100
- `chunksProcessed` must be positive integer
- `explanation` must be non-empty string, max 5,000 characters

**Relationships**:
- Many-to-one with Requirement
- Many-to-one with Document

### ProcessingChunk
Text segment created during document processing.

**Attributes**:
- `id`: String (UUID) - Unique identifier
- `documentId`: String (UUID, required) - Reference to source document
- `chunkIndex`: Number (required) - Position in document (0-based)
- `textContent`: String (required) - The chunk text
- `wordCount`: Number (required) - Number of words in chunk
- `startPosition`: Number (required) - Character position in original document
- `endPosition`: Number (required) - End character position in original document

**Validation Rules**:
- `wordCount` must be ≤1024
- `textContent` must be non-empty string
- `chunkIndex` must be non-negative integer

**Relationships**:
- Many-to-one with Document

### User (Future Extension)
System user with access controls.

**Attributes**:
- `id`: String (UUID) - Unique identifier
- `apiKey`: String (hashed) - API key for authentication
- `permissions`: Array<String> - Permission levels
- `createdAt`: DateTime - Creation timestamp
- `lastUsed`: DateTime - Last API usage

**Note**: User entity defined for future Redis-backed persistence, currently not implemented (in-memory only).

## Data Flow

### Compliance Checking Process
1. **Input**: Requirement + Document
2. **Parsing**: Document → ProcessingChunks (≤1024 words each, minimal overlap)
3. **Analysis**: Each ProcessingChunk → AI API analysis
4. **Aggregation**: Chunk results → ComplianceResult with confidence scoring
5. **Output**: ComplianceResult returned to user

### In-Memory Processing
- All entities exist only in memory during processing
- No persistence between requests
- Sequential processing (max 5 concurrent operations)
- Results returned immediately, not stored

## Validation Rules Summary

### Cross-Entity Validation
- ComplianceResult must reference valid Requirement and Document
- ProcessingChunk must belong to existing Document
- Confidence scores must reflect chunk-level analysis quality
- Processing time should correlate with document size and chunk count

### Business Rules
- Documents must contain extractable text (not images only)
- Requirements must be specific enough for AI analysis
- Confidence scores below 70 should trigger manual review recommendations
- Processing should complete within performance budgets (<5 min for 10k words)

## Future Extensions

### Redis-Backed Persistence
When Redis is added for scalability:
- User entity becomes active for authentication
- ComplianceResult can be cached for repeated requests
- Processing state can be persisted across restarts
- Rate limiting can be distributed across instances