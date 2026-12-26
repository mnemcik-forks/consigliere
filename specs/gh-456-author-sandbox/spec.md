# Spec — step 3: author sessions run in the sandbox (#456)

Step 3 of the four agreed on #456. The reasons are in the [analysis](../gh-456-session-identity/analysis.md), the facts
in the [trial's results](../gh-456-session-identity/trial.md) (T13 to T18) and in "Tried for this spec" below. Step 2 is
[done](https://github.com/mnemcik/consigliere/issues/456#issuecomment-8103251521). [plan.md](plan.md) has the order of
work. Written against consigliere `b65da59`, `pr-workflow` 0.27.0 and Claude Code 2.1.358 on macOS 27.3.

**In short.** The launcher starts every author in Claude Code's strict sandbox. The commands of that session can't read
the owner's sign-ins, the SSH agent or any App's key, and its Read tool is denied the same places. At its start the
author tries to reach each of them and stops if one attempt succeeds. An author no longer pushes to the owner's
workspace: it commits there, and the orchestrator lands that. One new setting switches all of this on and off.

**What this step doesn't give.** It holds against mistakes and misled sessions. It isn't a wall ("Known gaps").

## Terms

- **The launcher:** `pr-session`. **The identity:** what step 2 built (`pr-identity`, seven settings).
- **The workspace:** the folder an author starts in, a private repo of the owner's. **The clone:** the author's checkout
  of the repo it works on.
- **Outside:** not in the sandbox. Hooks, the token helper, the launcher and the maintainer side run outside.
- **The protected places:** the list in A3.

## Tried for this spec

On 2026-12-26, in short test sessions with the strict sandbox, no user settings and throwaway folders. A key was made up;
of the owner's own sign-ins only "found" or "not found" was recorded, never a value.

| Tried from inside | Result |
|---|---|
| Finding and reading `gh`'s and git's saved sign-ins in the Mac's keychain | works, as in T13 |
| **The same, with `~/Library/Keychains` in `sandbox.filesystem.denyRead`** | **refused:** "The specified item could not be found in the keychain". `gh auth token` and git's keychain helper give nothing either |
| `gh` and git over HTTPS with that rule | reach GitHub, no exclusion needed |
| The SSH agent; `~/.ssh`; the tmux server; `launchctl` | refused, without a setting for it |
| Starting an app with `open`, which could then read a protected file outside | refused; the same app, started from outside, read the file |
| Reading, linking or moving a protected made-up file | refused |
| A script on the sandbox's exclusion list, called alone | runs outside, as meant |
| **The same script with a variable in front, after an `export`, in a chain, in a pipe, or with a command substitution (`$(…)`) in its arguments** | **the whole call stays in the sandbox**, so nothing gets out next to it |
| `cg session set-context`, a commit in a workspace worktree, `cg session release` | work |
| `cg worktree land` | works, **but fails when someone else's commit changed the workspace's `.claude/` files**: the sandbox never lets a command write `.claude/` settings, hooks, skills or commands at the top of a working folder |
| `cg worktree remove` | refused |

So **neither of the two points that would have come back to the owner does**: the keychain can be closed (T13), and `gh`
and git need no exclusion (decision 5).

None of the four repos has a `.claude/` folder at its top, so an author's clone isn't affected.

## A. The sandbox (`pr-workflow` plugin)

**A1. One new setting,** `author_sandbox`: empty (off, the default) or the absolute path of the owner's **sandbox
file**. It is optional in a profile and follows the rules of the identity's settings: read by the scripts themselves,
never passed or changed by an agent. It needs the identity to be configured; alone, it refuses the start of an author.
With it empty, everything behaves as in 0.27.0.

**A2. The sandbox file** is JSON and can only add what a machine needs. Any other key refuses the start:

| Key | Adds |
|---|---|
| `hosts` | hosts that commands may reach, besides GitHub's |
| `write` | folders that commands may write, such as Go's build cache |
| `local_ports` | `true` lets tests start a local web server |
| `protect` | more protected places |

It must be the owner's and writable by nobody else, like a profile. The launcher also denies the author's tools to edit
it.

**A3. The protected places.** The launcher works them out at each start:

- the Mac's keychain folder;
- every key file that the plugin's settings name: the gate App's and the two author Apps'. The maintainer App's joins by
  itself once step 4 gives it a setting;
- the owner's `gh` folder, `~/.ssh`, `~/.netrc`, `~/.git-credentials` and git's `credentials` file in the config folder;
- `protect` from A2.

Each is denied twice: to commands (the sandbox) and to the Read tool (a `Read` deny rule), under the path as written and
the real one behind a link. The profiles folder isn't one of them: it names key files but holds no key, and `whoami` has
to read it. Commands can't write there.

**A4. The settings the launcher passes** to an author, on the command line, where only settings managed for the whole
machine can override them:

- `sandbox.enabled` and `sandbox.failIfUnavailable` on, `sandbox.allowUnsandboxedCommands` off. Without a working
  sandbox no author starts (T18);
- `sandbox.enableWeakerNetworkIsolation` on, for `gh` (T14, accepted with the trial);
- the hosts `github.com`, `api.github.com`, the one GitHub serves CI logs from (plan, step 1) and `hosts`, with
  `sandbox.network.strictAllowlist` on, so that no question about a host waits in a window nobody watches;
- one exclusion: the container script of the `independent-review` plugin (T16, A9), by the exact path of the installed
  version, from `claude plugin list --json`. If the plugin is missing, off, listed twice or older than the version with A9's changes,
  no author starts. A pattern with a wildcard in the path would also match a script that the session wrote itself. An allow rule
  for the same path keeps it from waiting at a prompt. Otherwise the permission mode stays as it is.

`SSH_AUTH_SOCK` and the 1Password variables (`OP_SERVICE_ACCOUNT_TOKEN`, `OP_CONNECT_TOKEN`, `OP_SESSION_…`) are removed
from the session's environment.

**A5. Settings that would loosen it.** Claude Code adds up lists from all settings files, so an exclusion in the owner's
own settings would apply to authors too. Some permission rules add to the sandbox as well. The launcher therefore
refuses to start an author when the user settings or the start folder's have a `sandbox` block, whatever is in it, an
allow rule for `Edit` or `WebFetch`, or `additionalDirectories`. The message names the file and the entry. It is strict on
purpose: a list of the harmless ones would never be complete.

**A6. The author checks the result, not the settings.** `pr-identity whoami`, which an author already runs at its start
and after a compaction, also tries, when `author_sandbox` is filled in:

- to open each protected place,
- to reach the SSH agent, at its usual places too,
- to write into the plugin's state folder, which only a command outside the sandbox can.

If any of it works, `whoami` fails and names it, and the author stops as step 2's rule B1 says. From inside, a place that
is denied and one that doesn't exist can look the same, so the launcher checks before the start that it can itself read
each App key, and `whoami` prints how many places it tried.

**A7. An author started by hand** uses the command that `pr-session --print` prints. A plain `pr-identity run --
claude` has no sandbox, and `whoami` then stops it.

**A8. Who isn't affected:** the intake, the orchestrator and all other sessions. They stay on the owner's sign-in until
step 4.

**A9. The container script** (`independent-review`) is the only thing an author runs outside, so it changes in three ways:

- It takes as options what the skill passes in variables today (name prefix, scratch folder, cache key, time limit). With
  variables in front the exclusion doesn't match.
- It gets a clean-up call that removes the containers of one run. It takes only a complete run prefix as the skill makes
  it (`ir-ct-<runid>-`), so that a short one can't hit other runs' containers. Today the skill calls Podman itself for
  that, which the sandbox refuses.
- It refuses a value that starts with a dash, which Podman could take for an option of its own, and a folder without a
  `.git` (folder or file) at its top. It copies the folder it is given, so today it would copy the keychain folder too. The protected
  places aren't checkouts, and an author can't make one there.

The skill calls it alone, one call per command. The variables keep working for everyone else.

## B. The rules

B1 to B4 apply only when `author_sandbox` is filled in; the skills read that setting as they read `author_login`.

- **B1. An author commits in the workspace and stops there.** Its end step is the workspace's own, without landing or
  removing the worktree. (`pr-author`: the end step is what the workspace's first message says for a sandboxed author.)
- **B2. The orchestrator lands it.** After an author's `DONE` it lands the author's worktree and removes it, with the
  workspace's commands, started from the main checkout: it never runs a script from the author's worktree. If landing
  stops on a conflict, it resolves it there, or tells the owner and leaves the worktree.
  An author that ended early is handled the same way.
- **B3. Clones are made before the start.** `pr-identity checkout` needs the keys, so inside the sandbox it is refused. An
  item that spans two repos gets both clones from the orchestrator at the start. A clone that turns out to be missing is
  a message to the orchestrator, and the author ends early if it can't go on without.
- **B4. A refused command** is reported, never worked round. If the work needs a host or a folder that isn't allowed, the
  author asks on the item, naming it. The owner adds it to the sandbox file, and it applies to authors started after that.
- **B5. `TestMoveKeepsSetgid`** fails in the sandbox and runs in CI, as decided.
- **B6. Documentation:** the plugin's README gets the setting, the sandbox file, how to switch off, and the known gaps.

## Known gaps

They go into the README. The first two were accepted with decision 5; the fifth is question 2.

1. **The container script** runs outside. A9 stops it from copying a protected place by mistake. A session that sets out
   to can still get a protected file through it, for example by swapping a folder for a link while it runs.
2. **Hooks and local tools** run outside. A command of an author can't change the workspace's hooks, the plugin's or
   git's; its Edit tool is held back only by Claude Code's own protection.
3. **What an author wrote is handled outside.** The orchestrator runs git and the landing on a worktree that the author
   could write to, with the owner's sign-in. That is so today; B2 keeps it to the workspace's own commands.
4. **Other sessions** on the machine aren't in the sandbox. That an author doesn't ask one to do something for it stays
   a rule.
5. **A full start** gives an author the browser, in which the owner may be signed in to GitHub.
6. **Data can still leave** through the allowed hosts, and through the service that `enableWeakerNetworkIsolation` opens.
7. The keychain rule rests on how macOS works today. A6 tries it at every start, so a change shows at once.

## C. What only the owner does

Nothing here is due before the agreement. The implementing session posts it as a checklist, one step at a time, with
exact values and how to see that each step worked.

1. **Update both plugins,** `pr-workflow` and `independent-review`, then restart the orchestrator and the intake.
2. **Save the sandbox file.** The session prepares its content from T17's list; he copies it to its place.
3. **Change two texts of his workspace:** what it tells authors about the end step (B1) and the orchestrator about
   landing (B2). The session prepares both.
4. **Change the `end_check` setting,** if it requires that an author's worktree is gone: from now on it is there until
   the orchestrator has landed it. For an author the check becomes "everything is committed"; for an orchestrator it stays
   as strict as it is. The plugin's hook passes the role to the command for this. The session prepares the line.
5. **Look at his own settings** for the entries that A5 names. "Don't ask again" on an edit or a web prompt can add one,
   and then no author starts. The session gives him one command that lists them.
6. **Look for other copies of the keys:** none in the downloads folder, the bin or a synced folder. The copy in the
   password manager stays; it asks him before a session can read it.
7. **Fill in `author_sandbox`.**

No sign-in has to be moved or signed out, and there is no deploy key to make.

**To undo it:** let the running authors end and the orchestrator land them, or end them early. Then empty
`author_sandbox` and put back the texts of steps 3 and 4. An author that is still running can't land its own work.

## Acceptance criteria

- **AC1.** WHEN a command of an author opens a protected place, by `cat`, a program or git's and `gh`'s own ways to a
  saved sign-in, THEN it is refused; also in a subagent, and when the command asks to run outside the sandbox. WHEN the
  Read tool opens it, THEN that is refused too.
- **AC2.** WHEN the sandbox isn't available, THEN no author starts.
- **AC3.** WHEN a protected place can be reached, or the session isn't in the sandbox although `author_sandbox` is
  filled in, THEN `whoami` fails and names it.
- **AC4.** WHEN the user settings or the start folder's have an entry that A5 names, the sandbox file has an unknown key
  or is writable by others, a key can't be read by the launcher, the identity isn't configured, or `independent-review`
  is missing, off or too old, THEN the launcher starts no author and says why.
- **AC5.** WHEN an author carries an item from the claim to the merge, THEN `gh`, git, the build, the tests (B5 apart),
  a review with its container run, and reading CI logs all work with the settings of A4 and the sandbox file.
- **AC6.** WHEN an author ends, THEN its commits in the workspace are landed and its worktree is gone after the
  orchestrator's step, also when someone else's commit changed the workspace's `.claude/` files meanwhile.
- **AC7.** WHEN `author_sandbox` is empty, THEN every script and rule behaves as in 0.27.0, and the container script takes
  its variables as before.
- **AC8.** WHEN an intake or an orchestrator starts, THEN nothing in its start has changed.
- **AC9.** WHEN the container script is called with a variable in front, in a chain or in a pipe, THEN it runs in the
  sandbox. WHEN one of its values starts with a dash, its folder is no checkout, or the clean-up's prefix
  isn't a complete one, THEN it refuses.
- **AC10.** WHEN an orchestrator ends with work that isn't landed, THEN the `DONE` gate refuses it as today.
- **AC11.** No key, sign-in, location of a key or detail of the owner's workspace is in a public repo, issue, pull request
  or run log.

AC2, AC3, AC4, AC7, AC8, AC10 and the second half of AC9 get tests like the plugin's others. AC1 and the rest of AC9 are
tried by hand on the finished launcher with made-up secrets, and for the keychain with "found" or "not found" only. AC5
is shown on the first real item, AC6 there and in a throwaway workspace where someone else's change is made on purpose.
This step covers criterion 6 of
the analysis, and criterion 12 for authors: they no longer push there at all.

## Not in this step

The maintainer side's identity, protection for admins and removing the owner's sign-in (step 4). A separate
operating-system user: not needed after these results. The sandbox for other sessions.

## Related issues

Searched on 2026-12-26 in the four repos, no other tracker: the titles of all open issues and of those closed since
2026-09-27, and a text search over issues and pull requests for 14 terms (among them "sandbox", "keychain",
"credentials", "deploy key", "SSH agent", "end_check", "podman" and "TMPDIR").

| Issue | In common | What happens to it |
|---|---|---|
| mnemcik/claude-marketplace#132, open: a role session can run an older version of the plugin's scripts | an older `pr-identity` would pass `whoami` without A6's check, and say nothing | own item, but **it has to be fixed first** |
| mnemcik/claude-marketplace#83, open: no checkout for a second repo | in the sandbox an author can't make one itself | own item; B3 makes it more pressing |
| mnemcik/claude-marketplace#117, open: which sessions belong to a run | also changes the launcher; B2 needs to know which worktree is an ended author's | own item; until then the window's name tells, as today. Whichever lands second takes in the other's change |
| mnemcik/claude-marketplace#134, open: `pr-fork-runs check` waits for a job that isn't required | another script of the plugin | own item; nothing in common with the sandbox |
| mnemcik/claude-marketplace#67, open: finished branches and checkouts stay | B2 removes an author's worktree in the workspace | own item; the clones stay with it |
| mnemcik/claude-marketplace#119, open: a reviewer's container can fill the disk | the one command outside the sandbox | own item; the sandbox doesn't limit it either |
| mnemcik/claude-marketplace#14, open: the container script's dependencies | the same script | own item; A9 changes the same script, so whichever lands second takes in the other's change |
| mnemcik/claude-marketplace#99, open: a running session isn't told of an update | the switch needs restarts | own item; C1 has them |
| mnemcik/claude-marketplace#6, open: one session in both roles | an author can't get at the gate's key | stays open, as the analysis says |
| mnemcik/cg-extensions#45, open: the workflow as an extension | takes over the launcher | own item; it takes over this too |
| mnemcik/claude-marketplace#90, open: leftover containers are removed by hand | A9's clean-up call | own item; that call gives it the command, its rule for whose containers may go stays there |
| #500, closed: git hook scripts in the sandbox | needed a temporary folder that the sandbox refuses | its fix is used: no entry for that folder |
| #255, closed: the gate's App | accepted that a session can read the gate's key (decision 8) | replaced for authors by A3; for the maintainer side it stays |

## Questions for the owner

- **Q1. Who lands an author's commits in your workspace?** The analysis planned a deploy key, so that the author pushes
  itself. The test shows that this fails whenever someone else changed the workspace's `.claude/` files. *Proposed: the
  orchestrator lands them and removes the worktree. It needs no key and you have one thing less to set up. The catch: if
  no orchestrator runs, they wait until one does or you land them.*
- **Q2. An author with a full start has the browser.** If you are signed in to GitHub there, it could act as you.
  *Proposed: accept it, because an author gets a full start only after your yes for that item, and the question will
  say so. The alternative is no full start for authors at all; an item that needs the browser then waits for you.*
