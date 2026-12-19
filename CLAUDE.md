# Graphmatter

Graphmatter aims to be the most comprehensive and advanced algorithmic
graph theory library in C# and the .NET ecosystem, hypergraphs included.
It is a reusable library shipped as a package, developed solo.

It belongs to the Methods Matter organization, whose mantra binds every
change here: "Engineering over hacking. Because how you build matters."
No shortcut that trades away correctness, tests, or design is acceptable
for speed.

## Status

The solution is scaffolded and holds no library code yet.
`Graphmatter.slnx` references `src/Graphmatter` and
`test/Graphmatter.UnitTests`, both without a source file, and the OpenSpec
skeleton under `openspec/` is empty. From the repository root:

    dotnet build
    dotnet test
    dotnet format --verify-no-changes
    dotnet pack

`dotnet test` exits with code `8`, "Zero tests ran", until the first
feature adds a test. That is the scaffold's expected state and not a
defect to work around: no option that tolerates an empty run is set.

## Shared conventions

@.claude/rules/core/coding-standards.md
@.claude/rules/core/design-principles.md
@.claude/rules/core/architecture.md
@.claude/rules/core/testing-philosophy.md
@.claude/rules/core/workflow-core.md
@.claude/rules/overlays/workflow-solo.md
@.claude/rules/archetype/library.md
@.claude/rules/overlays/benchmarks.md
@.claude/rules/overlays/workflow-agent-review-solo.md

These modules are copied from the `lgamorim/claude-rules` repository by
its `tools/sync.ps1`, run with `-Profile library-team -Workflow solo
-Add workflow-agent-review-solo`; `.claude/rules/.sync-source` records the
source commit and that composition. Never edit them here: change them in
`claude-rules` and sync again. Audit for drift from that repository with
`tools/sync.ps1 -Target <path to this repo> -Check`.

The project's own rules live in `.claude/rules/project/`, which the sync
never touches. Claude Code loads them without an import here.

## How features are built

Features go through the `library-author` plugin from the
`lgamorim-plugins` marketplace, enabled for this repo in
`.claude/settings.json`. It is a contract-first chain whose personas hand
off through OpenSpec artifacts in `openspec/changes/<change-id>/`:

    contract-writer -> library-architect -> library-engineer
                    -> verifier -> performance-analyst

Run it end to end with
`/library-author:feature [quality|value] <feature description>`.

- The contract (`proposal.md` and the spec deltas) and the public surface
  (`surface.md`) are fixed on disk before any code exists. The verifier
  tests the code against them with brute-force oracles and property
  tests, and never reads `design.md`.
- The performance-analyst runs only for a change that adds or modifies a
  `Complexity:` requirement.
- The personas carry roles only and take the house style from this file,
  the modules it imports, and the project's own rules.
- Every phase ends at a gate the maintainer approves. The orchestrator
  commits after each gate and never merges, pushes or archives.
- The pipeline's commits land on a `feature/` branch, which gets the
  agent review and the maintainer's approval before the squash-merge.
- `dotnet-personas`, from the same marketplace, stays disabled here:
  both chains answer to a feature description, and nothing decides
  between them.
