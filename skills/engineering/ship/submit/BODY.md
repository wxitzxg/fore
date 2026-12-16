# Request body

Write the body from the primary sources (the tickets, the spec, the commits), keeping prose brief and without preamble. Write the finished body to a temp file.

```markdown
`Type: <feat|fix|refactor|...> | Track: <base|develop> | Repos: <repo or repos>`

## Summary

<the smallest view that makes the change clear: a diagram, tree, diff-sketch, or pseudocode>

## Verification

- **Before:** <failing test run / output / screenshot>
  **After:** <passing test run / output / screenshot>
- **Reviewer check:** <how the reviewer verifies it: the command to run, the page to visit, the integration baseline to build>

## Merge Danger

**Door:** <one-way or two-way>
**Blast Radius:** <one word, plus optional ramifications>

## Closes

Closes #3
Closes #4
```

The metadata line sits above the first heading: the type follows the commit convention, the track is the gate's Base answer, and Repos lists every repository the change touches (one name, or several for a cross-repo change).

The summary is a picture, not a paragraph: place each visual next to the short text it supports, and keep only what the reviewer needs.

Verification replaces author-only proof with reviewer guidance: the before/after pair shows the change works, and the reviewer check tells the reviewer how to see it themselves. When there is no CI, the reviewer check is the only verification the reviewer gets; write the exact command or page. When a track uses an integration baseline (for example `build.sh --ref develop`), that baseline is the reviewer check.

A one-way door is a destructive or hard-to-reverse change; a two-way door is cheap to roll back.

GitHub and GitLab both read `Closes #<n>` in a request description as a closing reference, and the issues live in the origin project, so bare `#n` is correct. Never invent cross-repo URLs. Omit the `Closes` section when the gate picked no issues.
