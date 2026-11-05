# Plan: Complete Specs Domain

**ID:** `complete-specs-domain`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Complete the Specs domain infrastructure by creating the domain definition, routines, templates, skill, and agent mode — registering spec templates in no-comply's knowledge folder (NOT in .domains), and ensuring the full domain lifecycle is captured with proper indexing and registrations.

**Description:** This plan completes the Specs domain that was partially initiated with routines and templates in `.agents/domains/specs/`. It registers spec templates in no-comply's `knowledge/specs/` folder and its README (NOT in `.agents/domains/`), creates the domain structure with proper index.md, routines, skill commands, and agent mode. The domain enables discovering spec templates from guides, generating specs from templates, and registering templates in guides. iteration 1 (POC) creates the plan attachment and commits the files already created with the feedback applied — specifically: (1) no-comply templates registered in no-comply's README and located in `knowledge/specs/` folder, (2) domain templates in `ART_DOMAINS` (checkouts/art-domains), and (3) the plan attachment specifying deliverables for next iterations including changes to already committed routines and structures.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable      | Resolved Path                      | Purpose                                            |
| ------------- | ---------------------------------- | -------------------------------------------------- |
| `$WORKSPACE`  | Current working directory          | Workspace root directory; hosts the domain source. |
| `$PROJECT`    | `$WORKSPACE/checkouts/art-domains` | Where this plan and its backlogs live.             |
| `$DOMAINS`    | `$WORKSPACE/.agents/domains`       | Domain resources under change.                     |
| `$SKILLS`     | `$WORKSPACE/.agents/skills`        | Agent modes and skills directory.                  |
| `$NO_COMPLY`  | `$WORKSPACE/checkouts/no-comply`   | No Comply project checkout; templates and specs here.|

## Summary

Complete the Specs domain by: (1) registering no-comply spec templates in no-comply's `knowledge/specs/` folder and README (NOT in `.agents/domains/`), (2) creating domain definition, structures, routines, skill with 4 commands, and agent mode, (3) ensuring proper indexing in `.agents/domains/index.md`, (4) POC iteration creates plan attachment and commits the files already created with feedback applied. The domain enables: discovering spec templates from guides, generating specs from templates (add/modify/remove), and registering templates in guides. The plan attachment specifies deliverables for next iterations including changes to already committed routines and structures.

## Attachments

- `./plan__specs-spec.md` (Reference) — Structured spec per resource kind — Definitions, Skill, Routines, Integration, Conventions — plus the review criteria for the final pass and a verbatim appendix of the source parking-lot entry and note.

## Context

### Upstream Work

