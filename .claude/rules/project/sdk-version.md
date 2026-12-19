# SDK version

- `global.json` pins the .NET SDK to one feature band and rolls forward to
  later patches of it. CI installs the SDK that file names.
- Moving to another band is a deliberate change of its own, never a side
  effect of another change: with warnings treated as errors, a new band can
  fail code that did not change.
