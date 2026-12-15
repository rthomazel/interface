---
name: sdd-software-modelling
description: Use when requested to work with software models, create or update them, or when the user mentions software modelling.
---

# SDD: Spec-Driven Development Software Modelling

> This skill builds upon the SDD spec-driven development skill, it's a mandatory read if you haven't already.

A methodology that represents the implementation structure in Markdown files.
Software models enable reasoning about the program without excessive details.

#### Motivation

- Enrichment: Complement the spec with the implementation's design, providing documentation for maintenance and usage.
- Enhanced navigation: Agents and humans can navigate the software at a middle level quickly
- Code as byproduct: The source code becomes a representation of the model.
- Human review: Developers can review most changes in natural language, looking at code only when necessary.
- Flexibility: Specs, software models, and—when used—change records enable re-implementation in another stack.
- Utility: The software can be extended and redesigned with confidence.

#### Spec vs models

Information should not repeat between the two.
Specs should contain intention, decisions, motivations, use cases, behavior, constraints, concepts and knowledge.

- Software patterns
- System architecture
- Data storage
- Data flows

Models should contain implementation structure and details that are hard to read in code, see "What to model" below.

- Types and schemas that carry non-obvious semantics (SQL schema is written as SQL, see below)
- File names
- Function signatures
- Error handling flows
- API surface
- Classes
- Edge cases
- Implementation complexity

Avoid long comments in models, prose fits better in the spec.
Reserve comments on models for implementation notes, and non-obvious behavior.

### What to model

Model what is hard to read in code and skip the rest.
A model that restates its code costs review and upkeep and saves nothing.
It also drifts, and a wrong model is worse than none.

Model:

- Transactions, locking and ordering guarantees
- State machines and transitions
- Multi-step flows, especially with non-trivial error handling
- Concurrency, retries and idempotency
- Edge cases and invariants the code doesn't make obvious
- API surface and interfaces others depend on

Skip:

- Trivial functions: constructors, getters, thin wrappers, simple mapping
- Structs, types and enums whose fields read clearly in code
- Plain config, generated code, and files with nothing non-obvious in them

A file with nothing worth modelling gets no model.
A model may cover only the notable parts of its file; it does not need to enumerate everything.
Never duplicate what the code already states clearly, point at it instead.

### Models

Create or update models for a coherent change before code and after specs.
Models are the primary technical review artifact, not a supplement to task descriptions.
Discussion and investigation continue here to resolve software structure; return to
the specification when intent or scope needs clarification.

Models are delivered together with the spec and code by default, without an
approval gate. The operator reviews them on request, and for large work or new
features the SDD skill's "Pause before implementing" applies. Treat
operator-provided intent and implementation decisions as established input; bring
them up again only when confusing or conflicting with constraints. Present the
model delta rather than repeating unchanged design or creating redundant artifacts.
If the existing model already describes the intended behavior, an
implementation-only correction requires no fabricated model edit.
For generated code, configuration-only changes, or code outside the modeled scope, note the exception and skip.
SQL is an exception: do not model SQL migrations or other plain schema definitions.
Write the SQL directly and review it as code, with the rationale and non-obvious decisions in comments.
A model of declarative SQL would restate the DDL and drift from it. Modelling still applies to the code that uses the schema.
Do not wait for model approval before writing code, unless the operator asked for a review step
or the work is large or a new feature (see "Pause before implementing" in the SDD skill).
When the operator reviews a model, the approval comes from a human reviewer and may be recorded in the model metadata.

Models and code are committed together by default. Use separate commits or PRs when
the operator asks for a model review first, or when that better fits the project's workflow.
Either way, verify the final model against the implementation before handing
off for operator QA. Agent checks mean ready for QA, not QA complete.

```
src/
├── account/
│   ├── UserProfile.md
│   ├── UserProfile.ts
│   └── ...
│
└── billing/
    ├── BillingService.md
    ├── BillingService.ts
    └── ...
```

### SDD workflow, including requirements and modelling

Read `AGENTS.md` and relevant artifacts, then follow the default path:

```text
Spec → Models → Code → QA
  ↑       ↑       ↑     │
  └───────┴───────┴─────┘ feedback
```