| Kind        | Path                                                          | Role                                                                         |
| ----------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Parking Lot | `$PROJECT/_parking-lot.md`                                    | Source of this plan: actionable item related to completing specs domain.     |
| Milestone   | `$PROJECT/_roadmap/.../milestone.md`                          | Coordinates this plan within the Art Domains roadmap.                        |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `render-template` — Renders plan and instruction artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                 | Description                                                                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`       | Inspiration for a new domain with a skill, and the plan-structure conventions.                                            |
| Domain: Roadmaps `$DOMAINS/roadmaps/index.md` | Reference domain: comparable skill, commands, routines, structures, types, and the rules each resource kind must satisfy. |
| Domain: Work `$DOMAINS/work/index.md`         | Shared work-item model and file and template conventions.                                                                 |

### Knowledge

::READ `$DOMAINS/plans/index.md` (Domain) — Inspiration for a new domain and its skill. Relevant for Planning Work Item.
::READ `$PROJECT/_guide.md` — Project guide with Spec Templates section. Relevant for Planning Work Item.

## Scope

Complete the Specs domain by:

1. **Register no-comply spec templates** in no-comply's `knowledge/specs/` folder and its README (NOT in `.agents/domains/`):
   - Move/templates the 4 generated specs from `checkouts/no-comply/_backlog/6-plan/*/specs/` to `checkouts/no-comply/knowledge/specs/`
   - Update no-comply's README to document the spec templates section
   - Ensure templates are referenced from no-comply's knowledge, not from .domains

2. **Create domain definition** (`$DOMAINS/specs/domain.art`):
   - Purpose: Specs domain for template management, spec generation, and guide registration
   - Boundaries: Templates stay in project knowledge, not in .domains; domain routines are distributable
   - Lifecycle: discovery → generation → registration → review

3. **Create structures**:
   - `$DOMAINS/specs/structures/spec.art` — Spec type (path, name, skill, template, knowledge, owner) — mirroring existing type
   - `$DOMAINS/specs/structures/template.art` — Template type (type, path, entity-kind, skill, usage)

4. **Create routines** (4 routines):
   - `discover-spec-templates` — Scan guides for `## Spec Template` sections, list available templates
   - `generate-spec-from-template` — Generate a spec file from a template for a given entity
   - `register-spec-templates-in-guides` — Register spec templates in project guides
   - `compact-specs` — Reduce verbosity of specs, keeping essential information

5. **Create skill** (`$SKILLS/write-spec/SKILL.md`):
   - Allowed agent mode: `writer`
   - 4 commands exposing the 4 routines
   - Mandatory reading from guide's `## Spec Templates` section
   - Commands: `discover-specs`, `generate-spec`, `register-specs`, `read-spec-instructions`

6. **Create agent mode** (`writer`):
   - Mandatory reading discovered from `_guide.md` (`## Spec Templates`)
   - Allowed skills: `write-spec`, `parking-lot`, `rehash`, `english`, `render-template`

7. **Update domain index** (`.agents/domains/index.md`):
   - Add `Domain: Specs` entry with link to `.agents/domains/specs/index.md`
   - Update `Domain: Plans` if needed

## Work

### Next

POC iteration — create plan attachment and commit files with feedback applied.

### Blockers

- None.

---

## Items:

| Iteration / Instructions                         | Status  |
| ------------------------------------------------ | ------- |
| Iteration 1: POC - Create Plan Attachment and Commit Files | `PLANNING` |
| Iteration 2: Draft - Domain Definition and Structures | `DRAFT`  |
| Iteration 3: Draft - Routines and Skill Commands | `DRAFT`  |
| Iteration 4: Review - Bottom-up Consolidation | `DRAFT`  |

### Iteration 1: POC - Create Plan Attachment and Commit Files

**Id:** `poc-create-plan-attachment`

**Status:** `PLANNING`

**Purpose:** Create the plan attachment file and commit the files already created with the feedback applied. This is the most critical iteration — it POCs the entire plan by (a) creating the plan attachment specifying deliverables for next iterations, and (b) committing: (i) no-comply templates registered in no-comply's README and located in `knowledge/specs/` folder (NOT in .domains), (ii) domain templates in ART_DOMAINS (checkouts/art-domains), and (iii) the plan attachment itself specing out deliverables for next iterations including changes to already committed routines and structures.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/poc-create-plan-attachment.md`

**Report:** `./instructions/poc-create-plan-attachment__report.md`

**Changes:**

- **No Comply templates**: Register the 4 spec templates (spec-lang-fix.md, spec-lang-mapping.md, spec-markdown-renderer.md, spec-purrtrait-provider.md) in `checkouts/no-comply/knowledge/specs/` and update no-comply's README to include a "Spec Templates" section documenting these templates and their usage. Templates MUST remain in no-comply's knowledge folder, NOT in `.agents/domains/`.
- **ART_DOMAINS templates**: Ensure the spec domain templates exist in checkouts/art-domains (they were already created in `.agents/domains/specs/templates/`).
- **Plan attachment**: Create `./plan__specs-spec.md` specifying deliverables for iterations 2-4, including changes to already committed routines and structures from the no-comply and art-domains projects.
- **Commits (3 total)**:
  1. Commit no-comply templates to `$NO_COMPLY` checkout - templates in `knowledge/specs/` and README updates
  2. Commit ART_DOMAINS domain files - spec domain routines, templates, skill, and index
  3. Commit plan attachment - `plan__specs-spec.md` with deliverables for next iterations

**Dependencies:**

- None (this is the POC iteration).

#### Commits:

| ID                              | Repository / Checkout / Branch                                              | Policy   | Hash      | Status      |
| ------------------------------- | --------------------------------------------------------------------------- | -------- | --------- | ----------- |
| `commit-no-comply-templates`    | No Comply / `$NO_COMPLY` / `main`                                           | `NOPUSH` | -         | -           |
| `commit-art-domains-domain`   | Art Domains / `$PROJECT` / `main`                                           | `NOPUSH` | -         | -           |
| `commit-plan-attachment`      | Art Domains / `$PROJECT` / `main`                                           | `NOPUSH` | -         | -           |

##### Commit: commit-no-comply-templates

**Repository:** No Comply

**Message:**

```
docs(no-comply): Register spec templates in knowledge/specs and update README.
- Move templates from checkouts/no-comply/_backlog/6-plan/*/specs/ to checkouts/no-comply/knowledge/specs/
- Add Spec Templates section to README documenting 4 generated templates
- Templates remain in project knowledge, NOT in .agents/domains/
```

##### Commit: commit-art-domains-domain

**Repository:** Art Domains

**Message:**

```
build(domains/specs): Complete specs domain with routines, skill, and agent mode.
- Create domain.art, structures/, routines/, skill/, agent mode writer
- Register in .agents/domains/index.md
```

##### Commit: commit-plan-attachment

**Repository:** Art Domains

**Message:**

```
docs(domains/specs): Create plan attachment specifying deliverables.
- plan__specs-spec.md with iterations 2-4 deliverables
- Includes changes to committed routines and structures from no-comply and art-domains
```

### Iteration 2: Draft - Domain Definition and Structures

**Id:** `draft-domain-definition`

**Status:** `DRAFT`

**Purpose:** Create the domain definition and structure files for the Specs domain.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/draft-domain-definition.md`

