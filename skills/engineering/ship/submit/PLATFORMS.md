# Platforms

Platform-specific resolution for `submit`. Read this file when the main skill reaches platform resolution.

## Tracker and target

Read `docs/agents/issue-tracker.md`; its heading names GitHub, GitLab, or Local Markdown. If the file is missing, use the `origin` hostname: `github.com` is GitHub; `gitlab.com` or a self-hosted GitLab host is GitLab.

Stop when the tracker is neither GitHub nor GitLab:

> This repo has no identifiable GitHub or GitLab tracker, so merging a request cannot close its issues. Run /setup to configure the issue tracker, then run /submit again.

Target `origin` only:

> submit only targets origin. A request against `<remote>` is refused even when named explicitly.

Derive `<owner>/<repo>` from the origin URL once.

## Base branch

Resolve the base (normally the default branch) and confirm it exists on the remote:

```bash
git ls-remote --heads origin "<base>"
```

GitHub default branch (REST works with a fine-grained token, GraphQL does not):

```bash
gh api "repos/<owner>/<repo>" --jq .default_branch
```

GitLab default branch (path-encode the project, e.g. `group%2Fproject`):

```bash
glab api "projects/<encoded-path>" --jq .default_branch
```

Second track: when `develop` also exists on `origin`, report it so the gate asks which base to target:

```bash
git ls-remote --heads origin develop
```

Empty output means no `develop`: base is the default branch and the gate does not ask.

## Issue candidates

Verify every candidate before the gate:

```bash
# GitHub
gh api "repos/<owner>/<repo>/issues/<n>"
# GitLab
glab issue view <n>
```

Drop or correct a reference that does not resolve, and say so.

## Existing request

Check every state before any write:

```bash
# GitHub
gh api "repos/<owner>/<repo>/pulls?head=<owner>:<branch>&state=all&per_page=1&sort=updated&direction=desc" --jq 'if length > 0 then .[0] | {url: .html_url, state, merged} else empty end'
# GitLab
glab mr list --source-branch "<branch>" --state all -F json
```

Empty output means none exists. If one does, print its URL, say whether it is open, merged, or closed, and stop.

## Open the request

GitHub (REST, since `gh pr create` uses GraphQL and a fine-grained token cannot):

```bash
gh api --method POST "repos/<owner>/<repo>/pulls" \
  -f title="<title>" -f head="<branch>" -f base="<base>" \
  -f body="$(cat <body-file>)" \
  --jq .html_url
# add -f draft=true for a draft request
```

GitLab:

```bash
glab mr create --source-branch "<branch>" --target-branch "<base>" --title "<title>" --description-file "<body-file>"
# add --draft for a draft request
```

Print the URL and stop. The tracker closes the issues the user picked, with a closed-by record.