Model changes are reviewed on request, independently of task boundaries. For larger work,
deliver in understandable increments, pausing before implementation as the SDD skill describes.
Plans and tasks are optional delivery coordination, not prerequisites or mandatory
review gates. Use the SDD skill's “Optional delivery coordination” section when
large work needs staging, work is deferred or batched, or the operator requests it.
Technical design stays in models; tasks reference it rather than duplicate it.

The operator performs QA and brings feedback. Fix implementation mismatches in
code; review changed software design in models; revisit the spec for changed intent
or scope. Do not restart unaffected phases. Merging and deployment are separate
from this feedback loop.

| level   | file       | language             |
| ------- | ---------- | -------------------- |
| high    | spec       | english              |
| middle  | model      | english, pseudo code |
| low     | code       | programming          |
| machine | executable | machine              |

## Staleness

Special attention is necessary with model files since they are middle level.
These documents drift from code more frequently.
Regular software engineering workflows, like bug fixes, should always review model files and make updates.
Continuous integration of documentation and models against the code they document is strongly encouraged.

- Incorrect models are bugs, worse than no model
- Projects should consider CI checks that require models to be updated when a covered code file is updated
- When the design changes, keep model changes in their own commit for a clean diff; the operator reviews them on request, and the code may share the PR.

## Model syntax rules

Syntax and examples are flavored for Go but language-independent as concepts.
Adapt them when necessary.

Generic

- File naming: `<basename>.md`, replacing the source extension entirely — `response.go` → `response.md`.
  Models are colocated with the code file, same path, `.md` extension, one per file.
- Language: a terser representation of the implementation's language, up to the author. Drop keywords, import and anything that detracts from the semantics.
  It's agnostic enough to be independent, but familiar to the coders and the code.
- Structure: top-level headings, in this order: Constants, Vars, Types, Interfaces, Functions each
  present only if the file has content for it. Each var, type, interface, or function gets its own H2 under its section.
  Constants stay a flat list under one # Constants heading. A function or method's heading is its full signature verbatim.
- Types: only when a type carries semantics the code doesn't show (invariants, units, lifecycle, ownership). Do not list fields the code shows; describe the notable ones as prose.
- Constants: name = value, with any derived or notable behavior as a trailing clause or prose.
- Interfaces: H2 heading is the interface name, list its methods as a numbered list, same signature format as a function, no receiver.
  Add a short paragraph for each method, use an H3 with same signature format as a function. Add other details as prose.
- Vars: A var's H2 heading is Name = value for a single value (e.g. a sentinel error), or just Name when it's a registry of several values (e.g. a struct literal grouping related constants).
- Avoid: code fences, backtick-wrapped identifiers, quoted string literals in prose, Refs section.
  For constants and vars when the value itself is a string, quote it.
- Format strings use `{Field}` placeholders.
- HTTP routes: group routes by authentication, use H3 and describe one route per line, GET /invites/{short_code}
  If there are query parameters, list them in a sub-bullet list, one per line, with the parameter name, type and description.
  Within each list, sort alphabetically.
- These rules are not exhaustive. When a construct doesn't fit them,
  invent notation that stays terse and unambiguous in context rather than forcing it into an ill-fitting rule.

Functions

- Signatures, always name arguments and return values.
- Use `Receiver.Method(args) returnType` for receiver methods.
- Omit trivial functions. When one is included for context, it is a signature followed by a single prose sentence.
- Functions calls use the actual function name, followed by ().
- Non-trivial function bodies are a numbered step list, one step per line.
- Branches are nested sub-steps, indented, phrased `if <condition>, <action>, <action> ...`.
- Sub-step numbering restarts at 1 under each parent step; indentation carries the grouping.
- A child number (`.N` appended to a step) is only used when that branch is reachable
  exclusively through the parent's own outcome — nested inside it in the actual code.
  Independent outcomes of the same statement stay at the same depth.
- When a function has enough failure branches that inlining them clutters the happy path, pull
  them into an H4 Errors subsection below the step list instead: a bullet list, one bullet per
  branch, each bullet's number matching the happy-path step it attaches to (`1.`, `1.2.`, `1.2.1.`
  for a branch nested under step 1.2). Separate each group of bullets that share a leading step
  number with a `---` divider, so branches attached to different steps read as visually distinct
  groups. Keep inline nested branches for functions with only one or two simple guard clauses;
  reserve the H4 Errors split for functions where the branching is the point.