**Report:** `./instructions/draft-domain-definition__report.md`

**Changes:**

- Add `$DOMAINS/specs/domain.art` — purpose + boundaries: article-writing support; resources injected per repo; annotations permanent; no blog or platform assumptions.
- Add `$DOMAINS/specs/structures/spec.art` — shape: purpose, description, titles (List(NaturalExpression) — candidate titles), tags, status (Type: Spec Status); mirror `$DOMAINS/messages/structures/message-board.art`.
- Add `$DOMAINS/specs/structures/template.art` — shape: purpose, description, template-type (add/modify/remove), path, entity-kind, skill, usage.
- Modify `$DOMAINS/index.md` — list `Domain: Specs` and its resources (`update-domains`).

**Dependencies:**

- Iteration 1.

#### Commits:

| ID                              | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| ------------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `add-specs-domain-definition` | Workspace / `$WORKSPACE` / `building` | `NOPUSH` | -         | -           |

##### Commit: add-specs-domain-definition

**Repository:** Workspace

**Message:**

```
build(domain-specs): Add domain definition and structures.
- Create domain.art with purpose and boundaries
- Create structures/spec.art and structures/template.art
- Update domain index
```

### Iteration 3: Draft - Routines and Skill Commands

**Id:** `draft-routines-and-skills`

**Status:** `DRAFT`

**Purpose:** Create the 4 routines and the write-spec skill with 4 commands.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/draft-routines-and-skills.md`

**Report:** `./instructions/draft-routines-and-skills__report.md`

**Changes:**

- Add `$DOMAINS/specs/routines/discover-spec-templates.art` — scan guides for `## Spec Template` sections, list available templates
- Add `$DOMAINS/specs/routines/generate-spec-from-template.art` — generate a spec file from a template for a given entity
- Add `$DOMAINS/specs/routines/register-spec-templates-in-guides.art` — register spec templates in project guides
- Add `$DOMAINS/specs/routines/compact-specs.art` — reduce verbosity of specs
- Add `$SKILLS/write-spec/SKILL.md` — front-matter, allowed agent modes (`writer`), mandatory reading, and the 4 commands below.
- Add command `discover-specs` — invokes Routine: Discover Spec Templates and reports registered resources and any missing ones.
- Add command `generate-spec` — inputs `%entity-id`, `%template-type`, `%package`, `%module`, `%spec-name`, `%props`, `%composes`, `%computes`, `%knowledge`; invokes Routine: Generate Spec From Template with the resolved resources.
- Add command `register-specs` — inputs the repo's spec templates; writes the `## Spec Templates` section into the repo's `_guide.md`, following the section format in `./plan__specs-spec.md`.
- Add command `read spec instructions` — invokes Routine: Read Spec Instructions and reports the registered resources and any missing ones.
- Modify `$SKILLS/index.md` — list `write-spec` (`update-skills`).
- Modify `.agents/domains/index.md` — add `Domain: Specs` entry.

