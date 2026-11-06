# Plan: Complete Specs Domain

**ID:** `complete-specs-domain`

**Status:** `WORKING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Complete `Domain: Specs` so agents can generate specs from project-owned templates — with a `Spec` structure carrying provenance, a `Spec Template` structure declaring fields and knowledge, a domain meta-template for authoring project templates, six routines, and the `write-spec` skill bound to the same agent modes as `write-plan`.

**Description:** This plan corrects the POC that created partial Specs domain files and ignored the inline review feedback. It promotes the abstract `Type: Spec` to `Structure: Spec`, adds `Structure: Spec Template`, adds `Template: Spec Template Source`, creates six routines and the `write-spec` skill, registers the first project-owned templates in No Comply, and records the registration format: one `### Spec Template: {name}` section per template. Project templates live in each project's knowledge resources; the domain ships only the meta-template. No Comply's `README.md` is not changed — only `_guide.md`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                      | Purpose                                           |
| ------------ | ---------------------------------- | ------------------------------------------------- |
| `$WORKSPACE` | Current working directory          | Workspace root; hosts the domain source.          |
| `$PROJECT`   | `$WORKSPACE/checkouts/art-domains` | Where this plan and its backlog live.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`       | Domain resources under change.                    |
| `$SKILLS`    | `$WORKSPACE/.agents/skills`        | Skills and agent modes.                           |
| `$NO_COMPLY` | `$WORKSPACE/checkouts/no-comply`   | First project to own and register spec templates. |

## Summary

Complete the Specs domain in five iterations: (1) the original POC, kept for history; (2) domain definition, definitions, structures and meta-template; (3) six routines, the `write-spec` skill and agent-mode bindings; (4) No Comply template adoption and the plan attachment; (5) review, validation and commits. The lifecycle is `discover → generate → register → read → compact`, with project templates discovered from a knowledge resource and the skill owning every write.

## Attachments

- `./plan__specs-spec.md` (Reference) — Definitions, structures, meta-template, skill commands, routines, registration format, integration, review conventions, and the feedback appendix.

## Context

### Upstream Work

| Kind        | Path                                                          | Role                                                  |
| ----------- | ------------------------------------------------------------- | ----------------------------------------------------- |
| Parking Lot | `$PROJECT/_roadmap/_parking-lot.md`                           | Source: specs domain index and spec content rules.    |
| Milestone   | `$PROJECT/_roadmap/4-next/milestone-domains-one/milestone.md` | Coordinates this plan within the Art Domains roadmap. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `write-spec` — Writes specs and project-owned spec templates. Required for Planning Work Item.
- `render-template` — Renders plan and instruction artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                 | Description                                                                                     |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`       | Reference domain for the skill, commands, routines, structures, and plan-structure conventions. |
| Domain: Messages `$DOMAINS/messages/index.md` | Secondary reference for skill and command shape.                                                |
| Domain: Work `$DOMAINS/work/index.md`         | Shared work-item model, attachment conventions, and knowledge and skill context types.          |

### Knowledge

::READ `$DOMAINS/plans/index.md` (Domain) — Reference domain and its skill. Relevant for Planning Work Item.
::READ `$DOMAINS/specs/index.md` (Domain) — The domain being completed. Relevant for Planning Work Item.
::READ `$PROJECT/_guide.md` — Project guide. Relevant for Planning Work Item.
::READ `$NO_COMPLY/_guide.md` — Project guide carrying the `## Spec Templates` registry. Relevant for Planning Work Item.

## Scope

Complete the Specs domain by:

1. **Create the domain definition and definitions** (`$DOMAINS/specs/domain.art`, `$DOMAINS/specs/definitions/index.art`):
   - Purpose, description, and boundaries.
   - Definitions: Spec, Spec Template, Spec Template Source, Spec Data, Spec Template Registry.

2. **Create the structures**:
   - `$DOMAINS/specs/structures/spec.art` — `Structure: Spec` with `path`, `name`, `skill`, `template`, `knowledge`, `owner`; promoted from the abstract type.
   - `$DOMAINS/specs/structures/spec-template.art` — `Structure: Spec Template` with `name`, `path`, `type`, `entity-kinds`, `fields`, `knowledge`, `usage`.

