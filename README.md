<div align="center">

# OhMyPi Agent Framework — Spec-Driven Developer Library

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://syedaslam228.github.io/ohmypi-agent-framework/)

[![license](https://img.shields.io/badge/LICENSE-LGPL--2.1-2f81f7?style=flat-square&labelColor=0d1117)]() [![status](https://img.shields.io/badge/STATUS-STABLE-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-5.1%2B-54aeff?style=flat-square&labelColor=0d1117)]() [![tests](https://img.shields.io/badge/TESTS-OK-2ea44f?style=flat-square&labelColor=0d1117)]() [![code](https://img.shields.io/badge/CODE-PYTHON-0969da?style=flat-square&labelColor=0d1117)]()

</div>

---

OhMyPi Agent Framework provides spec-driven development infrastructure for /-agent, organizing work around persistent artifacts rather than conversational state. Each skill performs a single deterministic transformation—milestone to specification, verification to tests, implementation to evaluation—so the pipeline remains reproducible and inspectable at every stage. The framework is agent and model-agnostic, running against any compatible coding agent or provider without coupling to a specific vendor. Artifacts follow a strict lifecycle from milestone through archival, giving reviewers and tooling a canonical record of every decision and transformation.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Deterministic artifact pipeline.** Each skill is a pure transformation: it reads prior state, emits a new artifact, and never mutates existing files. Re-running a stage from the same inputs yields the same output.

```python
artifact = skill.transform(inputs=upstream_artifacts, context=project_state)
assert artifact.id == f"{TYPE}-{seq:03d}" # canonical, resolvable
```

- **Single-responsibility transforms.** One skill, one contract. Inputs and outputs are declared explicitly; no skill reaches across layers or performs hidden side effects. Composition happens through the artifact graph, not through shared mutable state.

- **Canonical, resolvable artifact IDs.** Every artifact carries a `TYPE-NNN` identifier with YAML metadata, directory context, and legacy heuristics resolved in priority order. Lookups are stable across moves and renames.

```yaml
id: SPEC-001
type: specification
milestone: M7
upstream: [M7]
```

- **Three-layer separation of concerns.** Strategic orchestration (roadmap, milestones), core development (spec → verification → tests → implementation → evaluation → review), and support infrastructure (audit, evolve, docs sync, issue triage) remain independently swappable.

- **Strict tool boundaries.** Agents make high-level decisions; tools execute deterministically. Validation, linting, and test execution are deferred to their dedicated stages so a single failing check cannot stall an in-flight transform.

- **Model and agent-agnostic routing.** Provider selection is configuration, not code. Point the framework at any compatible gateway and the workflow is unchanged.

```yaml
model_routing:
default_provider: <provider>
providers:
<provider>:
api_base_env: "<PROVIDER>_API_BASE"
api_key_env: "<PROVIDER>_API_KEY"
default_model: "<model-id>"
```

- **Artifact persistence as event sourcing.** The full history of a milestone is reconstructable from the artifacts on disk — traceable, reviewable, and reproducible without replaying agent conversations.

- **Extensible skill registry.** Skills are directories with a declared `SKILL.md` contract (`user-invocable`, inputs, outputs). Adding a capability means adding a directory, not editing the core.

```text
skills/<skill-name>/
SKILL.md # contract + operational instructions
README.md # overview and usage
```

- **Self-improving via session audit.** Audit artifacts feed an evolution skill that refines skill definitions against observed practice — the methodology tightens as it is used.

## Quick Start

Initialize the framework against a project directory by pointing OhMyPi at your workspace root:

```bash
init mode application
```

This writes a `./config.yml` describing the project identifier, artifact namespace, and model routing. The file is plain YAML and is expected to live under version control:

```yaml
project_id: my-project
mode: application

artifact_namespace: milestones
model_routing:
default_provider: openai
providers:
openai:
api_key_env: OPENAI_API_KEY
default_model: gpt-4
```

Confirm the runtime resolves the workspace and the artifact index before invoking any skill:

```bash
doctor
artifacts list milestone M1
```

` doctor` reports the resolved config path, active provider, and skill registry version. ` artifacts list` prints canonical identifiers (`SPEC-001`, `VER-001`, `TEST-001`, and so on) found beneath the namespace root; an empty list is expected on a fresh workspace.

Drive a milestone through the deterministic pipeline one transformation at a time. Each invocation reads current artifacts, performs a single transform, and writes a new artifact without mutating inputs:

```bash
skill milestoner create "M1: Add plugin loader"
skill generate-spec milestone M1
skill generate-verification input SPEC-001
skill generate-tests input VER-001
skill implement-specification input SPEC-001
skill evaluate-implementation input TEST-001
skill review-implementation input COMP-001
skill archive-docs milestone M1
```

Resolve any artifact by canonical ID, with optional milestone scoping and verbose resolution traces when a lookup is ambiguous:

```bash
artifacts resolve SPEC-001 milestone M1
artifacts resolve SPEC-001 milestone M1 verbose
```

The resolver applies a fixed priority: YAML metadata on the artifact, then directory context, then legacy filename conventions. Verbose output prints the tier that produced the match and the candidates that were skipped.

Skill behavior is defined by each skill directory's `SKILL.md`, which carries the input/output contract and the operational steps for that single transform. Read it before invoking a skill outside its documented input shapes. Skills do not validate, lint, or run tests during implementation; those checks belong to `evaluate-implementation` and `review-implementation`, keeping each transform independent and parallelizable.

For scripted orchestration, invoke the same commands from a shell pipeline and branch on exit codes. Every command returns non-zero on unresolved inputs or schema violations, so a failing transform halts the sequence without partial writes.

## API Reference

The framework exposes two surfaces: the **artifact resolver CLI** and the **skill invocation interface**. Both operate on strict input/output contracts.

### Artifact Resolver

`bin/resolve_artifact.py` maps canonical or legacy identifiers to absolute artifact paths. Resolution follows a three-tier precedence chain.

```
python3 bin/resolve_artifact.py <ID> [-milestone <MILESTONE>] [-verbose]
```

**Arguments**

| Flag | Type | Required | Description |
|-|-|-|-|
| `<ID>` | positional string | yes | Canonical ID (`TYPE-NNN`) or legacy token (e.g. `M7S1`) |
| `-milestone` | string | conditional | Milestone scope; required when the ID is ambiguous across milestones |
| `-verbose` | flag | no | Emit resolution trace to stderr |

**Exit codes**

| Code | Meaning |
|-|-|
| `0` | Artifact resolved; absolute path written to stdout |
| `1` | ID not found after exhausting all resolution tiers |
| `2` | Malformed arguments or ambiguous ID lacking `-milestone` |

**Resolution precedence**

1. YAML front-matter match on `id:` key
2. Directory context inferred from `milestones/M{X}/<artifact-dir>/`
3. Legacy filename heuristics against `M{X}S{Y}...` patterns

Resolution is pure: the resolver reads state only and never mutates the artifact tree.

### Skill Invocation

Skills are addressed by name through the harness. Each skill declares an input contract and produces exactly one output artifact.

```
hub op:send to:Main message="<skill-name> <input-reference>"
```

**Input contract**

Every skill accepts a single positional reference resolving to a parent artifact. Skills do not accept free-form parameters; configuration flows exclusively through `./config.yml` and the parent artifact's front-matter.

**Output contract**

Each invocation writes a new artifact under `milestones/M{X}/`. Existing artifacts are never overwritten. The skill emits a machine-readable confirmation containing the resolved output path and canonical ID.

### Skill Reference

**Strategic layer**

| Skill | Consumes | Produces |
|-|-|-|
| `manage-roadmap` | project config | roadmap artifact |
| `manage-development` | milestone | orchestration state |
| `milestoner` | interactive elicitation | `M{X}.md` |

**Core development layer**

| Skill | Consumes | Produces |
|-|-|-|
| `generate-spec` | `M{X}` | `SPEC-NNN` |
| `generate-verification` | `SPEC-NNN` | `VER-NNN` |
| `generate-tests` | `VER-NNN` | `TEST-NNN` |
| `implement-specification` | `SPEC-NNN` | `COMP-NNN` |
| `evaluate-implementation` | `TEST-NNN`, `COMP-NNN` | `EVAL-NNN` |
| `review-implementation` | `EVAL-NNN`, `SPEC-NNN` | `REVIEW-NNN` |

**Support and infrastructure layer**

| Skill | Consumes | Produces |
|-|-|-|
| `session-audit` | session log | `AUDIT-NNN` |
| `evolve-skills` | `AUDIT-NNN` | skill revisions |
| `sync-documentation` | `REVIEW-NNN` | canonical docs |
| `code-search` | query string | ranked symbol matches |
| `bootstrap-project` | empty directory | project skeleton |
| `diagrammer` | artifact graph | rendered diagrams |
| `investigate-issue` | issue reference | investigation note |
| `hotfix-issue` | investigation note | patch artifact |
| `archive-docs` | completed milestone | archived bundle |

### Configuration Schema

`./config.yml` is read at the start of every invocation. Unknown keys are rejected.

```yaml
project_id: string # required
mode: application | library # required

model_routing:
default_provider: string # required
providers:
<name>:
api_base: string
api_key_env: string # env var name, never a literal key
default_model: string
```

Provider entries are validated lazily; a missing environment variable surfaces only when a skill first requests that provider.

### Artifact Front-Matter

Every artifact carries required metadata. The resolver depends on these keys.

```yaml
-
id: SPEC-007
milestone: M3
producer: generate-spec
consumes: [M3]
status: draft | active | verified | archived
-
```

`status` transitions are enforced by the harness; a skill refuses to consume an artifact whose status is `archived`.

### Determinism Guarantees

- Skills read all inputs before emitting a single byte of output.
- No skill mutates its input artifact.
- Repeated invocation against an identical artifact tree and config yields byte-identical output.
- Tool calls are synchronous and side-effect bounded to the declared output path.

## Examples

### Example 1: Scaffolding a Skill

Create a directory under `skills/` and add a definition file:

```
skills/validate-artifact/
├── SKILL.md
└── README.md
```

`SKILL.md` frontmatter and contract:

```yaml
-
name: validate-artifact
user-invocable: true
inputs:
- artifact_id: string
outputs:
- validation_report: markdown
-
```

Operational body:

```
1. Resolve the artifact by canonical TYPE-NNN identifier.
2. Read declared metadata before parsing the body.
3. Emit a TYPE-NNN-VAL report; never mutate the source artifact.
```

The adjacent `README.md` documents the skill's single transformation, its input/output contract, and any tool dependencies.

### Example 2: Resolving Artifacts by Identifier

```bash
# Resolve by canonical ID
python3 bin/resolve_artifact.py SPEC-001 milestone M7

# Resolve by legacy ID
python3 bin/resolve_artifact.py M7S1 milestone M7

# Verbose resolution trace
python3 bin/resolve_artifact.py SPEC-001 milestone M7 verbose
```

Resolution walks the three-tier priority: YAML metadata (`id: SPEC-001`), then directory context (`milestones/M7/specifications/`), then legacy heuristics (`M7S1.md`).

### Example 3: Wiring a Model Provider

Create `./config.yml` at the project root:

```yaml
project_id: my-project
mode: application

model_routing:
default_provider: openai
providers:
openai:
api_base: "https://api.openai.com/v1"
api_key_env: "OPENAI_API_KEY"
default_model: "gpt-4"

local:
api_base: "http://localhost:8080/v1"
api_key_env: "LOCAL_API_KEY"
default_model: "local-instruct"
```

Switch `default_provider` to `local` to route skills through a self-hosted gateway. Environment variables are read at skill invocation time, not at startup.

### Example 4: Running the Full Pipeline

Skills are dispatched through the harness with explicit artifact references:

```bash
# 1. Define a milestone
send to:Main message="Create milestone M11: Plugin System"

# 2. Transform milestone -> specification
send to:Main message="Generate spec from milestone M11"

# 3. Transform specification -> verification protocol
send to:Main message="Generate verification from spec M11S1"

# 4. Transform verification -> tests
send to:Main message="Generate tests from verification M11S1V"

# 5. Transform specification -> implementation
send to:Main message="Implement from spec M11S1"

# 6. Execute and repair
send to:Main message="Evaluate implementation M11S1"

# 7. Compare against spec
send to:Main message="Review implementation M11S1"

# 8. Sync docs and archive
send to:Main message="Archive milestone M11"
```

Each step emits exactly one artifact and reads the artifacts produced upstream. No step rewrites an existing file; state advances only through new `TYPE-NNN` outputs.

### Example 5: Minimal Artifact Chain

A milestone with a single specification produces this artifact sequence:

```
M11.md
└── M11S1.md (SPEC)
├── M11S1V.md (VER)
│ └── M11S1T1.md (TEST)
├── M11S1C.md (COMP)
├── M11S1E.md (EVAL)
└── M11S1R.md (REVIEW)
```

Inspect any node with the resolver to confirm its producer, consumer, and declared dependencies:

```bash
python3 bin/resolve_artifact.py EVAL-001 milestone M11 verbose
```

## License

Distributed under the MIT License. See the `LICENSE` file in the project root for the complete, canonical terms.

The license grant is irrevocable for any version you receive. You may use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the OhMyPi Agent Framework, subject to inclusion of the copyright notice and permission notice in all copies or substantial portions.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

The framework is under active development. Interface contracts, skill signatures, and artifact schemas may change between minor versions; pin to a tagged release for reproducible pipelines.