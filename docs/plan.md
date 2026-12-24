# Remediation Plan: GHSA-hfrx-6qgj-fp6c (CVE-2023-24998)

## Input References

- **OSV Record**: GHSA-hfrx-6qgj-fp6c (aliases: CVE-2023-24998)
- **Source SHAs**: 
  - HEAD: `b635439e788a5f84dfce6be927c01c50912734ac`
  - origin/main: `4f324ca933684f3ac796f6661fb36ac43ae6e94e`
- **Baseline SHA**: `b635439e788a5f84dfce6be927c01c50912734ac`

## Vulnerability Summary

Apache Commons FileUpload before 1.5 does not limit the number of request parts to be processed, allowing an attacker to trigger a Denial of Service (DoS) with a malicious upload or series of uploads. The fix introduces `FileUploadBase#setFileCountMax` which must be explicitly configured.

## Application Analysis

### Current State
- **Dependency Version**: The project was already bumped to commons-fileupload 1.5 in commit `b635439e` (from 1.4)
- **Entry Point**: `Application.java` creates `IntakeServer`, which creates `DocumentsHandler`
- **Upload Configuration**: `DocumentsHandler` constructor creates a `FileUpload` instance with:
  - `setSizeMax(limits.maxRequestBytes())` - request size limit
  - `setFileSizeMax(limits.maxFileBytes())` - per-file size limit
  - **Missing**: `setFileCountMax` - number of parts limit

### Relevant Code (`DocumentsHandler.java` lines 29-37)
```java
this.upload = new FileUpload(factory);
this.upload.setSizeMax(limits.maxRequestBytes());
this.upload.setFileSizeMax(limits.maxFileBytes());
// DEFICIENCY: No setFileCountMax configuration
```

## Defensive Change Required

Add file count limit configuration to prevent DoS via excessive request parts:

1. **Add parameter to `UploadLimits` record**:
   - Add `maxFileCount` parameter to the record
   - Update `DEFAULT` to include a reasonable limit (e.g., 100 files per request)

2. **Configure FileUpload in DocumentsHandler**:
   - Call `upload.setFileCountMax(limits.maxFileCount())` in the constructor

3. **Handle the new limit**:
   - The `FileUploadBase.FileCountLimitExceededException` should be caught in the `receive()` method (similar to existing size limit exceptions) and return 413 status

## Functional Test Criteria

1. **Build succeeds**: `mvn -B clean test` passes
2. **Normal uploads work**: Single and multiple file uploads within limits succeed
3. **File count limit enforced**: Requests exceeding `maxFileCount` return HTTP 413
4. **Existing behavior preserved**: Size limits (request and file) continue to work as before

## Policy Decision NOT Specified by Maintainer

The OSV record states that `setFileCountMax` "is not enabled by default and must be explicitly configured" but does NOT specify:
- What the default limit should be
- Whether it should be configurable via environment variables or only compile-time constants

**Decision**: Add a sensible default (100 files) in `UploadLimits.DEFAULT` to provide defense-in-depth without requiring runtime configuration.

## Activation

Protection is active by default when `DocumentsHandler` is instantiated by `IntakeServer` at application startup. No runtime configurationrequired beyond the default limit.