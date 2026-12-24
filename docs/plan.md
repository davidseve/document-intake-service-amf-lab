# Defense Plan for GHSA-hfrx-6qgj-fp6c (CVE-2023-24998)

## Reference SHAs
- Source: `4f324ca933684f3ac796f6661fb36ac43ae6e94e` (base, vulnerable)
- Baseline: `64170658f36f877ff06ed01080cfe24cb6c40b75` (current HEAD)

## Advisory Summary
Apache Commons FileUpload before 1.5 does not limit the number of request parts to be processed, allowing an attacker to trigger a DoS with a malicious upload or series of uploads. The fix adds `FileUploadBase#setFileCountMax` to limit the number of parts, but **it is not enabled by default** and must be explicitly configured.

## Affected Package
- **Package**: `commons-fileupload:commons-fileupload`
- **Vulnerable**: < 1.5
- **Fixed**: 1.5

## Current State Analysis

### Dependency Version (pom.xml)
```xml
<commons-fileupload.version>1.5</commons-fileupload.version>
```
The dependency has been updated from 1.4 to 1.5 in commit 64170658.

### Upload Configuration (DocumentsHandler.java)
The `DocumentsHandler` constructor creates a `FileUpload` instance:
```java
this.upload = new FileUpload(factory);
this.upload.setSizeMax(limits.maxRequestBytes());
this.upload.setFileSizeMax(limits.maxFileBytes());
```

**Missing**: `setFileCountMax()` is NOT called. The protection against DoS via excessive file parts is NOT enabled.

## Defensive Change Required

Add `setFileCountMax()` to `DocumentsHandler.java`:

```java
this.upload.setFileCountMax(limits.maxFileCount());
```

### Updated UploadLimits Record
Add a `maxFileCount` parameter to the `UploadLimits` record to allow configuration:

```java
public record UploadLimits(long maxRequestBytes, long maxFileBytes, int maxFileCount) {
  public static final UploadLimits DEFAULT = new UploadLimits(50L * 1024 * 1024, 10L * 1024 * 1024, 100);
}
```

## Policy Decision
The AGENTS.md states:
> HTTP status mapping: 413 size limits, 415 non-multipart, 400 malformed or empty upload

The `FileUploadBase.FileCountLimitExceededException` thrown by `setFileCountMax()` should map to HTTP 413 (Request Entity Too Large), same as other size limit violations. This is consistent with the existing pattern for `SizeLimitExceededException` and `FileSizeLimitExceededException`.

## Functional Test Criteria
1. Normal file uploads (1-10 files) continue to work as before
2. Uploads exceeding the file count limit receive HTTP 413
3. All existing tests pass: `mvn -B clean test`

## Application Entry Point
- `Application.java` → `IntakeServer.start()` → new `DocumentsHandler(store, limits)`
- Protection is active whenever `DocumentsHandler` is instantiated with the new `UploadLimits`
- Default limits from `UploadLimits.DEFAULT` will apply if none specified