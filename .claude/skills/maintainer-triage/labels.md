# Labels and issue statuses

Reference for the `maintainer-triage` skill. §N means a section of the working file. Rule and target numbers refer to SKILL.md.

Triage includes labelling. Labels put what each item waits on onto the forge, where the whole team can see it. They are also the shared state when more than one person, session or tool triages the same project: the working file stays private, so anything the others need to know goes on the forge. Where the project has its own convention, `needs-triage` and the state labels below mean its equivalents recorded in §2.

- **Adopt the existing convention.** Read the label list, CONTRIBUTING and how labels are actually used on open and recently closed items. Record the convention in §2, including which label marks "not triaged yet" and which matches each waits-on state, and follow it as-is. Don't rename labels or add new ones on the side. If a waits-on state has no matching label, record the gap in §2 and propose only the missing label as a §3 decision, named in the convention's style.
- **No convention?** That is the case when only the forge defaults exist, or labels are used inconsistently. Propose this set as a §3 decision: it changes how the team works, so it needs team consent. It has `needs-triage` plus one state label per waits-on state (see Goals, target 2):

  | Waits on | Label |
  |---|---|
  | not triaged yet | `needs-triage` |
  | `team consent` | `needs-consent` |
  | `@name: <question>` | `needs-info` |
  | `maintainer` | `needs-maintainer` |
  | `ready` | `ready` |
  | `backlog` | `backlog` |

  `needs-maintainer` names a role, not a person. Include an issue-template change in the proposal that adds `needs-triage` to new issues (syntax in forge-commands.md). The proposal describes the template change; a team member makes it through a normal PR (rule 9). Don't propose type, priority or area labels unless the team asks for them. Create the labels only after consent and the maintainer's approval of the exact names and descriptions. Until then, leave the proposed column in §6 empty.
- **GitHub issue statuses.** GitHub issues can have a status: `Draft`, `Backlog`, `Todo`, `In progress` or `In review` while open, `Done`, `Not planned` or `Duplicate` once closed. The feature is in public preview, so check that the repo has it (forge-commands.md). Without it, and on GitLab, use the labels alone. A project's own convention still wins.
  - **`Todo` replaces the `ready` label on issues.** An agreed issue gets status `Todo` and no state label, in the same draft that removes its old label. If the status is already `In progress` or `In review`, only remove the label. PRs have no status, so a PR without an issue keeps using `ready`.
  - **The other states keep their label.** No status says what an issue waits on. `backlog` keeps its label too: every new issue starts in `Backlog`, so that status doesn't show that anyone chose it.
  - **The label wins over the status.** GitHub moves statuses by itself: assigning someone moves `Backlog` to `Todo`, and linking a PR moves the issue to `In progress` or `In review`. So a status is not proof of agreement. An issue without a label that reached `Todo` or later without a verdict in §6 still needs one: read its thread first.
  - **Started, not agreed.** An issue that is `In progress` or `In review` but still has `needs-triage` or another `needs-*` state label is being built before it was agreed. Report it in the Targets line and propose one action. A `backlog` label on a started issue is probably out of date: propose removing it.
  - **When `ready` no longer holds,** add the new state label, and set `Todo` back to `Backlog` in the same draft.
  - **Leave `Draft` to the author.** It says the text isn't finished. The issue still gets its label like any other.
- **What gets a label.** Label the issue, not its PRs. Label a PR only when it has no issue, and give it its own §6 row. A §3 decision with no forge item gets no label; if the team needs to see it, propose opening an issue.
- **Exactly one state label per open item.** Every open issue, and every PR without an issue, has exactly one state label or `needs-triage`, except an issue whose status stands in for `ready`. Other labels from the project's convention (type, area) stay as they are, and where the convention differs from this rule, the convention wins. A verdict replaces `needs-triage` with the state label. When the state changes, propose swapping the label. When you propose closing an item, remove its label in the same draft.
- **Backfill at each inventory, once the labels exist on the forge.** Templates miss issues opened through the API or by bots, and PRs. Draft `needs-triage` for any open issue, or PR without an issue, that has neither `needs-triage` nor a state label nor a status of `Todo` or later, unless §6 already has a verdict for it; then propose its state label or status instead.
- **Someone else changed a label or status?** Treat it as evidence that the state changed: update §6, and don't propose reverting it. Ask the maintainer if the reason isn't clear.
- **Check the role** before drafting label changes. Applying labels or setting a status needs at least Triage on GitHub, or Reporter on GitLab. Creating labels needs Write on GitHub. The check is in forge-commands.md.
- **Rule 4 applies.** Apply a state label or status only when the forge thread shows that state, not because of something said in chat.