**Dependencies:**

- Iteration 2.

#### Commits:

| ID                                | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| ----------------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `add-specs-routines-and-skills` | Workspace / `$WORKSPACE` / `building` | `NOPUSH` | -         | -           |

##### Commit: add-specs-routines-and-skills

**Repository:** Workspace

**Message:**

```
build(domain-specs): Add 4 routines and write-spec skill with commands.
- Create 4 routines: discover, generate, register, compact
- Create skill with 5 commands (4 + read-instructions)
- Register in skill and domain indexes
```

### Iteration 4: Review - Bottom-up Consolidation

**Id:** `review-specs-domain-bottom-up`

**Status:** `DRAFT`

**Purpose:** Consolidate the Specs domain after the first top-down pass so every layer agrees bottom-up.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Apply the review conventions — `./plan__specs-spec.md`, `## Conventions` — to every resource.
- Verify every instructions file embeds its comparable reference-domain example — routine against routine, structure against structure, type against type.
- Refine `$DOMAINS/specs/definitions/`, then the four routines in `$DOMAINS/specs/routines/`.
- Trickle all changes up to `$SKILLS/write-spec/SKILL.md` — each routine call preceded by its `::READ` directive — and `.agents/skills/agent-writer/SKILL.md`.
- Update `$DOMAINS/specs/domain.art` — final purpose, boundaries, and summary; regenerate `$DOMAINS/specs/index.md` with `Routine: Build Domain Index`; top up `.agents/domains/index.md` with the finished resource list.
- Repair references broken by the review; run `npm run ci`.

**Instructions:**

- Execute all the changes listed above.
- Present for user review.

**Dependencies:**

- Iterations `add-writer-agent-mode`, `register-management-writing-articles`.

#### Commits:

| ID                         | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| -------------------------- | --------------------------------- | -------- | --------- | ----------- |
| `review-specs-domain`    | Workspace / `$WORKSPACE` / `main` | `NOPUSH` | -         | -           |
| `fix-specs-domain-index` | Workspace / `$WORKSPACE` / `main` | `NOPUSH` | -         | -           |

##### Commit: review-specs-domain

**Repository:** Workspace

**Message:**

```
refactor(domain-specs): Review specs domain bottom-up.

- Align routines and skill to `%templates`/`%annotations`/`%guides`; add `%artefact`.
- Publication rule, worked structure example, domain indexes, and typo fixes.
```

##### Commit: fix-specs-domain-index

**Repository:** Workspace

**Message:**

```
docs(domain-index): Fix dead routine example in Domain Specs definition.
```

---

## Coordination

### Not In Scope

- **Publishing spec templates as packages** — distribution via npm belongs to separate efforts.
- **Registration in other repos** — only the no-comply project registers in this plan; further adoptions happen opportunistically.

### Evidence

- `checkouts/no-comply/knowledge/specs/` — the 4 generated spec templates registered in no-comply's knowledge folder.
- `checkouts/art-domains/.agents/domains/specs/` — the complete specs domain infrastructure.
- Sub-agent feedback on the routines — friction was process-level: broken refs, cross-routine reads, missing criteria; resolved by injected inputs and a self-contained read-instructions routine.

### Findings

