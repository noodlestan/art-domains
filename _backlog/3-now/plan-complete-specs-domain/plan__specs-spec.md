# Spec: Specs Domain

**Purpose:** Give agents reusable, repo-agnostic spec generation — a `Spec` structure with explicit provenance, a project-owned `Spec Template` structure, a domain meta-template to author new templates, and routines to discover, generate, register, read and compact specs.

**Description:** Complete `Domain: Specs` in `$DOMAINS/specs/` with definitions, two structures, one meta-template, six routines, and the `write-spec` skill. Each consuming project owns its spec templates in its own knowledge resources and registers them in one `### Spec Template: {name}` section per template. The domain ships no project templates.

**Boundaries:** no component or entity assumptions — templates serve any kind of work; routines take data in and return data out; only the skill command writes files; project templates are registered, never copied into the domain.

## Path Variables

| Variable     | Resolved Path                      | Purpose                                           |
| ------------ | ---------------------------------- | ------------------------------------------------- |
| `$WORKSPACE` | Current working directory          | Workspace root; hosts the domain source.          |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`       | Domain resources under change.                    |
| `$SKILLS`    | `$WORKSPACE/.agents/skills`        | Skills and agent modes.                           |
| `$PROJECT`   | `$WORKSPACE/checkouts/art-domains` | Where this plan and its backlog live.             |
| `$NO_COMPLY` | `$WORKSPACE/checkouts/no-comply`   | First project to own and register spec templates. |

## Context

**Use Case:** As a user I want agents to generate specs for a piece of work using the spec templates that my project defines, with the fields and knowledge each template prescribes — not a generic shape imposed by the domain.

**Examples:**

- Project-owned templates in action: `$NO_COMPLY/knowledge/specs/` — the first two of many templates.
- Registered template registry: `$NO_COMPLY/_guide.md` `## Spec Templates`.
- Generated specs attached to work items: `$NO_COMPLY/_backlog/6-plan/*/specs/`.

## Definitions

### Definition: Spec

A structured attachment to a work item modelled by `Structure: Spec` — `path`, `name`, `skill`, `template`, `knowledge`, `owner` — capturing the spec file and its production context.

### Definition: Spec Template

A project-owned template modelled by `Structure: Spec Template` — `name`, `path`, `type`, `entity-kinds`, `fields`, `knowledge`, `usage` — that shapes specs for one family of situations and work. Only the project that owns the work can own its templates.

### Definition: Spec Template Source

The domain-owned meta-template at `$DOMAINS/specs/templates/spec-template.tart`, used by **Routine: Generate Spec Template** to produce a project's spec templates. It is a template for templates, not a project spec template.

### Definition: Spec Data

The scope data a spec template's fields need: identity, package, module, props, composition, computation, decisions, and other facts gathered before drafting.

### Definition: Spec Template Registry

The `## Spec Templates` section of a project knowledge resource, carrying one `### Spec Template: {name}` section per project-owned template.

## Structures

### Structure: Spec

- **Status:** `WIP`
- **Shape:** `path`, `name`, `skill` (Type: Skill Context), `template`, `knowledge` (List(Type: Knowledge Context)), `owner`
- **Promotion:** promoted from `Type: Spec (Abstract)` to a concrete structure.
- **Mirror:** `Structure: Message Board` in Domain: Messages — compare structure against structure.

### Structure: Spec Template

- **Status:** `WIP`
- **Shape:** `name`, `path`, `type`, `entity-kinds`, `fields`, `knowledge` (List(Type: Knowledge Context)), `usage`
- **Rule:** every template must declare `fields` and `knowledge`; discovery rejects incomplete declarations.
- **Mirror:** `Structure: Message Board` in Domain: Messages — compare structure against structure.

## Template: Spec Template Source

`$DOMAINS/specs/templates/spec-template.tart` renders a project-owned spec template:

- H1 template name and a one-line description.
- `## Metadata` with `template`, `type`, `entity-kinds`, `fields`, `knowledge`.
- One `## {field}` section per declared field, carrying the field's guidance.
- A final `## Knowledge` section listing every resource the template transfers.
- `::TEMPLATE` directives instruct the rendering agent; they are not copied into the generated template.

## Skill: Write Spec

`write-spec`, allowed to the same agent modes as `write-plan`: `architect`, `delegator`, `pair-driver`, `planner`.

