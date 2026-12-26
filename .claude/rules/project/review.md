# Review of a feature branch

- A feature run with the pipeline's `quality` profile gets the
  `/code-review` skill, besides the agent review that every branch gets. A
  feature run with the `value` profile gets it only when the maintainer
  asks.
- The skill reads for what the other two checks cannot see: a defect that
  breaks no rule and that no test reaches, a wrong oracle in the verifier's
  own tests included. The verifier judges behaviour against the contract,
  and the `code-reviewer` agent judges the diff against the rules alone.
- It runs after the pipeline's last gate and before the agent review, so
  that its fixes are in the diff that the branch's one full review reads.
- It runs in a session that did not run the pipeline for that feature: a
  context that wrote a diff re-checks its own assumptions.
- It reports and changes nothing: it is run without its `--fix` option,
  which applies its findings to the working tree. The maintainer
  adjudicates its findings, and the accepted ones go back to an
  implementer context.
- When accepted findings are fixed, that implementer context writes a
  fresh handoff summary covering the whole branch as it stands. The
  full review receives that summary, and not the one the pipeline
  printed at its close, which predates the fixes.
- Once the skill has run on nine features, the maintainer decides whether
  this rule stays as it is, widens to every feature or goes: nine are
  enough to see whether it finds what the other two checks miss.