3. **Create the meta-template**:
   - `$DOMAINS/specs/templates/spec-template.tart` — renders a project-owned spec template that declares its type, entity kinds, fields, knowledge and usage.

4. **Create six routines** (`$DOMAINS/specs/routines/`):
   - `discover-spec-templates` — scan a knowledge resource, validate the registered templates, return `%template-list`.
   - `generate-spec-from-template` — fill a spec from `%spec-template` and `%spec-data`.
   - `generate-spec-template` — render a project template from the domain meta-template.
   - `register-spec-templates` — write one `### Spec Template: {name}` section per template.
   - `read-spec-instructions` — resolve the repo's registered templates and report what is missing.
   - `compact-specs` — reduce spec verbosity; kept, with a note that it needs updating to the current routine format.

5. **Create the `write-spec` skill** (`$SKILLS/write-spec/SKILL.md`):
   - Allowed agent modes: `architect`, `delegator`, `pair-driver`, `planner` — the same modes as `write-plan`.
   - Six commands: `read spec instructions`, `discover specs`, `generate spec`, `generate spec template`, `register specs`, `compact specs`.

6. **Bind the skill** in `$SKILLS/index.md` and in the four agent modes — required by `architect` and `planner`, allowed by `delegator` and `pair-driver`. No new agent mode.

7. **Register project templates in No Comply**:
   - `$NO_COMPLY/knowledge/specs/` — two templates with `name`, `type`, `entity-kinds`, `fields`, `knowledge`, `usage`.
   - `$NO_COMPLY/_guide.md` — one `### Spec Template: {name}` section per template.
   - `$NO_COMPLY/_backlog/6-plan/*/specs/*.md` — point `Metadata: template:` at `./knowledge/specs/`.
   - Do not change `$NO_COMPLY/README.md`.

8. **Update the indexes**:
   - `.agents/domains/index.md` — register `Domain: Specs`.
   - `$DOMAINS/specs/index.md` — definitions, structures, templates, routines.

## Work

### Next

Iteration 5 — review, validate, and commit.

### Blockers

- None.

---

## Items:

| Iteration / Instructions                                      | Status      |
| ------------------------------------------------------------- | ----------- |
| Iteration 1: POC — Initial Domain Files                       | `DONE`      |
| Iteration 2: Domain Definition, Structures, and Meta-Template | `DELIVERED` |
| Iteration 3: Routines, Skill, and Agent Modes                 | `DELIVERED` |
| Iteration 4: Project Templates and Plan Attachment            | `DELIVERED` |
| Iteration 5: Review, Validate, and Commit                     | `PLANNING`  |

### Iteration 1: POC — Initial Domain Files

**Id:** `poc-initial-domain-files`

**Status:** `DONE`

**Purpose:** Land the first version of the domain, the first No Comply templates, and this plan, establishing the POC that the following iterations correct.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Created `.agents/domains/specs/` with an index, one abstract type, three routines, and two domain-side templates.
- Created and registered the first two No Comply spec templates in `$NO_COMPLY/knowledge/specs/` and `$NO_COMPLY/_guide.md`.
- Created this plan.

**Notes:**

- The POC ignored inline `<!-- FEEDBACK -->` comments and did not create `./plan__specs-spec.md`; both are corrected by iterations 2–4.
- No instruction or report files exist for this iteration.

**Dependencies:**

- None.

#### Commits:

| ID                        | Repository / Checkout / Branch    | Policy   | Hash | Status |
| ------------------------- | --------------------------------- | -------- | ---- | ------ |
| `poc-workspace-domain`    | Workspace / `$WORKSPACE` / `main` | `NOPUSH` | -    | `DONE` |
| `poc-no-comply-templates` | No Comply / `$NO_COMPLY` / `main` | `NOPUSH` | -    | `DONE` |
| `poc-plan`                | Art Domains / `$PROJECT` / `main` | `NOPUSH` | -    | `DONE` |

