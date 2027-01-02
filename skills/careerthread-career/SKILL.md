---
name: careerthread-career
description: Import, add, or correct the connected user's career facts, experience, stories, education, projects, credentials, preferences, and application defaults in CareerThread.
---

# Maintain career evidence

Read `schemas` and `read_career` first. Use `read_application_data` only when private application fields are relevant and authorized. The server supplies the connected user's records; never substitute sample or another person's information.

Extract facts faithfully from the supplied CV or the user's explicit statements. Capture employer, canonical title, and dates at recorded precision as entry fields. Do not infer specific tools, ownership, numerical baselines, nationality, work authorization, or language proficiency.

Everything about the work itself goes in stories. A story is one free-form text in the `story` field, for experience, projects, and activities alike. Let the person talk: invite them to tell you what happened in that job or project, what they were responsible for, what they did, and how it turned out, in any order. Never ask them to fill in separate context, action, or outcome fields, or to restructure what they said. Save their account close to their own words, including every tool, number, qualifier, scope, and audience they mention. When a result was a goal, or they are unsure it happened, keep that wording in the text so it is never read as achieved.

When importing a CV, create the entries and turn what it says about each one into stories, one per distinct piece of work. Then look for what is missing, such as thin roles, results without numbers, or unclear personal contribution, and ask about the most useful gaps a few at a time in plain conversation. Add the answers to the matching story. Skipping a question is fine.

Ask focused questions about ambiguity, overlap, conflicts, and missing required information. Do not rewrite canonical facts merely to make a job application stronger. Preserve existing stable entry/story IDs and archive unwanted entries rather than removing referenced records. Keep related/continued stories connected to prevent duplicated achievements.

Save through `save_career_draft` with the returned draft revision. Retain canonical profile_id and revision when present. Incomplete entries may remain drafts. Publish complete, supported evidence with `publish_career` before generating prose from it. Resolve revision conflicts by re-reading and reconciling, never blindly overwriting.

Private application defaults have separate permissions. Read or write only needed authorized fields. Never assume another user's salary, nationality, legal names, address, authorization, notice period, travel preferences, or answers. Never place private metadata into a CV without an explicit appropriate request.

For private reads, select only needed paths with read_application_data. Omitted private fields remain unchanged during ordinary career edits. Explicitly clearing a private field requires applications:write and a null value; nested application-default fields can be cleared with null too. Do not clear facts merely because they were excluded from a public read. Policy updates use the outer draft/account revision.
