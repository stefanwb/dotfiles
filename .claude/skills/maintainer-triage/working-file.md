# The working file, the chat tracker and cleanup

Reference for the `maintainer-triage` skill. §N means a section of the working file. Rule, target and Method numbers refer to SKILL.md.

## First session

If `.triage/` has no working file yet:
1. Add `.triage/` to the exclude file (rule 8).
2. Create `.triage/<repo>-triage.html` (use another topic name only if the maintainer names a batch) and `.triage/chat-convos.html`.
3. Give each section a stable `<h2 id="sN">`, and give the Notes textarea and any checkboxes stable ids and localStorage keys. Keep those ids unchanged on every rewrite, or the maintainer's Notes vanish silently.
4. Run Method steps 1 and 2, write §5 with the target baseline, and propose a next step.

## `.triage/<repo>-triage.html`: the working file

Sections, in this order:

1. **Directives.** Every rule the maintainer has given in this triage, dated and in their words where possible. Add each one as soon as it is given. When a new directive conflicts with an old one, replace the old one and confirm the change with the maintainer.
2. **Project direction and context.** Vision, scope, founding decisions, who's who (roles, permissions, who merges what), and the label convention.
3. **Open decisions.** One row per question still to decide: the date raised and its source, what it waits on, and your recommendation.
4. **Posted so far.** Every write action: date, where, link, one-line gist.
5. **Next step / current state.** The Targets line first, then what each item waits on. Keep it under about 20 lines. A fresh session reads this first.
6. **Issues → PRs.** Columns: issue, verdict, waits on, since (date), label or status (current → proposed; clear the proposed part once posted), linked PRs.
7. **PR stack state.** Stacks, replaced PRs and dependencies (including other repos). For each PR: the ready-for-review date, the first review date and reviewer, the head commit, CI state, and open tasks.
8. **Points to raise.** Points for the team or a named colleague that aren't drafted yet, and the small finds waiting for a batch (rule 9).
9. **Reviews.** Your review notes per open PR, for its current head commit: what you verified and how (tests run, merge check), and what you chose not to raise and why. The posted text doesn't carry this, and a re-review needs it. Archive a PR's notes when it merges or closes.
10. **Drafts.** Numbered drafts, each naming its target, event and commit, with a status: draft or approved. Once a draft is posted, delete its body. The forge holds the real text, and the §4 row with its gist and link is the record. Keep a dropped draft's body only if it may be revived.
11. **Corrections.** One line per claim that turned out wrong (rule 7).
12. **Notes (browser-only, last).** A textarea saved to `localStorage` for the maintainer's own notes; checkboxes can persist the same way. You can't see localStorage, so ask for the Notes once per session. If the Notes and the written status disagree, the written status (§5, §10, the tracker) wins; raise the conflict with the maintainer.

## `.triage/chat-convos.html`: the chat tracker

Columns: `# | Drafted | Sent | To | About | Message | Status | Answered | Answer`.
- Rows are numbered and **never renumbered**.
- Track only the threads the maintainer asks you to track. When a §3 decision waits on a chat answer, link the tracker row, or ask whether to track it.
- Status goes draft → sent (the maintainer sent it) → answered (the reply is recorded in Answer).
- Once a thread is resolved, or has moved to the forge, remove it or mark it as moved, as the maintainer prefers.

## Cleanup

The working file grows with every session, and a stale line gets read as current. Propose a cleanup when the maintainer asks, when the file passes about 400 lines, or when §5 holds dated updates older than the current state. Show what will move or change, then do it once they agree. Steps:
1. **Archive only what exists nowhere else.** Posted draft bodies are deleted, not archived: the forge has them. Move these into `.triage/<repo>-archive.html`, newest first:
   - rows for closed issues and merged or closed PRs from §6, §7 and §9;
   - superseded review notes;
   - decided or dropped §3 rows;
   - old dated updates from §5.
2. **Re-verify what stays.** Check every remaining §3, §6 and §7 row against live forge state, labels and statuses included. Fix stale claims in place, with a §11 line where a claim was wrong.
3. **Refresh §5** with the Targets line and the current waits.
4. **Chat tracker.** Remove or mark the resolved threads, as the maintainer prefers.
5. **Local git leftovers.** List scratch worktrees and review branches whose PRs are merged or closed. Run `git worktree prune` for missing worktrees, and ask before deleting any branch.
6. **Small finds.** Draft the batch hand-off for what §8 has collected (rule 9).
