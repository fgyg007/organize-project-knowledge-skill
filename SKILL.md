---
name: organize-project-knowledge
description: "Organize project documentation and its sources of truth, or maintain project memory and recovery checkpoints. Use for documentation audits, restructuring, explicit checkpoint recovery or writing project pickup documents. Do not trigger on routine task continuation."
---

# Organize Project Knowledge

Treat project documentation as an operating system for decisions and execution, not as a pile of files. Preserve evidence, make every information class have one authority, and prove the result with measurable checks.

## Apply the Operating Principles

- Match inspection to the requested scope. A project-wide audit must cover its relevant surfaces; a narrow note update or task resumption does not require that audit. State the limits of the conclusion.
- Give every information class one source of truth. Let other files link to it instead of restating it.
- Separate current truth, historical truth, future intent, unresolved debt, reusable procedure, pending work, and completed evidence.
- Distinguish exact duplicates, semantic overlap, obsolete entry points, deliberate mirrors, and dated snapshots. Do not call files duplicates merely because their names resemble each other.
- Make storage boundaries explicit. A private workspace and a code repository may have different structures and content.
- Preserve recoverability before bulk moves, rewrites, archive compression, or deletion.
- Report completion with counts, paths, hashes, link checks, and scoped diffs rather than saying that the result “looks cleaner.”

## Choose the Work Mode

Use the narrowest mode supported by the request and existing authorization:

- **Memory update:** locate the existing current-state/history authority, update only the requested facts, and verify affected links. Do not create a new documentation system or reorganize folders.
- **Save or resume:** read [checkpoint guidance](references/checkpoints.md). Verify the task's current state and resume authorized work; read-only resumption inspection does not require writing a checkpoint.
- **Audit or plan:** read [reorganization guidance](references/reorganization.md) and inspect the agreed documentation scope without mutations. An explicit request to save the plan authorizes writing that plan.
- **Restructure:** read [reorganization guidance](references/reorganization.md), preserve a recoverable backup before bulk changes, perform the authorized moves/edits, and validate affected links and authority.

Existing authorization carries forward. Ask only for a missing decision or destructive action not covered by it, after completing safe independent work. Preserve unrelated changes. Do not load both references unless both workflows are needed.

## Maintain by Events, Not Calendar Ritual

When documentation maintenance is in the authorized scope, update the relevant authority on meaningful events:

- after completing a material change, update current state and append project history;
- when adding intended future work, update the roadmap;
- when discovering a deferred problem, update technical debt;
- when a test becomes executable, place it in the appropriate pending area;
- after testing, move the completed file into acceptance records with evidence;
- before executing an authorized risky reorganization or release, create and verify the required backup; read-only preflight checks existing backup evidence without creating one;
- when launching or entering a genuinely new lifecycle, design the next lifecycle explicitly.

Do not split records by month merely to satisfy a schedule unless the project's volume or compliance needs justify it.

## Deliver the Result

For audits and restructuring, report the applicable items below. For memory/checkpoint work, report the updated or recovered task, file, verification, and next action only:

1. what the project now treats as authoritative;
2. what was moved, merged, archived, or deliberately left separate;
3. what remains pending and who or what owns each test;
4. how backup, links, duplicates, secrets, and repository scope were verified;
5. which event-driven rules maintain the system going forward.

Mention unresolved ambiguity explicitly. Never hide uncertainty by creating another document that competes with the existing authorities.

For project pickup documents only, consult [pickup conventions](references/pickup.md). Existing project mappings take priority over the example layout.

