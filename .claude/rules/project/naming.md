---
paths:
  - "**/*.cs"
---

# Naming

- A thread-static field is named with the `t_` prefix, as Microsoft's
  conventions say. The naming rules in `.editorconfig` cannot see the
  field's attribute and ask for `s_`, so its declaration suppresses
  `IDE1006` and states why.
