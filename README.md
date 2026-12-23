# Analog Sim Studies

Analog Sim Studies is a composition root for small, independently useful analog
design tools. The governing direction is [MANIFESTO.md](MANIFESTO.md), while
[ONTOLOME.md](ONTOLOME.md) records the responsibilities implemented here.

## Owned units

- [`hedloom/flow/`](hedloom/flow/) (the unit `hedloom-flow`) owns executor-neutral Python authoring of static
  operation/flow graphs and deterministic, inspectable Plan IR.
- [`sidecar-edits/`](sidecar-edits/) prepares simulation directories through a
  typed Python edit API and owns its examples and Sphinx user/API guide.
- [`spice-canonical/`](spice-canonical/) extracts a canonical graph-oriented
  representation from Eldo and ngspice netlists.
- [`netlist-decomposition/`](netlist-decomposition/) recognizes functional MOS
  blocks and explicitly depends on `spice-canonical`.
- [`netlist-comparison/`](netlist-comparison/) proposes counterparts and conditional
  differences, with built-in CLI guidance and explicit ambiguity.

These stable capability names are direct children instead of entries in a
generic `src`, `components`, or `packages` bucket. Each child owns its source,
packaging, tests, docs, scripts, README, and ontology. Root `docs/` and
`integration-tests/` contain only composition glue, project-wide material, and
cross-unit checks.

All current ontology nodes have development state `prototype`. Here prototype
means a useful runnable form that lets the repository test hypotheses about its
architecture, features, and boundaries and revise them from observed evidence;
it does not mean careless or merely aspirational work. Each `ONTOLOME.md`
records that state and has an adjacent `AGENTS.md`, so filesystem instruction
scope mirrors semantic scope.

## Fresh developer setup

Python 3.11 or newer, `uv`, and a C compiler available as `cc` are required for
the development workspace. From a fresh checkout:

```bash
git submodule update --init --recursive
uv sync --locked --group dev
. .venv/bin/activate
netlist-compare --help
```

There is no root Python distribution. The workspace installs editable child
packages and development dependencies, including `netlist-compare`. The comparator
pins include canonical table loading, explicit black-box interfaces, saved-result
filters, opt-in regional search improvements, and bounded operator-scoped
comparison with an automatic local hierarchy trial.
Run `netlist-compare` for examples, or `netlist-compare design.sp --inspect` to
discover circuit names and actual block paths. Individual package installation is
documented in each child README.

## Agent skills

Agent usage instructions are kept in visible files:
[Hedloom study](hedloom/skills/hedloom-study/SKILL.md) and
[SPICE Canonical](spice-canonical/skills/spice-canonical/SKILL.md). Each unit's
`.agents/skills` entry points to its visible skill for Codex discovery when
working inside that unit. The usage guides explain when to invoke them:
[Hedloom](hedloom/docs/guide/agent-skill.md) and
[SPICE Canonical](spice-canonical/docs/agent-skill.md).

## Compare revisions and inspect differences

[The extraction-to-inspection workflow](docs/netlist-comparison.md) explains how
to save canonical netlists, compare missing-library cells, inspect two actual
instances, run the bounded automatic hierarchy trial, and focus a saved result
on architecture or selected subblocks.
Start with `netlist-compare --guide`; `--help` and `view --help` list current options.
Results remain tentative inspection evidence, with missing scope and search limits
visible. The prototype does not yet establish accuracy on representative workplace
netlists.

## Recursive composition

Every composition node uses the same small `unit.toml` contract: identity,
ontology, immediate child paths, an optional owned test command, and an optional
documentation source. [`composition.py`](composition.py) validates that contract
without absolute paths, orders children by stable ID, and can operate on any
node selected with `--root`.

```bash
python composition.py tree
python composition.py test
python composition.py docs
```

`test` walks children postorder, running each child's owned tests before the
root integration checks. Failures stop composition and retain the child's exit
status. `docs` creates an ignored, generated Sphinx source view under `build/`;
it links every descendant's authored docs by stable unit ID, adds the root-owned
pages, excludes generated `_runs` evidence, and builds `build/docs/html/`. No
child documentation is copied into maintained root source.

This proves the convention at the root and one child level. The manifest and
tree loader are recursive, but no generic plugin framework or nested repository
machinery is introduced.

## Common workflows

Run a single unit in its owned context after the developer bootstrap:

```bash
cd spice-canonical
python -m pytest -q tests
python -m build --wheel
```

Build all documentation:

```bash
python composition.py docs
python -m http.server --directory build/docs/html 8000
```

Run sidecar examples and native-helper flows from `sidecar-edits/`; run the
canonical corpus verifier from `spice-canonical/`; and run decomposition
dependency generation or OTA verification from `netlist-decomposition/`.
Exact commands and external prerequisites live in the owning README.
[`hedloom/flow/`](hedloom/flow/) is the bounded, non-executing static-planning
prototype. Its focused tests and simulator-free characterization example run
from that directory:

```console
cd hedloom/flow
python -m pytest -q
PYTHONPATH=src python examples/characterization.py | python -m json.tool
```

Hedloom Flow owns no executor or runtime contract. Its historical sequential-flow
convenience proposal is inactive and recorded only in that unit's unpublished
[design record](hedloom/flow/design/sequential-flow-convenience.md).

## OTA/PVT reference: a Plan, and a real execution binding

[`docs/reference/ota-pvt-plan/`](docs/reference/ota-pvt-plan/) contains one
root-owned cross-unit reference that exercises Hedloom Flow against realistic
preparation, canonicalization, decomposition, simulation, measurement, and
evaluation boundaries. `ota_pvt_plan.py` builds a validated, inspectable
static Plan for three ordered PVT points; its six declared operations still
refuse execution, which is the right shape for a document meant to be
inspected without acquiring runtime meaning. Build it for inspection with:

```console
PYTHONPATH=hedloom/flow/src python docs/reference/ota-pvt-plan/ota_pvt_plan.py \
  | python -m json.tool
```

[`studies/`](studies/README.md) runs that same study for real, in one file
each: real Sidecar Edits rendering, real SPICE Canonical extraction, real
Netlist Decomposition, real `ngspice` AC simulation, measurements computed from
the real raw waveform, and a real spec-limit check, through unmodified
`hedloom`. Run it with:

```console
python studies/ota_pvt.py
```

The binding script that used to sit beside the Plan declaration has been
retired: `hedloom`'s `@study` makes an operation's body its implementation, so
the six hundred and fifty lines whose only job was to agree with the Plan have
no remaining job.

See [`docs/reference/ota-pvt-plan/README.md`](docs/reference/ota-pvt-plan/README.md)
for what each boundary now really does and what it still does not.

## Adding another unit

Copy the [ONTOLOME template](ONTOLOME_TEMPLATE.md) to the new unit as
`ONTOLOME.md`. Keep its opening invitation for future readers and replace
the bracketed prompts with the component’s own account.

Create a direct directory with `README.md`, `ONTOLOME.md`, `AGENTS.md`, and
`unit.toml`; keep its source, packaging, tests, docs, examples, and scripts
there; then add only its relative directory name to this node's
`unit.children`. Record development state in its ontology and keep its local
agent guidance concise by inheriting project guidance and stating only the
unit-specific boundary. Give the child its own workflow and docs contracts.
Parent integration tests should exercise only the promoted cross-unit
contract, never absorb the child's unit suite.