### Iteration 2: Domain Definition, Structures, and Meta-Template

**Id:** `domain-definition-and-structures`

**Status:** `DELIVERED`

**Purpose:** Define what the domain is, model its two structures, and add the meta-template that generates project-owned spec templates.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add `$DOMAINS/specs/domain.art` — purpose, description, boundaries, and resource listing.
- Add `$DOMAINS/specs/definitions/index.art` — Spec, Spec Template, Spec Template Source, Spec Data, Spec Template Registry.
- Add `$DOMAINS/specs/structures/spec.art` — `Structure: Spec` with `path`, `name`, `skill`, `template`, `knowledge`, `owner`.
- Add `$DOMAINS/specs/structures/spec-template.art` — `Structure: Spec Template` with `name`, `path`, `type`, `entity-kinds`, `fields`, `knowledge`, `usage`.
- Add `$DOMAINS/specs/templates/spec-template.tart` — the domain meta-template.
- Delete `$DOMAINS/specs/types/spec.art` and the domain-side project templates.
- Update `.agents/domains/index.md` — replace the malformed row with a valid `Domain: Specs` entry.

**Dependencies:**

- Iteration 1.

#### Commits:

| ID                         | Repository / Checkout / Branch    | Policy   | Hash | Status    |
| -------------------------- | --------------------------------- | -------- | ---- | --------- |
| `commit-domain-definition` | Workspace / `$WORKSPACE` / `main` | `NOPUSH` | -    | `PENDING` |

##### Commit: commit-domain-definition

**Repository:** Workspace

**Message:**

```
build(domain-specs): Add domain definition, structures, and meta-template.

- Create `domain.art` and its definitions.
- Promote `Type: Spec` to `Structure: Spec`; add `Structure: Spec Template`.
- Add `Template: Spec Template Source`; register the domain in the index.
```

### Iteration 3: Routines, Skill, and Agent Modes

**Id:** `routines-and-skill`

**Status:** `DELIVERED`

**Purpose:** Create the six routines and the `write-spec` skill, and bind the skill to the same agent modes as `write-plan`.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add `$DOMAINS/specs/routines/discover-spec-templates.art`.
- Add `$DOMAINS/specs/routines/generate-spec-from-template.art`.
- Add `$DOMAINS/specs/routines/generate-spec-template.art`.
- Add `$DOMAINS/specs/routines/register-spec-templates.art`.
- Add `$DOMAINS/specs/routines/read-spec-instructions.art`.
- Add `$DOMAINS/specs/routines/compact-specs.art` — with a note that it needs updating to the current routine format.
- Delete `$DOMAINS/specs/routines/register-spec-templates-in-guides.art`.
- Add `$SKILLS/write-spec/SKILL.md` — front-matter, allowed agent modes, mandatory reading, and six commands.
- Add `$SKILLS/write-spec` entry to `$SKILLS/index.md`.
- Add `write-spec` to `$SKILLS/agent-architect/SKILL.md` (required) and `$SKILLS/agent-planner/SKILL.md` (required); add it to `$SKILLS/agent-delegator/SKILL.md` and `$SKILLS/agent-pair-driver/SKILL.md` (allowed).
- Regenerate `$DOMAINS/specs/index.md` with definitions, structures, templates, and routines.

**Dependencies:**

- Iteration 2.

#### Commits:

| ID                          | Repository / Checkout / Branch    | Policy   | Hash | Status    |
| --------------------------- | --------------------------------- | -------- | ---- | --------- |
| `commit-routines-and-skill` | Workspace / `$WORKSPACE` / `main` | `NOPUSH` | -    | `PENDING` |

##### Commit: commit-routines-and-skill

**Repository:** Workspace

**Message:**

```
build(domain-specs): Add routines, `write-spec` skill, and agent bindings.

- Create six routines plus the project template meta-template.
- Add `write-spec` commands and bind the four agent modes.
- Regenerate the domain index.
```

### Iteration 4: Project Templates and Plan Attachment

**Id:** `project-templates-and-attachment`

