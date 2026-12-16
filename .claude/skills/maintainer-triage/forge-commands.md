# Forge commands

Reference for the `maintainer-triage` skill. Load the github or gitlab skill first if there is one. Rule and target numbers refer to SKILL.md.

## Inventory

The list commands return 30 items by default, and a limit cuts the list off silently: if a list comes back exactly at its limit, raise the limit and run it again. Narrow the output with `--jq` to the fields the targets need. Full comment and review bodies run to megabytes on a busy repo.

GitHub. Always pass `--limit`:
- `gh issue list --state open --limit 500 --json number,title,createdAt,labels,comments --jq '.[] | {number, title, createdAt, labels: [.labels[].name], comments: (.comments | length)}'`
- `gh pr list --state open --limit 500 --json number,title,isDraft,createdAt,labels,reviews,author,baseRefName --jq '.[] | {number, title, isDraft, createdAt, author: .author.login, baseRefName, labels: [.labels[].name], reviews: [.reviews[] | {author: .author.login, state, submittedAt}]}'`
- `gh label list --limit 200 --json name,description`

GitLab. `glab` has no `--limit`: pass `-P 100 --output json` to `glab issue list`, `glab mr list` and `glab label list`, and page with `-p 2`, `-p 3`… until a page comes back short. Narrow with `--jq` the same way.

To read one item in full: `gh issue view <n> --comments` and `gh pr view <n> --comments`, or `glab issue view` and `glab mr view` with `--comments`.

## Review clock (target 1)

- GitHub: for a PR that went from draft to ready, take the time of the latest `READY_FOR_REVIEW_EVENT` from `gh api graphql` `timelineItems(itemTypes: READY_FOR_REVIEW_EVENT)`. For a PR that was never a draft, use `createdAt`. `gh pr list` has no timeline field.
- GitLab: `glab mr list` returns no reviews. Use `glab api` on the MR's notes (the "marked as ready" system note, and the first non-system note by someone other than the author) and its approvals.
- Bots: `gh pr list` drops the `[bot]` suffix and has no account type, so for each PR the list shows as reviewed, check the reviewers with `gh api repos/{owner}/{repo}/pulls/<n>/reviews --jq '.[] | {login: .user.login, type: .user.type, submitted_at}'`. A `Bot` type is a bot. Machine users with a `User` type, and bot accounts on GitLab, are bots once §2 records them.

## Roles and labels

- Your role on GitHub: `gh repo view --json viewerPermission`.
- Your role on GitLab: `glab api projects/:id/members/all/<your user id>`, which includes roles inherited from the group.
- An issue template that adds `needs-triage`: on GitHub, `labels:` in the template; on GitLab, `/label ~needs-triage` in the description template.

## Posting a review (rules 1 and 2)

Write the payload in the scratchpad, so the posted text is exactly the approved text.

GitHub. `gh pr review` can't pin a commit or place inline comments, so post through the API:

`gh api repos/{owner}/{repo}/pulls/<n>/reviews --method POST --input review.json`

```json
{
  "commit_id": "<full SHA of the reviewed commit>",
  "event": "COMMENT",
  "body": "<overall verdict>",
  "comments": [
    {"path": "src/example.py", "line": 42, "side": "RIGHT", "body": "nit: ..."}
  ]
}
```

`event` is `COMMENT`, `APPROVE` or `REQUEST_CHANGES`. A comment's `line` has to be inside the PR's diff, or the call fails.

GitLab. Post one discussion per point, anchored with a `position`. Take `base_sha`, `start_sha` and `head_sha` from `diff_refs` in `glab api projects/:id/merge_requests/<iid>`:

`glab api projects/:id/merge_requests/<iid>/discussions --method POST --input point.json`

```json
{
  "body": "nit: ...",
  "position": {
    "position_type": "text",
    "base_sha": "...", "start_sha": "...", "head_sha": "...",
    "new_path": "src/example.py", "new_line": 42
  }
}
```

Approve against the reviewed commit with `glab mr approve <iid> --sha <sha>`.
