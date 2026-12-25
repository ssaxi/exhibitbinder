# ExhibitBinder v5.0 Production — Verified Commercial Feature Changelog (For Gemini & Silver Submissions)

**Product:** ExhibitBinder v5.0 (Production Release)  
**Corporate Owner:** Dawn of Verity Strategic Intelligence Bureau Inc. (Toronto, ON, Canada)  
**Live Storefront:** https://exhibitbinder.dawnofverity.com  
**Free Interactive Demo (3-exhibit cap, watermarked PDF):** https://exhibitbinder.dawnofverity.com/demo  
**Commercial Status:** Live & accepting purchases (`PURCHASES_PAUSED = "false"`). Independently verified across 321 Dot checks + 15/15 WebKit/Safari desktop & mobile checks.

---

## 1. What's New in v5.0 Production (Verified Changes from v4)
- **Guided 3-Step Legal Workflow:** Streamlined Matter → Exhibits → Review & Export workspace with collapsible drawers, live exhibit counter, and drag-and-drop multi-file import.
- **Dark-First Workspace + Instant Light Canvas Toggle:** Approved midnight-navy dark-first workspace with an immediately accessible **Light Canvas** toggle (persisted locally), while always generating **professional white-page PDF output**.
- **100% Zero-External-Request Offline Architecture:** Removed external Google Fonts dependency from both offline editions (`0` third-party network requests in Commercial v5.0).
- **Hardened Data Protection & Concurrency:**
  - Atomic `IndexedDB` persistence across reloads with multi-tab optimistic concurrency protection (stale tabs cannot overwrite newer edits or sample loads).
  - Sample-matter loading warns before replacing existing matter data, drafts, firm logos, or attachments; declining leaves all data intact.
  - Invalid or empty file replacements never overwrite valid existing attachments.
- **Fail-Closed Evidence Safety (Zero Silent Alteration):**
  - Preserves filled printable PDF form values (verified `$19,876.54` & checked boxes), validated page rotation, Western accents, and existing foreign-language source PDFs.
  - Explicitly blocks corrupt, password-encrypted, cropped/shifted-geometry PDFs, optional-content layers (OCGs), unflattened annotations, unsafe/unflattened form widgets, and unsupported non-Latin generated metadata before any PDF is emitted.
- **Seamless V4 → V5 Entitlement & Data Compatibility:** Existing V4 perpetual licence holders automatically receive v5.0 at no additional cost; existing V4 IndexedDB matters and `.ebbackup.json` backups migrate cleanly with byte-exact fidelity.
- **Accessibility & Cross-Browser Verification:** Verified on Chrome, Edge, Firefox, and Safari/WebKit (desktop & mobile viewports) with accessible modal focus trapping, Escape handling, and keyboard navigation.

---

## 2. Approved Licensing & Pricing (CAD — One-Time Perpetual Purchase)
Proprietary commercial software (not free or open-source software). No subscriptions, no DRM, no online activation server.
- **Personal Edition:** **\$49 CAD** intro (reg. \$69 CAD) — 1 user, non-commercial personal dispute preparation
- **Professional Edition:** **\$229 CAD** intro (reg. \$319 CAD) — 1 practitioner, unlimited client matters, commercial use, firm branding & reusable templates
- **Firm Edition (5 Users):** **\$799 CAD** intro (reg. \$1,099 CAD) — up to 5 named concurrent users within one entity, standardized firm branding & templates

---

## 3. Verified Limitations (Must Be Disclosed Accurately in Submissions)
- Document-formatting software only — **not legal advice** and **not a redaction or PDF sanitization tool**.
- No built-in OCR (pre-OCR scanned PDFs beforehand where required by court/tribunal rules).
- Generated cover/index/chronology text uses bundled standard Latin PDF fonts (supported Western accents preserved; existing foreign-language source PDFs export intact).
- Browser-based deletion removes records from IndexedDB in one transaction and is not forensic secure erasure of previously exported PDFs or OS/browser backups.
