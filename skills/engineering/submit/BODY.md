# Request body

Write the body from the primary sources (the tickets, the spec, the commits), keeping prose brief and without preamble. Write the finished body to a temp file.

```markdown
## Summary

<the smallest view that makes the change clear: a diagram, tree, diff-sketch, or pseudocode>

## Evidence

- **Before:** <failing test run / output / screenshot>
  **After:** <passing test run / output / screenshot>

## Merge Danger

**Door:** <one-way or two-way>
**Blast Radius:** <one word, plus optional ramifications>

## Closes

Closes #3
Closes #4
```

The summary is a picture, not a paragraph: pick the smallest view that carries the point, place each visual next to the short text it supports, and keep only the calls, files, props, and boundaries the reviewer needs.

A one-way door is a destructive or hard-to-reverse change; a two-way door is cheap to roll back.

GitHub and GitLab both read `Closes #<n>` in a request description as a closing reference, and the issues live in the origin project, so bare `#n` is correct. Never invent cross-repo URLs. Omit the `Closes` section when the gate picked no issues.