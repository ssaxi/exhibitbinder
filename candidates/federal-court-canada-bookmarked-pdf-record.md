# Preparing a Bookmarked PDF Record for the Federal Court of Canada

A practical offline document-assembly workflow for already text-searchable PDF materials. Updated December 26, 2026.

The [Federal Court of Canada E-Filing guidelines](https://www.fct-cf.gc.ca/en/pages/online-access/e-filing) (incorporating the *Federal Courts Rules* and the *Amended Consolidated General Practice Guidelines* of June 20, 2025) set out specific technical requirements for electronic filings through the Court's Electronic Filing System:

- **PDF format without password protection:** All e-filed documents must be unencrypted PDFs. (Confidential documents subject to a confidentiality order follow a separate Registry submission procedure and are not uploaded through the standard E-Filing portal.)
- **Searchable text:** Any typed text must be searchable; scanned documents should have OCR completed beforehand using a suitable OCR tool.
- **Electronic bookmarks for every tab:** Bookmarks should be inserted anywhere a physical tab would appear in a paper filing. Where proof of service is combined with the filing in a single PDF, the proof of service should also be bookmarked.
- **File size and volume limits:** Each e-filing submission has a maximum file size of **100 MB** (approximately 500 pages). Records exceeding 100 MB must be compressed or divided into the fewest clearly labeled volumes possible (e.g., *Volume 1 of 2*, *Volume 2 of 2*).

## Step-by-Step Local Assembly Workflow

1. **Prepare searchable, unencrypted source PDFs:** Gather the required documents in order (for example: *Notice of Application*, *Applicant's Affidavit*, *Certified Tribunal Record Excerpts*, and *Proof of Service* — fictional workflow labels, not a list of required documents). Run OCR on any scanned pages beforehand and confirm no source PDF is password-protected.
2. **Import locally into ExhibitBinder v5.0:** Open [ExhibitBinder](https://exhibitbinder.dawnofverity.com) in your desktop browser (zero cloud uploads). Add each PDF or photograph, assign clear tab identifiers and document titles so each tab generates a matching `/Outlines` PDF bookmark, and optionally enable sequential Bates numbering.
3. **Export and verify the compiled PDF:** Generate the white-page PDF binder locally. Open the exported PDF in Adobe Acrobat Reader, macOS Preview, Chrome, or Edge to verify that every internal Exhibit Index link (`/Subtype /Link`) and `/Outlines` bookmark jumps to the exact intended page, that searchable text is intact, and that the file size is under the 100 MB e-filing limit (splitting into labeled volumes if needed).
4. **Confirm current Court rules before filing:** Always verify current *Federal Courts Rules* formatting (fonts, margins, page numbering), service deadlines, proof-of-service requirements (Form 146A / 146B), and any case-management directions before submitting through the Federal Court E-Filing System.

## Verified v5.0 Scope & Limitations

ExhibitBinder v5.0 is proprietary, one-time-purchase document-formatting software owned by **Dawn of Verity Strategic Intelligence Bureau Inc.** (Personal **$49 CAD**, reg. $69; Professional **$229 CAD**, reg. $319; Firm 5-User **$799 CAD**, reg. $1,099 — perpetual v5.0 licence, no subscriptions). It is **not** legal advice, an OCR engine, a redaction or PDF sanitization tool, an e-filing service, or a guarantee of court acceptance. To prevent silent alteration or hidden-content disclosure, ExhibitBinder v5.0 explicitly blocks corrupt or password-encrypted PDFs, cropped/shifted-geometry PDFs, optional-content layers (OCGs), unflattened annotations, unsafe form widgets, and unsupported non-Latin characters in generated cover/index/chronology metadata (existing foreign-language source PDFs export intact).

- [Try the Free Interactive Demo (3-exhibit cap, watermarked — evaluation only, not for filing)](https://exhibitbinder.dawnofverity.com/demo)
- [View Perpetual CAD Pricing](https://exhibitbinder.dawnofverity.com/#pricing)
