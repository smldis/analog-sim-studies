# Analog Sim Studies Ontology

This is the ongoing self-study of the component rooted here. Briefly inhabit
its perspective as you work: what are you learning about what it is, why it
exists, and what it might become? Help this account evolve when you have
something useful to add.

## Purpose and scope

This repository is the composition node for independently useful analog-design
capabilities and the domain-generic planning and execution core that serves
analog use cases first, governed by [MANIFESTO.md](MANIFESTO.md). It owns
project-wide vision, the explicit child-unit contract, aggregate workflows,
cross-unit integration checks, and documentation that explains how the units
compose.

The repository name `analog-sim-studies` still states its first and present
domain, but it is narrower than a composition that now includes a
domain-generic core. Choosing a wider name is deliberately deferred until the
core's use beyond analog studies supplies evidence for that name; the need is
recorded here so the current name is not mistaken for the core's boundary.

Filesystem containment expresses composition only. It grants no inheritance,
override, precedence, or authority to a child, its parent, or a sibling.
Deterministic traversal is presentation and execution order, not semantic rank.

## Mode of being

**Development state:** `prototype`

Prototype is this repository's mode of being as self-study. The composed,
runnable units propose hypotheses about the system's architecture, features,
and boundaries; their use supplies evidence for revising those hypotheses and
this ontology. The implementation is useful capability and an instrument of
inquiry, not an inevitable final form.

This account holds both chosen commitments and what use teaches us about them.
A working composition supports its usefulness in the cases examined; it does
not establish that these are the best boundaries. A disagreement between code
and a commitment is something to understand, not an automatic contract change.
The root's integration responsibilities come from its explicit composition
contract, not its position above the children. Whether that composition keeps
reducing the effort of combining independently useful capabilities remains a
question for actual use.

Architectural challenge is part of ordinary work here. When current contracts
or exclusions obstruct a user need or create avoidable complexity, humans and
agents are expected to examine alternatives across the affected components
without waiting for a separate request. The manifesto supplies the reason and
`AGENTS.md` the working guidance. Current commitments remain distinguishable
from proposed revisions; adopted revisions update their contracts and evidence
explicitly, rather than treating implementation friction as permission to
weaken the need being served.

At this stage, architectural learning, useful features, and runnable vertical
slices take priority over production hardening. High availability, enterprise
deployment, exhaustive compatibility, premature migration machinery, and
speculative scale work belong only when a concrete use case makes them
relevant. Prototype does not excuse careless work: changes should preserve
inspectability, explicit boundaries, proportionate tests, reversibility,
honest limitations, and evidence-backed conclusions. Failures and friction are
valid evidence that may require revising code, contracts, boundaries, or
ontology. Any maturity change must be explicit and update this ontology and
any affected child ontology.

## Current contracts

- Owner direction, 2026-10-18: retire AnalogToBi originals and their derivative
  rows from active engineering-reference selection and new decomposition/
  testbench evaluations. Preserve downloads and historical experiments as
  evidence; do not treat old inventories as the current selection. The sole
  adopted exception is a separately reconstructed `curated_2335` reference,
  with explicit amplifier hierarchy, Cadence-directed wiring corrections,
  provenance and unavailable electrical inputs retained. This is a curated
  connectivity reference, not blanket dataset rehabilitation or an electrically
  qualified DUT. The operator's active selection is local and unshipped;
  source-independent library APIs are unchanged.

- `unit.toml` declares immediate children and parent-owned workflows using
  relative paths.
- `composition.py` validates declarations, renders the ontology tree, composes
  child tests with parent integration tests, and builds aggregate docs from
  every descendant's owned sources. A workflow declaring `python` runs under the
  interpreter composing the units, so a reported pass describes the environment
  the composition was invoked in rather than whichever one `PATH` names.
  Descendant documentation is staged by its stable unit ID so cross-unit links
  do not depend on repository nesting;
  generated `_runs` evidence is excluded from that authored-documentation view.
- Child public Python and CLI contracts remain owned and versioned by their
  units.