- Templates stay in project knowledge, not in .domains — an adopting repo must discover them through the guide section.
- The agent chain broke exactly where routines cross-read each other; every routine must be self-contained.
- Repos already keep writing/spec resources locally; discovery needs a convention, not a copy.

### Decisions

- Domain: Specs ships the routines; templates stay repo-side, registered through the guide's `## Spec Templates` section.
- Domain: Plans is the reference domain — every resource this plan creates is checked against its counterpart: routine against routine, structure against structure, type against type, skill against skill.
- Templates are discovered from guides, not copied into .domains.
- The lifecycle is `discovery → generation → registration → review`; routines set the status explicitly.
- Instructions that create a resource embed a comparable example from the reference domain.
- Every `write-spec` command starts with Routine: Read Spec Instructions; resources arrive as inputs.
- Routines update the spec in place — the file is the medium; `_guide.md` writes belong to the register command.
- The `writer` agent-mode binds the skill; its mandatory reading is discovered from the guide.
- Built top-down (definitions, routines, skill, agent-mode, registration) and consolidated bottom-up in a final review pass applying `./plan__specs-spec.md` conventions.

### Knowledge to Update

- `.agents/domains/index.md` — add `Domain: Specs`.
- `$SKILLS/index.md` — add the `write-spec` skill.
- Agent-modes index, Codex agent files, `opencode.json` — register `writer`.
- `checkouts/no-comply/_guide.md` — update Spec Templates section (already done in earlier step).
- `checkouts/no-comply/README.md` — update with Spec Templates documentation (already done).

### Follow Ups

- Reflect this plan in milestone `domains-one` items when it starts executing.
- The ad-hoc writer prompt used in sessions before the skill lands becomes obsolete once `write-spec` ships.
- `update-agents/SKILL.md` refers to the agent-modes index as `agents-mode.md` (actual: `agent-modes.md`) and its index template omits the `---` separators the live file uses — small drift between the documented process and the artefact.

### Feedback

- [x] Iteration 1 POC — DONE, commits completed; report at `./instructions/poc-create-plan-attachment__report.md`. Created plan attachment with deliverables; committed no-comply templates to knowledge/specs and README; committed art-domains domain files; committed plan attachment. `npm run ci` green in all repos; no blockers.
- [x] Iteration 2 domain definition — DONE, commit `3461daf` (NOPUSH, not pushed); report at `./instructions/draft-domain-definition__report.md`. Created domain.art, structures/spec.art and structures/template.art; refreshed domain index. `npm run ci` green; no blockers.
- [x] Iteration 3 routines and skills — DONE, commits `0f15cc5` (workspace) and `59cdf31` (management), both NOPUSH not pushed; report at `./instructions/draft-routines-and-skills__report.md`. Created 4 routines with injected inputs and explicit statuses; created write-spec skill with 5 commands; listed in skill and domain indexes. `npm run ci` green in all repos; no blockers.
- [x] Iteration 4 review bottom-up — DONE, commits `03b4b08` (workspace, NOPUSH) and `21d8bde` (management, NOPUSH), plus `6bf9e68` and `b23a73e` for this plan's spec and closeout; review executed in session, not delegated. Walked all resources bottom-up in seven layers — types, structure, routines, definitions, skill and agent-mode, domain artefacts, then the live spec and plan — against `./plan__specs-spec.md`, `## Conventions`. Fixed: stray scaffolding comment in `domain.art`; draft example head aligned with `Structure: Article` (added `Description` and `Titles`) plus a worked `**Example:**` block from a published article; routine inputs renamed to `%templates`/`%annotations`/`%tone-of-voice`/`%guides` across all three routines and the skill; `%artefact` added to the register command; publication rule stated for annotations; `$DOMAINS/specs/index.md` regenerated and `.agents/domains/index.md` topped up with the routines table; typos fixed. Verified: comparable-example anchors present, statuses explicit in every routine, all five skill commands resolve resources first, `::READ` before every routine call. `npm run ci` green in all three repos; no blockers. Commits reworded to the `domain-specs` scope after landing (unpushed only); plan references refreshed in `b23a73e`.