- Describe control structures like loops by their effect.
  Complex loops may reference an earlier step directly: repeat from step N.
- Rationale and non-obvious behavior are prose paragraphs below the step list, never inline comments.

## Example — `queue_entry.md`

```
# Constants

postgresForeignKeyViolation = "23503", the Postgres SQLSTATE code for a foreign key violation.

insertQueueEntrySQL = insert a queue_entries row, ON CONFLICT (client_id, retry_key) DO NOTHING, returning the full row.
findQueueEntryByClientRetrySQL = select the full row by (client_id, retry_key).

# Vars

## ErrInvalidTransition = "invalid state transition"

Returned when a state transition is attempted from a status that doesn't allow it, e.g.
completing an entry that isn't in_progress.

## ErrInvalidEnumValue = "invalid enum value"

Returned when a text field is set to a value outside its app-layer validated enum. These columns
are text in Postgres, not native enums, so validation lives here.

## Events

1. Events.QueueEntry.Created = "queue_entry.created"
2. Events.QueueEntry.StatusChanged = "queue_entry.status_changed"
3. Events.QueueEntry.PatientLinked = "queue_entry.patient_linked"

Grouped so callers reference domain.Events.QueueEntry.StatusChanged instead of hard-coding string
literals.

# Types

## queueEntryRow

Database row for queue_entries. Demographics is stored as raw JSON. Status and PatientCreationStatus
are plain strings, validated in the app layer (see ErrInvalidEnumValue).

# Interfaces

## TokenStore

1. Issue(ctx Context, queueEntryID UUID, ttl Duration) (token string, err error)
2. Redeem(ctx Context, token string) (queueEntryID UUID, ok bool, err error)

Redeem is single-use: ok is false if the token doesn't exist or was already redeemed. Implemented
by RedisTokenStore, backed by Redis GETDEL.

# Functions

## queueEntryRow.toDomain() *domain.QueueEntry

1. Build a domain.QueueEntry from the row's fields, converting Status and PatientCreationStatus to their domain enum types.
2. if CancellationReason is set, convert it to domain.CancellationReason and assign.
3. if Demographics is non-empty, unmarshal it into the entry's Demographics field, discarding any error.
4. Return the entry.

## Store.withTx(ctx Context, fn func(tx *Tx) error) error

1. Begin a transaction.
2. Call fn with the transaction.
3. Commit the transaction.
4. Return nil.

#### Errors

- **1.** if beginning fails, return the wrapped error.

---

- **2.** if fn fails, roll back.
- **2.1.** if the rollback also fails, return both errors combined.
- **2.2.** otherwise, return fn's original error.

---

- **3.** if committing fails, return the wrapped error.

## Store.AdmitQueueEntry(ctx Context, entry *QueueEntry) (*QueueEntry, bool, error)

1. Run inside withTx:
   1. Lock the queue state row.
   2. Confirm the queue is open.
   3. Marshal entry.Demographics to JSON.
   4. Insert the row via insertQueueEntrySQL, scanning the result. Mark created.
   5. Insert a queue_entry.created event for entry.ID.
   6. Convert the row to a domain entry and store it as the result.
2. Return the result, created, and nil.

#### Errors

- **1.1.** if locking fails, return the error.

---

- **1.2.** if the open check fails, return the error.
- **1.2.1.** if the queue is closed, return ErrQueueClosed.

---

- **1.3.** if marshalling fails, return the wrapped error.

---

- **1.4.** if the insert returned no rows (ON CONFLICT hit an existing row), fetch the existing row via findQueueEntryByClientRetrySQL instead of treating it as created.
- **1.4.1.** if that fetch fails, return the wrapped error.
- **1.4.2.** if the insert failed with a foreign key violation instead, return ErrClientNotFound.
- **1.4.3.** if the insert failed for any other reason, return the wrapped error.

---

- **1.5.** if the created event insert fails, return the error.

---

- **2.1.** if withTx returned an error, return nil, false, and the error.

ON CONFLICT (client_id, retry_key) DO NOTHING makes admission idempotent under retries (see
doc/design.md, "Admission Retry Safety"): a retry with the same client and retry key returns the
entry's actual current state (step 1.4) rather than erroring or duplicating it.
```
