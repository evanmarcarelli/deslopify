# Learn mode

Learn mode is for people who are newer to building software with agents. It adds a teaching layer to the spec and explains each change as it happens, so the user learns which engineering principle each step applies and why it fits *their* codebase. It never changes what gets built.

## Contents
1. When it's on
2. What it adds to the spec
3. Change notes during execution
4. The lavish view (optional)

---

## 1. When it's on

On when the invocation includes `--learn`, or the user asks for it in words ("explain as you go", "teach me what you're doing", "I'm new to this"). Otherwise off: experienced users get the lean spec. If a prompt reads like the user is new and learn mode is off, offer it once in the hand-off question; don't switch it on silently.

Learn mode works with `--run`: present the teaching spec, then execute with change notes.

## 2. What it adds to the spec

The spec keeps its exact structure. Add only these:

- **Under each Architecture concept**, two short lines:
  - *In plain terms:* what the concept means, in everyday words, using this project's own nouns ("Row Level Security means the database itself checks who is asking before it hands back a booking, instead of trusting the app to filter").
  - *If skipped here:* the concrete thing that would go wrong in this codebase.
- **Under each Decision Record option**, one line translating its reversibility ("Hard: once real shops are stored this way, changing it means moving every row").
- **A "Words used here" list** after Open Questions: up to 8 terms that appear in this spec and that a newcomer may not know, one line each. Pull domain terms from the project profile's teaching notes when there is one. Skip anything the spec doesn't use.

Explain the principle, not the syntax. A newcomer gets more from "this keeps the payment logic in one place so a bug is fixed once" than from what a TypeScript generic is.

## 3. Change notes during execution

After each Execution step finishes — not batched at the end — post a change note:

```markdown
**Step <N> — <Verb> <what>**
- **Changed:** `path/to/file` — <what changed, one line>; for a step that changes no files (measuring, investigating), "Learned:" and what it showed
- **Principle:** <Concept from concepts.md> — <plain-language meaning, one line>
- **Why here:** <the codebase-specific reason this was the right move>
- **Best practice:** <rule and its source skill or doc, or "(general practice — no vetted source loaded)">
- **Check it yourself:** <one thing the user can look at or run to see it working>
```

Rules for change notes:
- Describe only what the diff actually shows. If a principle was planned but not applied, say so rather than claiming it.
- Keep each note to these five lines. Learning comes from seeing one principle tied to one real change, repeated across steps.
- When you spot a better practice that is **in scope**, recommend it in the note and wait for a yes before applying it. When it's **out of scope**, list it under "Adjacent findings" in the final summary; don't fix it.
- End the run with a three-line recap: the principles used, the one most worth remembering, and where in the code to see it.

## 4. The lavish view (optional)

[lavish-axi](https://github.com/kunchenguid/lavish-axi) (MIT, third-party) opens an HTML page in the user's browser where they can click any part of it and send a question or change request back to you. In learn mode it turns the spec and change notes into a page the user can point at ("why this?"), which suits newcomers better than a wall of Markdown.

### Pinned command

Every lavish command runs as:

```bash
LAVISH_AXI_TELEMETRY=0 LAVISH_AXI_HOST=127.0.0.1 npx -y lavish-axi@0.1.100 <args>
```

- `@0.1.100` pins the version checked on 2026-12-16; `npx -y lavish-axi` alone would fetch whatever is newest every time. Upgrade by editing this file after reading the project's changelog.
- `LAVISH_AXI_TELEMETRY=0` turns off its anonymous usage counts.
- `LAVISH_AXI_HOST=127.0.0.1` keeps the review server on this machine. Without it, lavish also listens on the user's Tailscale network, where other devices can open the page with no login.
- When lavish prints a follow-up command starting with `lavish-axi`, run it through this same pinned form.

### Never run

- `share` — it publishes the page to a third-party host, public by default.
- `update`, `setup hooks`, `setup plugin` — they change the user's install or agent config.
- Any setting that widens access: `LAVISH_AXI_ALLOWED_HOSTS`, `LAVISH_AXI_PUBLIC_URL`, `LAVISH_AXI_DISCOVER_ALL_INTERFACES`.

### Steps

1. **Ask first, once per session, before presenting the spec.** The first use downloads and runs third-party code. Ask: "Open this in lavish? It downloads lavish-axi 0.1.100 from npm and runs it on this machine only." This is separate from the hand-off question (run or adjust), which still comes after the spec. If the user declines, or `npx` isn't available, use Markdown in chat and say so in one line.
2. **Check for a running server** with the pinned command and no arguments, which lists current sessions. Remember whether one was already running.
3. **Read its guidance** before writing HTML: `playbook plan` and `playbook explanation`, plus `playbook diagram` if you draw the data flow and `playbook comparison` for a Decision Record. Run `design` and match the project's own look where it has one.
4. **Write the page** outside the repo so recon stays side-effect-free: `$TMPDIR/deslopify/<repo-name>-<short-kebab-name>.html`. Save into the repo only if the user asks. Page content:
   - The spec, with each Architecture concept as a card carrying its *In plain terms* and *If skipped here* lines.
   - The data flow as a diagram.
   - Each Decision Record as a side-by-side comparison.
   - An empty "Changes" section that execution fills in.
   - The "Words used here" list.
5. **Open it** with `<file>`, then `poll <file>` to collect the user's notes. Answer questions with `reply <file> --agent-reply "..."` and update the page when a note changes the spec. The hand-off question (run or adjust) is asked here too.
6. **During execution,** append each change note to the "Changes" section as its step finishes, so the open page updates while the work runs. Poll again only when you stop at a **[blocking]** question or finish.
7. **Finish** with `end <file>`. If no lavish server was running before step 2, run `stop` as well.
