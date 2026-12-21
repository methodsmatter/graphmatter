# Package

## Claimed target frameworks and operating systems

- Graphmatter's packed projects claim `net10.0` and no other target
  framework.
- No operating system is claimed yet. The CI workflow builds, checks the
  formatting and packs on one runner, and runs no test. The maintainer names
  the claimed operating systems when CI first runs the tests: a change that
  adds a CI job running the tests asks first.

## Package readme

- The package's readme is `src/Graphmatter/README.md`. It is written for
  the package's consumers and packed at the package root. The `README.md`
  at the repository root is for contributors and is not packed.
- The package readme states the package's status, the .NET version it
  requires, its copyright and license, and where its source is. A change
  that makes any of that untrue updates the package readme in the same
  change: a feature that adds to the public surface rewrites the status,
  and a change to the claimed target frameworks rewrites the requirement.
