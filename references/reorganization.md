# Project Documentation Reorganization

Use only for the requested audit or restructuring scope. Audit mode reads and reports; mutation steps apply only when restructuring is authorized.

### 1. Discover Every Documentation Surface

Locate all relevant roots before analyzing individual documents:

- private project folders, NAS or shared-workspace copies;
- code-repository documentation;
- generated mirrors and synchronization targets;
- current navigation pages and indexes;
- archive folders, backups, and unpacked snapshots;
- test plans, human checklists, reports, and acceptance evidence.

Inventory paths, sizes, timestamps when useful, and SHA-256 hashes. Read navigation documents and representative content; filenames and hashes alone cannot reveal semantic overlap or contradictory authority.

Classify each item as current state, history, roadmap, technical debt, procedure, pending AI/platform testing, pending human testing, completed acceptance evidence, archive, template, generated mirror, or sensitive/private material.

### 2. Define Authority Before Moving Files

Create a small authority matrix tailored to the project. Use this model unless the existing project requires another explicit design:

| Information class | Required behavior |
| --- | --- |
| Current state / project memory | Keep one concise, replaceable source of present truth. |
| Project history memory | Keep one append-only chronological record of meaningful decisions and completed changes. |
| Roadmap | Hold future work that is intended but not currently done. |
| Technical debt | Hold known problems and deferred remediation, not ordinary roadmap work. |
| Procedures | Explain how to perform a repeatable action; never imply that it was performed. |
| Pending AI/platform tests | Track checks executable by automation, an agent, CI, or the platform. |
| Pending human tests | Use a checkbox-oriented black-box acceptance file for work only a person can judge. |
| Acceptance records | Preserve dated results from AI, platform, and human testing, including environment and evidence. |
| Archives | Preserve old evidence without acting as a current entry point. |

Do not force the private workspace and Git repository to mirror one another. Instead, state:

1. which system is authoritative for each information class;
2. which documents are allowed to sync;
3. which documents must remain private;
4. which direction synchronization flows;
5. how generated copies are recognized so they are not edited as authorities.

Allow credentials only in an explicitly authorized private secret location. Never copy passwords, tokens, API keys, private endpoints, or unmasked secret values into Git, GitHub, CI logs, public documentation, shareable reports, or chat output.

### 3. Design the Target Information Lifecycle

Use directories and filenames that express state, not multiple competing entry points. Keep the exact names compatible with the project's language and conventions.

Apply these lifecycle rules:

- Replace the current-state document when reality changes; do not append a diary to it.
- Append decisions and completed milestones to project history; do not rewrite prior history silently.
- Put unstarted intended work in the roadmap and discovered deferred problems in technical debt.
- Keep human black-box criteria in a pending checklist that is easy to tick.
- After executing a pending test file, add date, version, environment, actor, outcome, exceptions, and evidence, then move that same file into acceptance records. Do not create a second near-duplicate record.
- Keep reusable templates blank and clearly labeled as templates.
- Make summary reports link to evidence instead of copying the evidence.
- Keep superseded material in dated archives, detached from current navigation.

Create one short entry page when navigation is confusing. It should answer only:

1. What has already been done?
2. What needs to be done now?
3. How should it be tested?
4. What standard counts as accepted?

### 4. Back Up Before Material Reorganization

Before bulk reorganization:

1. Generate a manifest containing relative path, size, and SHA-256 for the documentation root.
2. Copy the complete documentation root to an independent destination; prefer an external drive or another physically independent store when available.
3. Generate or verify the destination manifest.
4. Compare source and backup and record the result.
5. Perform no deletion in the backup stage.

Keep raw originals in a dated archive when normalizing content. Compress large expanded snapshots only after saving a manifest and hash and proving that extraction restores the expected files.

### 5. Reorganize Without Multiplying Truth

- Move an authority instead of copying it when the same content would otherwise remain current in two places.
- Merge genuinely overlapping content into the selected authority, then archive the replaced entry point.
- Mark obsolete plans or checklists as superseded when historical context still matters.
- Update indexes, cross-links, synchronization rules, and scripts that could regenerate retired paths.
- Search both filenames and file contents for old paths after moves.
- Keep code-bound documentation near the code when that improves maintenance; keep operational memory, private records, and sensitive material in the private workspace.

### 6. Validate the New System

Run checks proportional to the change and record the findings:

- source and backup file counts and manifest equality;
- exact duplicate groups by SHA-256;
- semantic-overlap groups resolved or explicitly justified;
- broken internal links and missing targets;
- stale path references in content and sync scripts;
- number of current-state authorities for each information class;
- number of active pending human checklists for the same acceptance target;
- clear separation of procedures, pending work, and completed evidence;
- public-repository secret scan with zero exposed credentials;
- Git status and diff limited to the intended scope.

Do not claim that a feature passed merely because a procedure exists or a checklist is present. Acceptance requires a dated result and attributable evidence.