Every command starts with **Routine: Read Spec Instructions** against the current repo's guide and passes the resolved templates into the routine it drives. Commands own session-chat responses and every file write; routines only transform data.

### Command: Read Spec Instructions

- inputs: `%repo-guide` — defaults to the `_guide.md` of the current checkout
- invokes **Routine: Read Spec Instructions**; reports `%spec-templates` and `%missing`

### Command: Discover Specs

- inputs: `%base-path` — defaults to the `_guide.md` of the current checkout
- invokes **Routine: Discover Spec Templates**; presents name, type, path, entity kinds, fields and knowledge per template

### Command: Generate Spec

- inputs: `%spec-template` (structure or registered name), `%spec-data`, `%location`, `%mode`
- resolves a named template through **Command: Read Spec Instructions**
- invokes **Routine: Generate Spec From Template** with `%spec-template` and `%spec-data`; writes `%spec-content` to `%location`

### Command: Generate Spec Template

- inputs: `%spec-template-data`, `%spec-template-source` (defaults to the domain meta-template), `%location`, `%mode`
- invokes **Routine: Generate Spec Template**; writes the project template and suggests **Command: Register Specs**

### Command: Register Specs

- inputs: `%template-list` (derived by **Command: Discover Specs** when omitted), `%resource-path` (defaults to the current `_guide.md`)
- invokes **Routine: Register Spec Templates**; writes one `### Spec Template: {name}` section per template

### Command: Compact Specs

