---
description: "Claim GitHub issues for the developer running this agent before working on them. Won't take an issue assigned to someone else unless the developer confirms. Runs automatically before /speckit-specify, and can be run by hand to pick up an issue."
---

## User Input

```text
$ARGUMENTS
```

The issues to claim: `#N`, `issue N`, `GH-N`, `owner/repo#N` or an issue URL. When this runs as a hook before `/speckit-specify`, take them from the feature description the developer gave `/speckit-specify` instead. If there are none, say "no issues to claim" and return.

## The rule

An agent works on a GitHub issue only once that issue is assigned to the developer running the agent (`@me`, whoever `gh` is signed in as). It never takes an issue assigned to another developer unless the developer running it confirms:

| The issue is | Do this |
|---|---|
| closed | Tell the developer, and don't claim or work on it unless they ask again. |
| unassigned | Assign it to the developer and go ahead. |
| assigned to the developer (alone or with others) | Nothing to change. Go ahead. |
| assigned to someone else | **Stop and ask.** Say who it is assigned to, and ask the developer whether to take it over. If they confirm, replace the assignees with the developer, then go ahead. If not, leave the issue alone and don't work on it. |

Ask about each such issue by name (number, title, current assignees). Never take one over because the developer confirmed a different one.

## Outline

### 1. Resolve the repository

Run `git config --get remote.origin.url`. If the host contains `github.com` (SSH aliases such as `github.com-djs` count), take `OWNER/REPO` from the path, without `.git`. Pass `--repo OWNER/REPO` on every `gh` call; for an `owner/repo#N` reference, pass that repository instead. If the remote isn't on GitHub, or `gh auth status` fails, say that the issues can't be checked or claimed, and ask the developer whether to go ahead without claiming them.

### 2. Check each issue

Run `gh issue view N --repo OWNER/REPO --json number,title,state,assignees,url` and `gh api user --jq .login` (the developer's login). Drop a reference that is a pull request or doesn't exist, and say so.

### 3. Claim

Apply the rule above:

- Assign an unassigned issue: `gh issue edit N --repo OWNER/REPO --add-assignee @me`.
- Take over a confirmed issue: `gh issue edit N --repo OWNER/REPO --remove-assignee <login>,<login> --add-assignee @me`, removing every current assignee.

If a `gh` call fails, report it and don't work on that issue.

### 4. Hand back

Report each issue: claimed, already the developer's, taken over from whom, or left alone and why.

- **Before `/speckit-specify`**: the specification must leave out every issue that was left alone. Say which ones, so they aren't specified, recorded or built in this feature. If none of the issues can be claimed, ask the developer whether to go on with the specification at all.
- **By hand**: carry on with the work the developer asked for on the claimed issues. For an issue made by `/speckit-issuelinks-storiestoissues` (its body starts with `<!-- speckit-story:`), follow its **Picking this up** section from step 2.
