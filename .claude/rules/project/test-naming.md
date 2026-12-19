---
paths:
  - "test/**/*.cs"
---

# Naming in test projects

- A test method is named `Should_ExpectedOutcome_When_Scenario` and takes no
  `Async` suffix, whether or not it is declared `async`. This is an exception
  to the coding standards' suffix for async methods.
- Any other async method or local function in a test project takes the
  suffix. The build checks it on a local function alone. Naming rules cannot
  tell a test method from another method, whatever its accessibility, so on
  a method that is not a test the suffix is left to review.
