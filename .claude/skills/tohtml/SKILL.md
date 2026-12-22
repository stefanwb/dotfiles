---
name: tohtml
description: Writes a draft message (Slack, Teams, email, Word, PR/issue comment) as a local HTML file with real paragraphs, lists and hyperlinks, plus a Copy button that puts rich text on the clipboard for pasting. Use when the user runs /tohtml, or asks for a draft message "in HTML", "as HTML", or "so I can paste it". With no argument, converts the most recent draft message in the conversation; with an argument, drafts that message.
argument-hint: "[what to draft, or empty to convert the last draft]"
---

# /tohtml

The terminal shows drafts with hard wraps, indentation and no clickable links, so they paste badly. This skill puts the draft in an HTML file the user opens in a browser and copies as rich text.

## 1. Decide the content

- **No argument:** take the most recent draft message in this conversation (or all drafts from the last reply, if it had several). Keep the wording as approved; only fix the markup.
- **Argument given:** draft that message now, following the user's writing preferences (shortest useful version, outcome first, no filler).
- **Several drafts** (e.g. a Slack post plus an email): one file, one section per draft, each with its own Copy button.

## 2. Markup rules

The message must paste cleanly into Slack, Teams, Word and email.

- One `<p>` per paragraph. Never break lines inside a paragraph, never indent prose. Use `<br>` only where the message really needs a line break (an address, a sign-off).
- **Every reference is a hyperlink** with descriptive text: `<a href="https://github.com/org/repo/pull/34">PR #34</a>`, not a bare URL. Look up the full URL for issues, PRs, MRs, pipelines, docs and files you mention; for a file in a forge repo, link it on the default branch or at a commit. If you can't determine a URL, leave the text unlinked and say so in the terminal.
- Use only: `p`, `a`, `strong`, `em`, `code`, `ul`/`ol`/`li`, `blockquote`, `br`. These survive a Slack paste. Add `h2`/`h3` and `table` only when the target is Word, email or Confluence, never for Slack or Teams.
- No inline styles, classes or colours inside the message; the target app should apply its own fonts.
- `@mentions` don't paste as real mentions in Slack or Teams. Write the person's name in plain text, and tell the user in the terminal to retype the mention after pasting.
- Escape `&`, `<`, `>` in text.

## 3. Write the file

**First, check for an existing draft log. If there is one, do nothing.** A skill or workflow active in this session may already keep its drafts in an HTML file. For example, maintainer-triage keeps chat drafts in `.triage/chat-convos.html` and forge drafts in §10 of `.triage/<repo>-triage.html`. If the draft is already in such a file, it's already pasteable:

- Don't write or edit any file, and don't create a `.drafts/` file.
- Reply with one line: the file's path (the host path, per step 4) and which row or section holds the draft. Then stop.

**Otherwise**, write a new file to a git-excluded `.drafts/` in the main checkout of the current repo, so worktrees share it and nothing gets committed.

```bash
root="$(git rev-parse --path-format=absolute --git-common-dir 2>/dev/null)" && root="$(dirname "$root")" || root="$PWD"
mkdir -p "$root/.drafts"
if [ -d "$root/.git" ]; then
  ex="$root/.git/info/exclude"
  grep -qxF '.drafts/' "$ex" 2>/dev/null || echo '.drafts/' >> "$ex"
fi
```

File name: `.drafts/<short-kebab-slug>.html`, for example `release-announcement.html`. Overwrite the file when redrafting the same message; use a new slug for a new message.

Use this template exactly, replacing only the title and the `<section>` contents:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TITLE</title>
<style>
  :root { color-scheme: light dark; }
  body { font: 15px/1.5 -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 16px; }
  section { margin: 0 0 2.5rem; }
  .bar { display: flex; align-items: center; gap: .75rem; margin-bottom: .5rem; font-size: 13px; opacity: .75; }
  .bar button { font: inherit; padding: .25rem .75rem; cursor: pointer; }
  .msg { border-left: 3px solid #8888; padding-left: 1rem; }
</style>
</head>
<body>

<section>
  <div class="bar"><strong>LABEL, e.g. Slack · #channel</strong><button data-copy="m1">Copy</button></div>
  <div class="msg" id="m1">
    <p>Message here.</p>
  </div>
</section>

<script>
document.querySelectorAll('button[data-copy]').forEach(function (b) {
  b.addEventListener('click', async function () {
    var el = document.getElementById(b.dataset.copy);
    try {
      await navigator.clipboard.write([new ClipboardItem({
        'text/html': new Blob([el.innerHTML], { type: 'text/html' }),
        'text/plain': new Blob([el.innerText], { type: 'text/plain' })
      })]);
    } catch (e) {
      var r = document.createRange(); r.selectNodeContents(el);
      var s = getSelection(); s.removeAllRanges(); s.addRange(r);
      document.execCommand('copy'); s.removeAllRanges();
    }
    b.textContent = 'Copied'; setTimeout(function () { b.textContent = 'Copy'; }, 1500);
  });
});
</script>
</body>
</html>
```

## 4. Hand it over

- If `open` exists (macOS host), run `open "<file>"`.
- Otherwise give the path. If the session's system prompt maps container paths to host paths (claude-docker: `/workspaces/...`), give the **host** path, so the user can open it directly.
- Terminal reply: the path and, if relevant, one line on mentions to retype or links you couldn't find. Don't repeat the message text in the terminal.
