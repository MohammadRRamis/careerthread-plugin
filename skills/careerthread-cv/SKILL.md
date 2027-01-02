---
name: careerthread-cv
description: Create or revise a general or job-specific CV from CareerThread evidence, with provenance, profile policy, rendered layout checks, and a downloadable PDF.
---

# Build a supported CV

Read `schemas`, profile policy, career evidence, and any existing CV before drafting. For a tailored CV, use the complete current job description and check existing job records. A general CV needs no invented target employer or job.

Follow [the CV rules](../../references/cv-rules.md). Plan relevance, source IDs, sections, page target, and space before writing. Career facts remain canonical; generated prose belongs in the CV. Save confirmed new facts through the career workflow first.

Use `validate_cv`, then `save_cv`, then `export_cv`. Re-read on revision conflicts. Inspect the returned layout findings and the actual PDF; revise until required checks pass. A valid schema or source ID is not proof of semantic or numerical faithfulness. Review the wording against its source yourself.

Return the final PDF, required evidence gaps, and any material unresolved limitations. Always give the person the PDF URL from `export_cv` as a clickable link, even when this session cannot open it. Say so if you could not view the pages yourself, and never substitute a PDF made outside CareerThread. Download promptly; URLs expire after five minutes and can be renewed with `download_export` while the export exists. For application use, save into a role-specific directory as `<Applicant Name> - CV.pdf`; do not use internal numbered filenames.

CV-only requests do not authorize applying. Do not call paid AI or external services on behalf of CareerThread; use the user's host capabilities within the authorized scope.
