---
name: careerthread-onboarding
description: Set up or diagnose the CareerThread connection, account access, and available career, CV, search, or browser capabilities.
---

# Connect CareerThread

Call CareerThread `account`, then `schemas` and `read_career`. If authentication is missing, use the host's OAuth connection flow. The user must have an invited Google account. Do not ask for database credentials, copy access tokens, or connect directly to Postgres.

Explain which capabilities are available in this session: reading a supplied CV/file, web research, browser interaction, file download/upload, and application-related sign-in or verification. MCP access does not itself provide these capabilities. Use only available tools and honor their permission requirements. If a required capability is absent, explain the exact missing connection and continue independent authorized work.

For an empty profile, offer to import a user-supplied CV, then ask conversationally about what it leaves out, or let the person simply talk through their jobs and projects. Save incomplete information as a career draft. Unknown information remains unknown. Confirm ambiguities and new inferred facts before treating them as canonical evidence.

Route career maintenance to careerthread-career, discovery to careerthread-jobs, CVs to careerthread-cv, and authorized applications to careerthread-apply. A request for research or CV generation does not authorize applications.

The same workflows are available through `get_guidance` without installing skills. Read the `career`, `cv`, `jobs`, or `applications` topic before that task. The CV topic includes the complete CV rules. Use `schemas` for current data shapes and the connected user's policy; never apply the operator's personal history or defaults to another user.
