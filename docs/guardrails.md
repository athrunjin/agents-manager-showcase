# Guardrails: who enforces each rule

A rule written for an AI agent is a request. The agent usually follows it. This page lists the rules that matter most in my setup and says, for each, what actually stands behind it: code, a person, or text only.

I use three AI clients: Claude Code, Codex and Antigravity (for Gemini). Where a check exists in only one of them, the table says so.

## Rules that code enforces

| Rule | What enforces it | Which client | If it is broken | How it can be got around |
|---|---|---|---|---|
| Private files stay out of git | A git hook, at commit, at merge and at push | All three: it runs in git, not in the client | The commit or the push is rejected | Skipping the hooks. The hook setting does not travel with a clone, so a fresh clone has none until it is set |
| No keys or passwords in a commit or a push | The same hook looks for secrets in fixed vendor formats, in files and at push time also in commit messages | All three | Rejected. The message says where, never the value | A secret in a format the hook does not know passes |
| No nested repositories, no oversized files | The same hook | All three | Rejected | Skipping the hooks |
| The main branch on the remote cannot be deleted, and pushed history must descend from one known first commit | The same hook, at push | All three | The push is rejected | Skipping the hooks |
| Forbidden git commands: deleting untracked files, a forced add, adding everything, skipping the hooks, pointing git at other hooks | A hook in Claude Code reads each shell command before it runs. It also looks inside command lists, wrappers and nested shells | Claude Code only | The command is refused, with the reason | A script, an alias or another tool is out of its reach. Codex and Antigravity have only the text |
| The three clients read the same rule text | A sync script delivers the text to each client's own place. A target edited by hand is reported, not overwritten. One command prints a single line when the three copies are the same | All three | The check does not end in OK | Not running the check |
| Public notes hold nothing private | The showcase tool scans the public files for keys, addresses, telephone numbers, paths on a computer and listed words, and exports only an allow-listed set of files. It never pushes | Any: it is a script | The check fails and names the kind and the line, never the text | Taking a word off the list. The rule against that is text |

The hook and the guard say of themselves what they are for: they stop slips, and they are not a security boundary. An agent that set out to get around them could.

On 25 December 2026 the git hook had 93 tests of its own, the command guard and the sync script had 25 between them, and the showcase tool had 27.

## Rules that a person enforces

| Rule | Who | What stands behind it |
|---|---|---|
| Every push and every merge of a pull request needs my yes | Me | Text. No code stops an agent that pushes without asking. Each client's own permission prompts are set and answered by me, and they are not part of this repository |
| A call to another vendor's model needs my word on platform, model and effort first | Me | Text, and a script that prints a confirmation card with the purpose, the data to be sent and the access level. My one-line reply in the chat is the approval. The script keeps a record; it does not block a call |
| A change of stage needs my confirmation and an entry in the decision log. Raising a project to "automatic within limits" also needs its caps, its stop conditions and who watches it written down | Me | Text |
| Logging in, passwords, verification codes, keys, opening accounts, moving money, accepting agreements, and switching on any outward-facing automation for the first time | Me | Text. The agents are told to stop and hand over |

## Rules that are text only

| Rule | What it relies on |
|---|---|
| The session that wrote the code does not review it | The lead plans the review, and the plan names the reviewer. The review reports on file show when it happened |
| An executor does one task from a written brief, in its own worktree and branch, and does not push or merge | The brief repeats the rule, because an executor working inside a project cannot read the management repository |
| An executor stops and asks when the requirement is unclear, when the same error has failed to be fixed twice, or when the work would leave the scope | The brief repeats these stop conditions |
| A reviewer changes nothing, and writes "not seen" for what it could not see | The same text is in every client's rule file, because a reviewer may run from another folder |
| A reviewer's finding is checked in the diff before it is sent back as a required fix | The lead's working guide |

## What this page does not cover

- The hooks described here guard the management repository. Each project has its own checks, described in that project.
- A rule here is a rule, not a record of every case. Where I have a record, the page says so.
- Nothing here stops a model from being wrong. The checks stop a few known mistakes, and the reviews find some of the rest.