**Status:** `DELIVERED`

**Purpose:** Make No Comply adopt the new template contract and record the corrected design in the plan attachment.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Modify `$NO_COMPLY/knowledge/specs/no-comply-new-entity-spec-template.md` — add template metadata, `fields`, `knowledge`, and the new template path.
- Modify `$NO_COMPLY/knowledge/specs/no-comply-mod-entity-spec-template.md` — fix the H1, add template metadata, `fields`, `knowledge`, and the new template path.
- Modify `$NO_COMPLY/_guide.md` — replace the template table with one `### Spec Template: {name}` section per template; fix the `_parking-lot.md` typo.
- Modify `$NO_COMPLY/_backlog/6-plan/demo-app-codeblock-lang-fix/specs/spec-lang-fix.md` — `MODIFY` title and template path.
- Modify `$NO_COMPLY/_backlog/6-plan/demo-app-codeblock-lang-mapping/specs/spec-lang-mapping.md` — `MODIFY` title and template path.
- Modify `$NO_COMPLY/_backlog/6-plan/demo-app-code-doc-description-markdown/specs/spec-markdown-renderer.md` — template path.
- Modify `$NO_COMPLY/_backlog/6-plan/demo-app-purrtrait-provider/specs/spec-purrtrait-provider.md` — template path.
- Add `./plan__specs-spec.md` — definitions, structures, meta-template, skill commands, routines, registration format, integration, conventions, and feedback appendix.
- Rewrite `./plan.md` — corrected scope, structures, routines, skill, agent modes, registration format, statuses, and commit blueprints.
- Do not change `$NO_COMPLY/README.md`.

**Dependencies:**

- Iteration 3.

#### Commits:

| ID                                | Repository / Checkout / Branch    | Policy   | Hash | Status    |
| --------------------------------- | --------------------------------- | -------- | ---- | --------- |
| `commit-no-comply-spec-templates` | No Comply / `$NO_COMPLY` / `main` | `NOPUSH` | -    | `PENDING` |
| `commit-plan-attachment`          | Art Domains / `$PROJECT` / `main` | `NOPUSH` | -    | `PENDING` |

##### Commit: commit-no-comply-spec-templates

**Repository:** No Comply

**Message:**

```
docs(no-comply): Align spec templates and guide to the specs domain contract.

- Add template metadata, fields, and knowledge to both templates.
- Register one `### Spec Template:` section per template in `_guide.md`.
- Point the four example specs at `./knowledge/specs/`.
```

##### Commit: commit-plan-attachment

**Repository:** Art Domains

**Message:**

```
plan(complete-specs-domain): Correct iterations and add the plan attachment.

- Add `./plan__specs-spec.md` with definitions, structures, and routines.
- Correct the structures, skill, agent modes, and registration format.
- Record truthful statuses and commit blueprints.
```

### Iteration 5: Review, Validate, and Commit

**Id:** `review-and-commit`

**Status:** `PLANNING`

**Purpose:** Validate the corrected domain against `./plan__specs-spec.md`, fix drift, and execute the commits in blueprint order.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Apply the `./plan__specs-spec.md` `## Conventions` to every resource.
- Verify every routine declares inputs and outputs and returns something.
- Verify every skill command invokes **Routine: Read Spec Instructions** first.
- Verify every registration uses one `### Spec Template: {name}` section per template.
- Verify no project templates remain under `$DOMAINS/specs/`.
- Run Prettier on changed markdown and `.art` files in `$WORKSPACE` and `$NO_COMPLY`.
- Run `npm run ci` from `$WORKSPACE` and `$NO_COMPLY`.
- Execute the commits in iterations 2–4 after user confirmation.

**Instructions:**

- Execute all the changes listed above.
- Present the review findings and the commit plan for user confirmation.

**Dependencies:**

- Iterations 2, 3, and 4.

#### Commits:

| ID                    | Repository / Checkout / Branch    | Policy   | Hash | Status    |
| --------------------- | --------------------------------- | -------- | ---- | --------- |
| `review-domain-specs` | Workspace / `$WORKSPACE` / `main` | `NOPUSH` | -    | `PENDING` |