- inputs: `%spec`, `%template` (defaults to the template recorded in the spec's metadata), `%mode`
- invokes **Routine: Compact Specs**; keeps API contracts, decisions and knowledge references

## Routines

### Routine: Discover Spec Templates

- inputs: `%base-path`
- output: `%template-list` — `name`, `type`, `path`, `entity-kinds`, `fields`, `knowledge`
- scans the `## Spec Templates` section, parses one `### Spec Template: {name}` section per template, validates that the template exists and declares fields and knowledge, and prescribes `Structure: Spec` as the concrete output shape.

### Routine: Generate Spec From Template

- inputs: `%spec-template` (Structure: Spec Template), `%spec-data`
- output: `%spec-content`
- maps `%spec-data` onto the template's `fields`; asks one direct question for every missing, ambiguous or contradictory field; reads the template's `knowledge`; drafts the spec head aligned to `Structure: Spec`; returns content only — the skill writes the file.

### Routine: Generate Spec Template

- inputs: `%spec-template-source` (defaults to the domain meta-template), `%spec-template-data`
- output: `%spec-template-content`
- renders a project-owned template declaring `name`, `type`, `entity-kinds`, `fields`, `knowledge` and `usage`; asks for missing values; returns content only.

### Routine: Register Spec Templates

- inputs: `%template-list`, `%resource-path`
- outputs: `%resource-path`, `%template-list`
- replaces the `## Spec Templates` subsections with one `### Spec Template: {name}` section per template, in the Section Format below.

### Routine: Read Spec Instructions

- inputs: `%repo-guide`
- outputs: `%spec-templates`, `%missing`
- locates the `## Spec Templates` section; parses every `### Spec Template: {name}` section; resolves paths relative to the resource; reports absent sections, unresolved paths and incomplete declarations in `%missing` instead of assuming them.

### Routine: Compact Specs

- inputs: `%spec`, `%template`
- output: `%spec-content`
- keeps each template field's API contract and decisions; removes repetition and restated context; preserves every knowledge reference and follow-up.
- **Status note:** the routine is useful and stays in the domain, but it predates the most recent routine format and needs updating to it before delegation. It is exposed as **Command: Compact Specs** in the `write-spec` skill.

## Registration Format

One section per spec template. The `## Spec Templates` section carries a short preamble and one `### Spec Template: {name}` section per project-owned template, with `Path`, `Type`, `Entity Kinds`, `Fields`, `Knowledge` and `Usage`.

```md
## Spec Templates

Spec templates available in this repo, one section per template.
Resolved by Routine: Read Spec Instructions for every `write-spec` command.

### Spec Template: No Comply New Entity Spec

- **Path:** `./knowledge/specs/no-comply-new-entity-spec-template.md`
- **Type:** `add`
- **Entity Kinds:** component, mixin, provider, service
- **Fields:** why, example-usage, identity, responsibility, accessibility, composes, accepts-props, computes, styles, exposes-api, component, props, parts, renders
- **Knowledge:** `./reference/conventions/components.md` (Identity, Responsibility, Component, Props, Parts, Renders); `./reference/conventions/composition.md` (Composes, Accepts Props, Computes, Exposes API); `./reference/patterns/components.md` (Component, Parts, Renders); `./reference/glossary.md` (Identity)
- **Usage:** New entity with no existing counterpart.

### Spec Template: No Comply Modify Entity Spec

- **Path:** `./knowledge/specs/no-comply-mod-entity-spec-template.md`
- **Type:** `modify`
- **Entity Kinds:** component, mixin, provider, service, removal, refactor
- **Fields:** why, example-usage, identity, responsibility, impact, changes, accessibility, responsibilities, changes-to-props, changes-to-computations, changes-to-composition, changes-to-styles, changes-to-api, other-changes
- **Knowledge:** `./reference/conventions/components.md` (Identity, Responsibility, Impact, Component); `./reference/conventions/composition.md` (Changes to Composition, Changes to Computations, Changes to API); `./reference/patterns/components.md` (Changes to Props, Changes to Styles)
- **Usage:** Modification, removal or refactor of an existing entity.
```

## Integration

### Integration: No Comply Rollout

`$NO_COMPLY` is the first project to own spec templates:

- `$NO_COMPLY/knowledge/specs/no-comply-new-entity-spec-template.md` — `add` template.
- `$NO_COMPLY/knowledge/specs/no-comply-mod-entity-spec-template.md` — `modify` template.
- `$NO_COMPLY/_guide.md` `## Spec Templates` — one section per template, in the format above.
- `$NO_COMPLY/_backlog/6-plan/*/specs/*.md` — the four example specs point `Metadata: template:` at `./knowledge/specs/`.

Only `_guide.md` is updated; `README.md` stays untouched.

### Integration: Agent Modes

`write-spec` is required by `architect` and `planner`, and allowed by `delegator` and `pair-driver` — the same modes that carry `write-plan`. No new agent mode is created.

## Reference Domain

### Reference: Plans

Domain: Plans is the reference domain — every resource kind here has a counterpart whose requirements and rules apply:

| This plan                      | Counterpart in Domain: Plans |
| ------------------------------ | ---------------------------- |
| Skill: Write Spec              | Skill: Write Plan            |
| Commands (one per routine)     | Commands (one per routine)   |
| Routines                       | Routines                     |
| Structure: Spec                | Structure: Plan              |
| Structure: Spec Template       | Structure: Iteration         |
| Template: Spec Template Source | Template: Plan               |

Domain: Messages remains the secondary reference for skill and command shape. Instructions that create a resource embed the matching example from its counterpart — routine against routine, structure against structure, skill against skill.

## Conventions

Review criteria applied bottom-up to every resource:

- every `::READ` directive references all resources used in the file
- every routine declares clear inputs and outputs and returns something
- routines carry no repo paths — resources arrive as inputs
- every skill command invokes **Routine: Read Spec Instructions** before any other routine
- every registration uses one `### Spec Template: {name}` section per template, with `Path`, `Type`, `Entity Kinds`, `Fields`, `Knowledge`, `Usage`
- every template declares `fields` and `knowledge`
- no project templates live in `$DOMAINS/specs/`; only the meta-template does
- generated specs align with `Structure: Spec` and carry the template path in `## Metadata`
- no README changes in consuming projects
- trickle all changes up to skill command invocation and both domain indexes
- run `npm run ci` before commit

## Appendix: Feedback Applied

The first POC ignored inline `<!-- FEEDBACK -->` comments. This spec records the corrected intent:

- promote the abstract `Type: Spec` to `Structure: Spec` — not abstract
- add `Structure: Spec Template` with `fields` and `knowledge`
- make the domain template a meta-template that generates project templates
- project templates live in the project's knowledge resources, one registry section each
- generate routines take `%spec-template` and `%spec-data`, never entity-specific inputs
- keep `compact-specs`, note it needs updating to the current routine format, and expose it in the skill
- one skill `write-spec` bound to the same agent modes as `write-plan`
- commit scope `domain-specs`, branch `main`
