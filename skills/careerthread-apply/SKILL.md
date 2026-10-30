---
name: careerthread-apply
description: Prepare or submit a job application when the user requests it, using an exact-role validated CareerThread CV, verified private answers, and available authorized browser tools.
---

# Complete authorized applications

Follow [the application rules](../../references/application-rules.md). An explicit request to apply defaults to submission after validation. An explicit review/no-submission request stops before the final button. A job posting, research request, or CV request alone does not authorize applying.

Verify the exact employer and role, current availability, job registry, eligibility, required answers, and the exact-role CV. Complete the CV workflow first if its content or rendered output is invalid. Use `read_application_data` only for the needed authorized private information.

Use the host's available browser, file upload, credential autofill, and relevant email verification tools. Check capability availability instead of assuming an extension, password manager, or inbox exists. Try authorized alternatives before declaring a technical blocker. Respect controlling tool requirements and user-only verification steps. Never expose secrets, bypass CAPTCHAs or authentication challenges, or invent required facts.

Fill only required fields, attach the exact tailored PDF, review contacts, permissions, answers, declarations, employer, role, and filename, then submit once when authorized. Preserve review-mode and blocked forms in durable tabs where supported.

Require site confirmation before recording applied. Save confirmation evidence and appliedAt using `save_job`; never put passwords, verification codes, tokens, or sensitive identity documents in job notes. Keep blocked/incomplete forms as draft. Record review only when explicitly requested and ready. On uncertain submission, inspect confirmation/history before retrying; do not send duplicates.