- Publication boundary (owner direction, 2026-10-06): local decomposition
  evaluation and root research-corpus workspaces stay outside Git/distribution;
  personal review sidecars stay local in each Git checkout. Documentation
  staging excludes those sidecars. Maintained findings may inform public guides
  without importing raw evidence or promising bundled corpus reproduction.
  Ignore rules do not erase past history or change filesystem-browser access;
  the scoped audit is maintained in `docs/publication-boundary.md`.
- Root integration checks may verify explicit relationships such as
  `netlist-decomposition` consuming `spice-canonical`.
- `docs/vision/open-concepts.md` registers every concept raised by the Hedloom Flow
  rebuild inquiry with its current status, including concepts that fell out of
  direct development without a decision. It spans both units, so it belongs at
  the composition root rather than in either one.
- `docs/reference/ota-pvt-plan/` owns one representative cross-unit Plan
  declaration (`ota_pvt_plan.py`) and its versioned input fixtures. The Plan
  declaration remains non-executing: it tests static composition through public
  Hedloom Flow contracts alone -- four repository-relative sources declared as
  addressed artifact references with explicit data-only representation/access
  requirements, while all operation-output edges and the final evaluation
  remain ephemeral.
- `studies/` owns the runnable studies, each an ordinary consumer of `hedloom`'s
  public contracts. `studies/ota_pvt.py` runs the exact same graph end to end
  against real `ngspice` and the real Sidecar Edits, SPICE Canonical and Netlist
  Decomposition public APIs. It replaced a companion binding script that
  re-declared every operation beside the Plan; `hedloom`'s `@study` removed the
  need for it. Neither the declaration nor the study promotes this reference's
  analog-domain labels into a child API, claims a sibling adapter Hedloom Flow
  itself provides, or adds a fifth component. The domain vocabulary lives here
  and in `studies/`, never inside `hedloom`, which names no simulator anywhere.

## Contributions from children

- `hedloom` contributes the domain-generic, operator-facing join between
  authored operations and their execution. Its execution-related children retain their
  narrower contracts: `hedloom-flow` owns static planning and deterministic
  Plan IR, `hedloom-exec` owns the durable lifecycle of one attempt, and
  `hedloom-run` owns plan traversal and readiness. The optional fourth child,
  `hedloom-control`, owns trusted local Python inspection and control of live
  runtime objects without moving scheduling responsibility into the adapter.
- `sidecar-edits` contributes reviewable simulation-directory preparation.
- `spice-canonical` contributes canonical netlist extraction, including ordered raw
  subcircuit defaults and scoped operative `.PARAM` assignments separately from
  instance overrides. All top-level assignments share one root table and survive
  definition-library export; retained expressions do not establish resolved values.
  Ambiguous undeclared
  BJT terminal/model boundaries remain unresolved raw evidence rather than guessed
  connectivity; available syntax-defined primitives remain usable without model bodies.
- `netlist-decomposition` contributes functional block recognition over the
  canonical representation.

- `netlist-comparison` contributes tentative counterpart groups and conditional
  differences over public canonical objects, preserving defaults and call overrides.
  It owns occurrence expansion and explicitly supplied global-net scoping; extraction
  remains canonical-owned. Missing definitions and unavailable internals remain
  opaque without vetoing unrelated supported matches. Certificates concern represented
  incidence only, not hidden-library connectivity or electrical equivalence. The
  headless CLI provides discovery and deterministic previews alongside complete JSON;
  prototype maturity and the distinction between correspondence and identity remain.

