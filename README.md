# Agents_Manager: design notes

> **Source code is not open.** This repository describes how I organise work done by AI coding agents on my own software projects. It holds descriptions and diagrams. The scripts and the rule files themselves stay in a private repository, and there is nothing to install.

Agents_Manager is the system I use to assign, review and approve work done by AI coding agents across my own software projects. It is a git repository with a project registry, role descriptions, one set of rules for three AI clients, and a few small scripts.

The agents write the code. This repository says who may do what, who checks the work, and which steps wait for my yes.

![Overview: one person decides, three AI clients read the same rules, each project keeps its own records](diagrams/overview.svg)

## What it holds

| Part | What it does |
|---|---|
| Project registry and dashboard | One file lists seven projects, one of them paused. Each project keeps a charter, a status file and a decision log inside its own repository. A script builds one dashboard from the status files |
| Three roles | A lead plans with me and writes the brief. An executor does one task from that brief in its own git worktree and branch. An independent reviewer reads the result and changes nothing |
| One set of rules | Claude Code, Codex and Antigravity (for Gemini) read the same shared rule text and the same rule file in each project |
| Checks in code | Git hooks and a command guard stop the slips that cost most: a private file in a commit, a key in a push, a command that deletes untracked work |
| Stages and levels | Each project has a stage, out of five from research to scale-up, and an automation level, out of four from read-only to automatic within limits. A change of stage needs my confirmation |
| Public pages | A tool checks the diagrams in a project's public notes against lists taken from its code, scans the notes for keys, addresses and paths, and exports only the listed files. This repository was made with it |

## What it is not

- It is not a framework or a product. It runs on one machine, for one person.
- It is not autonomous. Every push and every merge of a pull request waits for my yes.
- It is not a security boundary. The hooks stop slips. An agent that set out to get around them could.
- It does not measure quality. No figure on this page says that the code is good.

## What went wrong, and what changed

**One session ran for 22 hours.** In November 2026 I measured what the workflow cost, from the session logs. Cache hit rates were 97% to 99%, and the volume was still large: one lead session ran for 22 hours, made 319 calls and read 92 million cached tokens. The sample was small: one lead session.

**I changed the workflow on that evidence.** A new lead session for each feature. Specifications handed over as files, outside the brief. A review scope set for each change. Targets for what one review loop may use.

**Then I measured twice more, and one target is still missed.** The evaluator opened 11 screenshots in its first round where it had opened 28 to 31. Once the division of work was corrected, the cost of the executor's main session fell by about 80%. The evaluator's context peak stayed between 160 and 220 thousand tokens against a target of 110 thousand, and I have not found the cause. Both samples were small. The first was not comparable, and the second ran one round against a target set for three.

**A count went stale on the day I wrote it.** A project page said how many pull requests had been merged. Merging the change that added the sentence made the number wrong. Counts on my pages are now lower bounds with a date, such as "more than 140".

## How one change travels

![How one change travels: the lead plans, the executor builds, a reviewer that did not write the code reads it, and the push and the merge wait for my yes](diagrams/review.svg)

1. The lead gives me a plan: how many sessions, which model for each, which reviews. Nothing starts before I agree.
2. The lead writes a brief: the goal, the files that may change and those that must not, the checks that have to pass, and when to stop and ask.
3. The executor works in its own worktree and branch. It commits. It does not push and it does not merge.
4. The session that wrote the code does not review it. For a change that touches money, core rules, state shared between modules or a security boundary, the default recommendation is a read-only review by another vendor's model: Codex or Gemini for code written by Claude, Claude for code written by Codex.
5. The lead checks each finding in the diff before sending it back. A finding it cannot confirm is marked as unverified and is not a required fix.
6. The pull request says what was reviewed and what was not looked at. I merge it.

[One change, start to finish](docs/one-change.md) follows a merged pull request of a public project through these steps.

## How this was built

AI coding agents write most of the code in these projects, and draft most of the plans, review reports and documentation. I wrote or changed a small part of the code by hand. I decide what gets built, set the rules the agents work under, and approve every push and every pull-request merge. Before I approve, I read the agent's summary and the test results, and I read the diff when a change touches money, security or core rules.

## Rules: text, or code?

A rule that only exists as text holds as long as the agent reads it and follows it. Some rules here are also enforced by code. Most are not, and [the guardrails page](docs/guardrails.md) says which is which, for which client, and how each can be got around.

In short: git hooks reject private paths, nested repositories, oversized files and secrets in known vendor formats, at commit and at push. A hook in Claude Code refuses forbidden git commands, such as a forced add or skipping the hooks. The other rules, including "ask before every push", are text that the agents read.

## Numbers

These are counts of activity, taken on 25 December 2026. They say how much was done, not how well.

| Count | How it was counted |
|---|---|
| More than 230 merged pull requests since late October 2026 | The merged pull requests of five repositories, added up. More than 140 of them are in the one public repository, where anyone can open them |
| More than 200 recorded decisions | Dated entries in the decision logs of the projects and of this repository |
| More than 8,000 automated tests | Tests that the test runners collect, added up across the projects on different days. It is not a coverage figure |
| More than 80 review reports written by OpenAI and Google models | One file for each reviewer and round, from more than 40 reviews of code changes, plans and designs since early December 2026. The reports are private |

## Read more

- [Guardrails](docs/guardrails.md): each rule, who enforces it, and how it can be got around
- [One change, start to finish](docs/one-change.md): a brief, two reviews, a defect and its fix
- [Hold'em Knight](https://github.com/athrunjin/holdem-knight): a public project run this way, with its code, decision records and pull requests
- [phone-agent: design notes](https://github.com/athrunjin/phone-agent-showcase): the public notes of a private project run this way

## About this repository

The files here are generated from a private repository, so changes made here are not kept. The diagrams are drawn with [Archify](https://github.com/tt-a1i/archify). Some of their labels are counts and names taken from the repository itself.

## License

All rights reserved. You are welcome to read these notes and link to them. See [LICENSE](LICENSE).
