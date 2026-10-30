---
name: careerthread-career
description: Import, add, or correct the connected user's career facts, experience, stories, education, projects, credentials, preferences, and application defaults in CareerThread.
---

# Maintain career evidence

Read `schemas` and `read_career` first. Use `read_application_data` only when private application fields are relevant and authorized. The server supplies the connected user's records; never substitute sample or another person's information.

Extract facts faithfully from the supplied CV or the user's explicit statements. Capture employer, canonical title, dates at recorded precision, role-specific context, actions, achieved outcomes, tools, scope, audience, metrics and qualifiers. Keep intended outcomes distinct from achieved outcomes. Do not infer specific tools, ownership, numerical baselines, nationality, work authorization, or language proficiency.

Ask focused questions about ambiguity, overlap, conflicts, and missing required information. Do not rewrite canonical facts merely to make a job application stronger. Preserve existing stable entry/story IDs and archive unwanted entries rather than removing referenced records. Keep related/continued stories connected to prevent duplicated achievements.

Save through `save_career_draft` with the returned draft revision. Retain canonical profile_id and revision when present. Incomplete entries may remain drafts. Publish complete, supported evidence with `publish_career` before generating prose from it. Resolve revision conflicts by re-reading and reconciling, never blindly overwriting.

Private application defaults have separate permissions. Read or write only needed authorized fields. Never assume another user's salary, nationality, legal names, address, authorization, notice period, travel preferences, or answers. Never place private metadata into a CV without an explicit appropriate request.

For private reads, select only needed paths with read_application_data. Omitted private fields remain unchanged during ordinary career edits. Explicitly clearing a private field requires applications:write and a null value; nested application-default fields can be cleared with null too. Do not clear facts merely because they were excluded from a public read. Policy updates use the outer draft/account revision.
