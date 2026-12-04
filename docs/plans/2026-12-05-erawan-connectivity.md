# Erawan connectivity and page order — 2026-12-05

- [x] Put Backup connectivity second, immediately after the intro, followed by Start in the wizard as section 3, then the workflow picker and examples, as Will requested.
- [x] Audit against Erawan’s user guide and endpoint implementations. Separate SMB/CIFS, WebDAV and FTP; name Termux/SFTP, MTP and wireless ADB explicitly. Keep unsupported routes marked No and unvalidated writing through Termux marked Check. State the local-destination limit for USB ADB, KDE Connect and Quick Share.
- [x] Update the source A4 overview in Erawan, regenerate its PDF and copy it into this site. Correct Drive destinations, phone routes, system-disk opt-in and public repository status.

## Design review

Applied the [shared Alan Cooper filter](/home/will/docs/howtos/alan-cooper-design-filter.md). Primary visitor goal: determine whether their source and destination work before investing time in examples. Evidence: Will explicitly requested connectivity first and the wizard immediately below it; the live PDF still had private-repository wording and obsolete Drive status. The visitor now reads intro → connectivity → wizard → workflow picker and examples → verification → setup links. Existing table semantics, responsive styling and optional endpoint details remain. This reorders existing sections, without adding a workflow. Interrupted browsing can resume through the existing section anchors.

Acceptance: rendered section order agrees with the requested order, endpoint claims match the user guide, all original examples remain available, and the PDF stays two A4 pages with no split rows, stranded headings or footer overflow. Manuals reviewed: the user guide already documents these routes; the A4 needed the corrections above. Website tests pass (6 test files). Browser checks passed at 1440 px and 390 px: connectivity is section 2, wizard section 3, all 16 connectivity rows and three example workflows present, no horizontal page overflow. PDF page count and both rasterized pages inspected. Production build passed: 180 pages. Publication follows the requested commit and push.


## Publication and verification

- [x] Published v0.1.305 from site commit `7d443f2`; Erawan source/PDF commit `c0f5570` is pushed. Verified the live HTML order: intro, connectivity, wizard, situations. The live PDF SHA-256 equals the regenerated source PDF.
- [x] Website tests (6 files), production build (180 pages), desktop/mobile layout checks and CLI help smoke checks passed.
- [x] Full Erawan CLI verification PASS on 2026-12-05: **662 passed, 14 skipped, 218 subtests passed**, exit 0 in 784.41 seconds. Command: `python3 -m pytest -q tests -x --tb=short -o faulthandler_timeout=45`; diagnostic flags do not omit tests. CLI help checks also passed. Live backend tests stayed disabled. The earlier failure and termination did not reproduce; no application-code change was warranted. Removed a stale local pytest failure entry for a deleted Drive test. The earlier incomplete-validation item is resolved.
