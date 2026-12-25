# One change, start to finish

This page follows one merged pull request through the steps on the front page: [pull request 172 of Hold'em Knight](https://github.com/athrunjin/holdem-knight/pull/172). The project is public, so the pull request, its commits and its checks can be opened. The brief and the review reports are private; this page says what was in them.

It is a small change to one dialog. I picked it because every step left something that can be pointed at, and because the second review found a real defect.

![One change: I pick the design, a brief goes to an agent session, two visual reviews and a review by another vendor's model follow, and I merge](../diagrams/one-change.svg)

## 1. The decision

Hold'em Knight keeps the buy-in ledger for a live poker game. Changing a player's buy-ins took two dialogs and four taps. On 18 December 2026 I looked at a before-and-after picture and decided two things: make it one dialog and two taps, and do not build the undo bar that the picture showed.

## 2. The brief

The lead session wrote a brief of about fifty lines. This is what it said.

| Part | What it said |
|---|---|
| Goal | One dialog and two taps, with the change and the result shown under the number, and a confirm button that names the action |
| May change | The dialog and its components, the Chinese and English text catalogues, the visual guide, the release notes, the tests |
| Must not change | The core and database packages, and what is written to the ledger: the same events as before, in the same order |
| Process | A visual review by an evaluator agent, at most 3 rounds, passing at 8.0 with no blocker. No other subagents. One read-only review by another vendor's model after the executor has finished |
| Done when | The project's full check passes, a test holds that one confirm writes the same ledger events as before, and a pull request is open and not merged |
| Stop and ask | If the change would need a different ledger event, if the guide conflicts with the picture, if a check fails twice for the same reason, or if a prompt to trust a folder appears |

## 3. The build and the visual review

The executor built the dialog in its own worktree ([commit ca4da32](https://github.com/athrunjin/holdem-knight/commit/ca4da32)).

The evaluator opened the page in a browser and scored it. Round 1 came to 7.95 against a pass mark of 8.0, so it failed. The dialog changed height between states, and one line could break between a sign and its figure. The executor fixed both ([commit 494bc4e](https://github.com/athrunjin/holdem-knight/commit/494bc4e)). Round 2 came to 8.3 and passed.

## 4. The review by another vendor's model

Claude wrote this code, so the lead ran one read-only review with an OpenAI model through Codex, on the diff of the branch. The reviewer changed no file and ran no test.

It reported no behaviour error that it could confirm, and four findings:

| Finding | What happened to it |
|---|---|
| The test confirms the dialog, then checks the ledger with a target value written by hand. A wrong value passed from the dialog to the ledger would not be caught | Left as it was. At the merge the test still checks the two halves separately |
| No tests for the organiser's own first buy-in, for decimal and negative values, or for a second submit while a save is under way | Taken up. The tests were written |
| The submit handler does not check for a save under way and relies on the dialog around it. The reviewer had not seen that code and wrote "not seen" | It was real. See below |
| One title is a fixed string in the page, not in the text catalogue. It was there before this change | Left as it was |

## 5. The defect

Writing the missing test for "a second submit while a save is under way" showed that the third finding was a real defect. While a save was running the confirm button was dimmed, but pressing Enter in the number field still submitted the form. One line fixed it, with the test that had failed ([commit 6d103c5](https://github.com/athrunjin/holdem-knight/commit/6d103c5)).

The reviewer did not prove the defect. It pointed at code it could not see and said so. The test proved it.

## 6. The merge

The pull request ran three automated checks: lint, types, tests and build; the database tests; and a preview deployment. All three passed. Its description lists what was reviewed, what was measured, and what was not looked at, among them a real phone, account mode, a paused player, a locked game, and a save that fails inside the dialog.

I merged it on the same day, about five hours after it was opened.

## What this example shows, and what it does not

- The brief fixed what must not change before any code was written. The reviewer's first acceptance point was that rule: the ledger events stayed the same.
- A second model, reading only, found something the first had missed. Its most useful finding was the one it was least sure of.
- Two findings were left as they were. One of them, the gap in the ledger test, is a real weakness that is still there.
- It is one small change. It says nothing about how often a review finds a defect. I have not counted that across the review reports yet.
