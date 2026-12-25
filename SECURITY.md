# Security & Privacy Architecture — ExhibitBinder

- **Zero Cloud Uploads:** The commercial ExhibitBinder application runs 100% locally in the user's browser with zero third-party network requests and zero telemetry.
- **Atomic Local Storage:** Matter metadata, templates, and binary attachments are committed atomically in browser `IndexedDB` with multi-tab optimistic concurrency protection.
- **Fail-Closed Evidence Handling:** Cropped/shifted-geometry PDFs, optional-content layers, unflattened annotations, hidden/unflattened form widgets, and corrupt/encrypted PDFs are explicitly blocked before export.
- **Procurement & IT Security Sheet:** https://exhibitbinder.dawnofverity.com/guides/firm-procurement-security-sheet
- **Security Contact:** `bureau@dawnofverity.com`