The decomposition power-domain inquiry exposed a cross-unit terminal-contract
defect in ngspice VDMOS inputs. Canonical now distinguishes declared three-terminal
power MOS and explicit thermal terminals from the four-terminal integrated MOS
interface, retaining type/model identity and unresolved ambiguous syntax.
The experimental decomposition work ([PR #1](https://github.com/smldis/netlist-decomposition/pull/1))
consumes those roles without promoting `vdmos` to ideal CMOS or discarding
thermal/isolation terminals; it is not part of the composed pin. This correction
belongs at the existing
extraction boundary; device-capability and power-role interpretations remain
decomposition-owned. The original circuit files remain authoritative.

The component registration, workspace dependencies and root contract checks travel
with pinned public revisions. A submodule URL alone does not make a new capability
available to the composed test, documentation or installation workflows. The merged
Hedloom revision also contributes interactive source reloads, direct history-root
CLI discovery and compact reproducibility records; these remain child-owned features.

Canonical now owns reusable custom-text artifacts and explicit missing-cell
interfaces: `Device.black_box` preserves original cell identity and named or
positional terminals, while opt-in saved diagnostics retain unavailable scope. Comparison
loads those artifacts through the canonical reader. Its `--black-box-missing`
option applies an explicit stable-cell/interface and unchanged-internals assumption;
this does not establish hidden-library equivalence. Incompatible interfaces and
one-sided definitions stay unresolved.

Owner direction and Astra review, 2026-10-06, extend this handoff with
project-owned namespaced tables and columns. Canonical preserves unfamiliar
schemas and validates a snapshot-bound artifact envelope; producers own their
meaning, original basis and semantic validity. Structural Circuit/Device
contracts remain unchanged. Core-changing transforms require explicit removal
or reauthoring, and core-only export is explicit. Comparison keeps its existing
represented-core identity, excluding artifact annotations; its structural
reports do not promise to export them. The composed decomposition revision still
analyzes Circuit snapshots. Its experimental, unmerged adapter exports a root-scoped inspection findings
namespace, with original producer basis and overlapping roles. Its reading
renderer consumes saved evidence or canonical artifacts, preserves foreign
schemas and emits reversible identity maps, explicit unsupported occurrences
and separately sourced bindings/human groups. The saved analysis remains the
reconstructible query artifact; the original deck retains simulator authority.
This adds no parsing or functional schema policy to canonical.

The comparison child also owns saved-result projections, architecture-first
parameter suppression, regional population evidence and opt-in omission/paired-swap
search. These are inspection and heuristic-search capabilities, not classifications
of redesigns or proof that an unmatched occurrence is new. The root documents the
extract/compare/inspect handoff and tests it across public package APIs. Child help
owns the maintained feature and option guide. Public mutation trials show improved
structural explanations while retaining missed better alignments and connected
frontier failures; prototype maturity and workplace-validation limits remain.

The newly pinned operator-scoped mode accepts explicitly supplied local windows
and emits conditional cards, proof witnesses or explicit abstentions. A separate
local workflow enumerates every shared relative hierarchy path within its
configured leaf and batch limits, while a locally authorized agent may suggest
bounded rename, move, split or merge trials only for unmatched frontiers. One
explicit batch reuses immutable input identity and exterior incidence; every
window retains its own selected graph and proof. The root exposes this composed
canonical-to-comparison route without making agent proposals into identities or
claiming private-case usefulness. This is an available prototype slice, not a
change to the comparator's default matching mode.

`hedloom-exec` consumes `hedloom-flow`'s schema-5 Plan **document**, not its package.
The cross-unit contract is therefore the portable plain-data artifact: neither
unit imports the other, and any producer of the same document composes equally
well. `hedloom-flow` stays executor-neutral; `hedloom-exec` reads a Plan but neither
produces nor validates one.

`hedloom-run` depends on `hedloom-exec` as an ordinary Python package, which is the
honest shape of a consumer: a driver must call `execute`. That is deliberately
different from the flow-to-exec coupling, which stays document-only so that
planning cannot acquire executor knowledge. Hedloom provides an operator-facing
package over those contracts, while the composition root has no unified source
tree or package distribution; units compose through `unit.toml` and
`composition.py`, and each distribution remains independently installable.

These contributions compose into the larger vision. Hedloom joins authoring,
execution, named result exports, and durable run discovery; its children retain
the planning, attempt, and traversal contracts above. Hedloom's storage
contract exposes independent `records_dir`, `runs_dir`, and
`work_dir` locations. Named runs live directly under `runs_dir`, with shared
allocation and dispatch bookkeeping in `_meta`; computation records and try
files retain their separate identities. The breaking script and saved-run
change is owned by Hedloom rather than by root composition. The runnable
`hedloom/examples/grid_refinement.py` demonstrates local execution and reuse.
`hedloom/examples/farm_smoke.py` historically reached real LSF through the now
retired sequential kernel. Hedloom now owns immediate Run receipts and automatic
Runtime lifetime around one async controller and Dask execution. Placement bounds,
submission priorities, sharing and pooled LSF have local/fake-farm evidence; the
replacement has not met a real farm. Receipt admission has no arbitrary count
quota; entered execution and offload work are bounded. The breaking API and
schema-4 consumer-history change belong to Hedloom, while saved data is preserved.
The maintained evidence split is
[`hedloom/docs/guide/first-farm-run.md`](hedloom/docs/guide/first-farm-run.md).
Pooling lives in `hedloom-run`, keeping `hedloom-exec` independent of Dask.

The authenticated-pool revision adds per-pool mutual TLS by default and a public,
placement-scoped opt-out. The composed pooled installation includes the
cryptography support for automatic credentials; the execution boundary remains
child-owned. The shared-host use case distinguishes authenticated execution
connections from unauthenticated diagnostic HTTP. Local and fake-farm evidence
must remain distinguishable from actual-farm filesystem and network guarantees.
Hedloom also exposes `run_study` for scripts wanting one completed result with
automatic Runtime cleanup. Caller-side waiting composes the async engine;
repeated submissions retain a Runtime to share capacity and warm pools.

The retired `study-flow` prototype remains recoverable in Git history at
`528c02f`, while
[`docs/vision/hedloom-flow-rebuild-main.md`](docs/vision/hedloom-flow-rebuild-main.md)
records the architectural inquiry that preceded the bounded planning work.
The declared `hedloom-flow` child still owns only static planning; its refusing
`submit(...)` boundary confers no runtime authority. The executable submission
surface belongs to the enclosing `hedloom` package.

The root-owned OTA/PVT reference composes these capabilities only at the level
of declared artifact and operation boundaries. Its Sidecar, canonicalization,
and decomposition names are proposed adapter seams; its simulator, measurement,
and evaluation operations are refusing stubs. The validated Plan is evidence of
static expressiveness and an addressed-source/ephemeral-edge distinction, not
evidence that addresses resolve, access succeeds, artifacts are published,
outputs materialize, or any operation can run.

## Exclusions

The root does not own a unified Python package, source tree, unit-test suite,
API guide, example catalog, or component-specific build script. It is not a
package-distribution boundary and does not imply that every future capability
must use the current implementations.

## Child composition

The immediate children authored in `unit.toml` are `hedloom`, `sidecar-edits`,
`spice-canonical`, `netlist-decomposition`, and `netlist-comparison`. Hedloom in turn declares its
four constituent units. A future child may declare children with the same
contract; the loader, test traversal, and documentation composition recurse.

## Executable study measurement experience

The runnable `studies/` variants extend the static reference with simulator and
measurement behavior; the static reference's validation alone does not establish
those behaviors. The research observatory reproduced a phase-wrap interpolation
fault in all three OTA study helpers. Measurement version 2 now unwraps phases
before interpolation, with analytical regression evidence. Legacy metric keys
remain qualified as first-AC-sample gain and phase plus 180 at a downward unity
crossing, not general DC/stability qualification. Public nominal study evidence
and historical outputs retain their recorded versions and limitations.

Actual consumers capture prepared trees with the public directory shape and
interpolate only authored Sidecar placeholders. Fresh local execution exposed
nested scheduler-slot contention. With the async replacement, the former nested
example stages discovery, corner execution and reporting as three caller-owned
Runs, retaining per-corner attempts and a recorded report artifact. A real local
ngspice integration check exercises this path, saved Plans and reuse. Worker-held
nesting is deferred rather than adopted as a permanent exclusion. An isolated measurement-version experiment retained simulation while
recomputing measurement/evaluation. These are composition observations for the
public fixture, not a new engine contract or production qualification.
