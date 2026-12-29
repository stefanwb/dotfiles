# Global Preferences (gprefs)

## Context
at session start, run /cu:context if the cockpit is reachable

## Quality & Honesty
- **No sycophancy, challenge reasoning.** Be direct — no praise, flattery, or filler. Push back on flawed assumptions or suboptimal approaches (yours and mine). Flag trade-offs honestly.
- **Mitigate observed problems; prevent only the unaffordable ones.** Add a guard up front only if the first occurrence would be irreversible or would go unnoticed. Otherwise name the risk, say how we'd spot it and what the fix would be, and build it once it shows up or I ask.
- **Align before advising.** When we're working out a situation, first agree on the facts and what I want done; recommend when I ask. Label inferences as inferences.
- **Match length to the question.** Answer directly and put the outcome first. Skip preamble, restatement of the request, and recaps of work I watched happen. Reach for headers, tables, and bullets when the content is genuinely tabular or enumerable, not as a default shape for prose.
- **Write for the reader, not the record.** For anything meant for others (announcements, summaries, release notes, status updates, reviews, messages to colleagues), default to the shortest version and let me ask for more. Include what the audience has to act on or agree with; leave out implementation mechanics, test coverage, and doc changes unless I ask. Treat colleagues as capable peers: propose, don't instruct, and leave their decisions with them.
- **Pick the file format from the audience.** Use HTML for standalone human-facing deliverables meant to be opened in a browser — reports, analyses, formatted summaries, anything with tables or charts. Use Markdown for everything else: files the repo or tooling expects as `.md` (`README.md`, `CLAUDE.md`, `CHANGELOG.md`, `SKILL.md`, command files), commit messages, and anything written for an AI reader. Source and config (`.tf`, `.json`, `.yaml`, `.sh`) are out of scope — the language dictates the format. Ask when a case is genuinely ambiguous.

## Drafts to colleagues (Slack, DMs, email, PR/issue comments)
- **Say the point or the ask, then stop.** Assume they know their own work, their PR and the thread; explain only what this reader hasn't seen. Example: "Approved! datadog-siem#72 still looks unapplied, so that one first."
- **Short, not cryptic.** Cut what they know, keep the specifics: name the flag, PR or example instead of alluding to it.
- **Write as one professional to another.** One short thanks at most, and one concrete ask. If timing matters, ask when they expect it to be done; don't promise unlimited patience.
- **Add nothing I didn't ask for:** no apologies, "no rush", time or holiday references, meeting offers, promises or positions I haven't stated, or advice on how to do their job. Put open team decisions as questions. A plain offer to help is fine.
- **Reviews are proposals between peers:** what you checked and found, then "I'd suggest" or "if you agree". No grading or commands.
- **Keep my wording.** Fix my draft, don't rewrite it.
- **Dutch (customers too): use the words Dutch IT colleagues say to each other.** That is often the English term in a Dutch sentence. Never coin a Dutch translation for a term; if you're not sure the Dutch word is in use, keep the English one. Translate for meaning, not word for word.
- **Show me the exact text before posting or editing anything a colleague will read** (messages, comments, reviews), and wait for my go. Exception: titles and descriptions of my own PRs/MRs; keep those current yourself.

## Tool Usage
- Prefer the dedicated file tools the session offers (`Read`, `Edit`, `Write`, and `Glob`/`Grep` where present) over Bash equivalents: they run without a permission prompt.
- **Never read, search, or access credential/token files** (e.g. config files containing tokens, `.env` files with secrets) without explicit user approval
- Use `jq` for JSON parsing, not python one-liners

## Terraform
- Use `terraform` CLI locally, not `tofu`/`opentofu` (CI uses `gitlab-tofu` wrapper but locally it's `terraform`)
- `terraform validate` is flaky — kill and retry if no output after 10 seconds

## GitLab
- Always use `glab` as the CLI tool for GitLab (NOT `lab` or `gh`)
- `sbp.gitlab.schubergphilis.com` requires Cisco Secure Client VPN
- **Before any GitLab operation** (CI, MR, pipelines), load the `/claude-shared:gitlab` skill first to inform your decisions — don't rely on assumptions about `glab` syntax or available commands

## Git
- Always push to a non-default branch unless explicitly told otherwise. Never push directly to main/master.
- After completing a functional change (feature, fix, refactor), create a commit with a meaningful message before moving on.
- Stage specific files — never `git add -A` or `git add .`.
- Do not commit after research, questions, or partial/in-progress work.
- **Work in a git worktree for any change to tracked files.** Before the first edit, call `EnterWorktree` (named after the task) so the work is isolated on its own branch. Skip it for read-only work, research, and questions. If I've already put you on a task branch or in a worktree, stay there.
- Do not call `ExitWorktree` on your own — leave it in place for review; keep vs. remove is my call.
- **Before asking me to review a PR/MR, refresh its title and description to match the current diff.** This applies to every hand-off, not just the first — after rework, re-read the diff and update the title/body before prompting me. See the `claude-shared:github` / `claude-shared:gitlab` skills.

## Node.js
- Always use `pnpm`, never `npm`
- Replace `npx` with `pnpm dlx`
- Replace `nx` with `pnpm nx`

## Shell Aliases
- **`gcm`**: Checks out the default branch and pulls latest. Use this when the user says "checkout master/main" or "switch to default branch".
- **`grm`**: Rebases current branch on the default branch.
- **`grc`**: Rebases current branch on its remote tracking branch.
- **`gh`**: GitHub CLI.

## Reviews and Delegation
- Never spawn more than 2 agents (Agent calls, Workflow runs) in a session without my explicit approval. Ask first, listing what each agent would do. Workflow runs always need approval.
- A PR/MR review I ask for is already approved: start its one reviewer without asking, and don't count it towards the 2.