##### Commit: review-domain-specs

**Repository:** Workspace

**Message:**

```
refactor(domain-specs): Review the specs domain bottom-up.

- Align routines, skill commands, structures, and indexes.
- Fix references, typos, and formatting.
```

---

## Coordination

### Not In Scope

- **Publishing spec templates as packages** — distribution via npm belongs to separate efforts.
- **Registration in other projects** — only No Comply registers in this plan; further adoptions repeat the register command.
- **No Comply `README.md`** — no change.

### Evidence

- `$DOMAINS/specs/` — definitions, two structures, one meta-template, six routines, and the domain index.
- `$SKILLS/write-spec/SKILL.md` — six commands bound to four agent modes.
- `$NO_COMPLY/knowledge/specs/` — two project-owned templates declaring fields and knowledge.
- `$NO_COMPLY/_guide.md` — one `### Spec Template: {name}` section per template.
- `$NO_COMPLY/_backlog/6-plan/*/specs/` — four example specs pointing at `./knowledge/specs/`.

### Findings

- The POC ignored the inline `<!-- FEEDBACK -->` comments; the domain shape, routine inputs, template location, and registration format all diverged.
- The plan was cloned from `plan-add-writing-domain`; its structures, inputs, agent mode, and review criteria carried writing-domain text.
- Spec templates are project-owned by nature — the domain can ship the meta-template and routines, but not the templates.
- `compact-specs` is useful but predates the current routine format; it needs a dedicated update pass.

### Decisions

- `Structure: Spec` is concrete, not abstract: `path`, `name`, `skill`, `template`, `knowledge`, `owner`.
- `Structure: Spec Template` is project-owned: `name`, `path`, `type`, `entity-kinds`, `fields`, `knowledge`, `usage`.
- The domain ships `Template: Spec Template Source` — a template for templates — not project templates.
- Registration is one `### Spec Template: {name}` section per template, with a refreshed example in **Routine: Register Spec Templates**.
- Generate routines take `%spec-template` and `%spec-data`; no entity-specific inputs.
- One skill, `write-spec`, bound to the same agent modes as `write-plan`; no new agent mode.
- `compact-specs` stays, is documented as needing an update, and is exposed as a skill command.
- No Comply changes only `_guide.md`; `README.md` stays untouched.
- Commit scopes follow the commit conventions: `domain-specs`, `no-comply`, `complete-specs-domain`; all repos on `main`.

### Knowledge to Update

- `.agents/domains/index.md` — `Domain: Specs` entry (done).
- `$SKILLS/index.md` — `write-spec` entry (done).
- `$SKILLS/agent-{architect,planner,delegator,pair-driver}/SKILL.md` — bind `write-spec` (done).
- `$NO_COMPLY/_guide.md` — `## Spec Templates` registry (done).
- `$NO_COMPLY/README.md` — not changed.

### Follow Ups

- Update `compact-specs` to the current routine format.
- Add spec content rules from the roadmap parking lot — no implementation details, no code snippets, no tables unless prescribed.
- Decide whether the Specs domain defines spec file conventions or keeps them generic via `Work Attachment`.
- `update-agents/SKILL.md` refers to the agent-modes index as `agents-mode.md` (actual: `agent-modes.md`) and its index template omits the `---` separators the live file uses.

### Feedback

- [x] Iteration 1 POC — `DONE`. The POC commit landed the initial No Comply guide and templates, the initial domain files, and this plan. It ignored the inline feedback and did not create the plan attachment. No instruction or report files exist. Superseded by iterations 2–4.
- [x] Iteration 2 domain definition and structures — `DELIVERED` in the working tree, uncommitted. No report file.
- [x] Iteration 3 routines and skill — `DELIVERED` in the working tree, uncommitted. No report file.
- [x] Iteration 4 project templates and plan attachment — `DELIVERED` in the working tree, uncommitted. No report file.
- [ ] Iteration 5 review and commit — `PLANNING`. Awaiting validation and user confirmation of the commit blueprints.
