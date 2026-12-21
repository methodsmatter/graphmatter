# Toolchain

## SDK version

- `global.json` pins the .NET SDK to one feature band and rolls forward to
  later patches of it. CI installs the SDK that file names.
- Moving to another band is a deliberate change of its own, never a side
  effect of another change: with warnings treated as errors, a new band can
  fail code that did not change.

## Testing stack

- Test projects use xUnit v3 (the `xunit.v3` package) as their test
  framework. It runs on Microsoft Testing Platform, which `global.json`
  selects as the runner for `dotnet test`.
- Property-based tests use CsCheck. Every unit-test project references it
  from the change that creates the project, so writing a property test never
  needs a package added.
- A property test generates the same inputs on every run and on every
  machine: the testing rule's demand that unit tests be deterministic covers
  generated inputs too. How CsCheck is configured to do that is settled by
  the first change that writes a property test, which records it here.
