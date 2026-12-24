# Remediation Handoff: GHSA-hfrx-6qgj-fp6c (CVE-2023-24998)

## Summary

Applied defensive remediation for the Apache Commons FileUpload denial of service vulnerability (CVE-2023-24998). The fix adds a file count limit to prevent DoS attacks via excessive request parts.

## Changes Made

### 1. UploadLimits.java
- Added `maxFileCount` parameter to the record
- Set default limit to 100 files per request: `new UploadLimits(50L * 1024 * 1024, 10L * 1024 * 1024, 100)`

### 2. DocumentsHandler.java
- Added `upload.setFileCountMax(limits.maxFileCount())` in constructor to enable the limit
- Added handling for `FileCountLimitExceededException` to return HTTP 413 (Payload Too Large)
- Added import for `FileCountLimitExceededException`

### 3. IntakeServerTest.java
- Updated existing test to use 3-argument `UploadLimits` constructor
- Added new test: `rejectsWhenFileCountExceedsDefaultLimit()` - uses actual default (100 files) to verify the mitigation is active

## Test Results

```
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

All 13 tests pass, including:
- `storesAnUploadedDocument` - single file upload
- `storesEveryDocumentInOneRequestAndIgnoresPlainFields` - multiple files upload (2 files)
- `rejectsADocumentAboveTheSizeLimit` - file size limit still works
- `rejectsWhenFileCountExceedsDefaultLimit` (NEW) - file count limit enforcement with default value

## Policy Decision

The OSV advisory states `setFileCountMax` "is not enabled by default and must be explicitly configured." A sensible default (100 files) was chosen to provide defense-in-depth without requiring runtime configuration. This is appropriate for most use cases while protecting against the DoS vector.

## Application Behavior

- Protection is active by default when `DocumentsHandler` is instantiated
- Requests exceeding 100 file parts receive HTTP 413 (Payload Too Large)
- The limit is enforced on the normal runtime path, not as optional configuration
- Existing size limits continue to work as before