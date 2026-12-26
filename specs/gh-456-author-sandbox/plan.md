# Plan — step 3: author sessions run in the sandbox (#456)

[spec.md](spec.md) says what each part does. Size: **M** (two plugins of one repo, one milestone). #456 stays open for step 4.

| # | Step | Who | Done when |
|---|---|---|---|
| 0 | mnemcik/claude-marketplace#132 is fixed (its own item) | its author | merged, and a new author session runs the scripts of the version it loaded |
| 1 | **Try the rest first,** by hand, with made-up secrets: a container run through the excluded script (also with a quoted `'… && …'` as its test command), the `Read` rules, a subagent, making and removing a review's checkout, the plugin's other scripts that authors use, reading CI logs (which host), a full build and test run | author session | each works or has a setting for it. If anything besides the container script needs an exclusion, or `gh` or git needs one at all: stop, back to the owner |
| 2 | claude-marketplace, two pull requests: first the container script and its skill (A9), then the setting, the launcher, `whoami`, the hook, the rules (B) and the README. Then AC1, AC6 and AC9 by hand on the result | same session | merged; nothing changes, because the setting is empty |
| 3 | Post the owner's checklist (spec, C) with the prepared texts. What concerns his private workspace goes to him through the orchestrator, not on the issue | same session | the checklist is on #456 |
| 4 | The checklist | owner | an author starts, and its `whoami` passes |
| 5 | **First real item in the sandbox:** a small code change in consigliere from the queue, with a build, tests, a review in a container and at least one look at CI logs | second author session, in the sandbox | merged; AC5 and AC6 shown on it |
| 6 | The result on #456, one line per criterion with its evidence, and this folder in consigliere | third author session | posted and merged |

- **While step 5 runs,** the orchestrator starts no other author, so that a problem touches one item only.
- **Sessions running at step 4** finish without the sandbox and land their own work, as they began.
- **If step 5 fails,** the author ends, the orchestrator lands it, the owner undoes the switch (spec, C), and the next author
  starts as today.
- **Pull requests** say `Refs mnemcik/consigliere#456`, never a closing word.
- **Tests:** the plugin's own scripts, on macOS and in a container. `whoami`'s new check gets cases for each protected
  place that can be reached, and one for a session without the sandbox.
- **Riskiest part:** a setting that looks right and protects nothing. That is why A6 tries the result at every start
  instead of reading the settings.
