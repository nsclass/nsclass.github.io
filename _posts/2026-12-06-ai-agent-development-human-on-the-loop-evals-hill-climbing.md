---
layout: single
title: "AI - Building Agents: Human on the Loop, Human Attention, Evaluation, and Hill Climbing"
date: 2026-12-06 10:00:00.000000000 -05:00
type: post
parent_id: "0"
published: true
password: ""
status: publish
categories:
  - ai
  - llm
  - testing
permalink: "2026/12/06/ai-agent-development-human-on-the-loop-evals-hill-climbing"
---

Making an agent that works once in a demo is easy now. Making one that runs by itself, that people trust, and that gets better over time is the actual job. Four ideas carry most of that work:

1. **Human on the loop**: the agent automates the work end to end, without interrupting a human.
2. **Human attention**: the agent detects which actions need human review, and asks only about those.
3. **Evaluation**: every piece of work and output from the agent gets a grade or a rank.
4. **Hill climbing**: the agent uses those grades and ranks to improve itself.

Each idea depends on the one before it. An agent can only run without interruption if it knows when it *must* interrupt. It can only improve itself if something tells it how good its work was.

## 1. Human on the loop: automation without human interruption

*Human in the loop* means the agent stops and waits for a person at every step: "Can I read this file?", "Should I run the tests?", "Is this fix OK?". That is safe, but the human becomes the slowest part of the system, and one person can only babysit one agent.

*Human on the loop* means the agent does the whole job by itself. The human isn't asked anything during normal work. They can watch what the agent does, and they can step in if they want to, but the agent doesn't wait for them.

| | Human in the loop | Human on the loop |
|---|---|---|
| Who starts each step | The human approves it | The agent, on its own |
| Human's role | Gatekeeper | Supervisor |
| Agent blocked on human | At every step | Only for the few actions that need review (section 2) |
| Agents per human | One | Many |
| What the human reads | Every request | A log and a final report |

Running without interruption doesn't come from trusting the model more. It comes from designing the environment so that most mistakes are cheap:

- **Make actions undoable.** Run the agent in a branch, a worktree, a container, or a dry-run mode. If any step can be rolled back, the agent doesn't need to ask before taking it.
- **Give it a clear definition of done.** "Fix the bug" invites the agent to stop and ask what you meant. "Fix the bug, add a test that fails before the fix and passes after, keep the diff small" lets it finish and check its own work.
- **Let it check itself.** Tests, type checks, linters, and a way to run the app let the agent find its own mistakes instead of waiting for a human to find them.
- **Keep a readable log and a stop button.** "On the loop" only means something if the human can look back at what the agent did and why, and can halt it. An agent that acts on its own and leaves no readable trail isn't supervised. It's unattended.

## 2. Human attention: the agent decides when a human is needed

Once the agent stops asking about everything, the human's attention becomes the scarcest resource in the system. It isn't the model's speed or the token cost anymore. It's how many minutes a person can spend reading and deciding.

So the agent itself has to detect which actions really need a human. "Ask when unsure" isn't enough, because models are often confidently wrong. A better test asks what happens **if the action is wrong**:

- **Can it be undone?** Editing a file in a branch can. Dropping a table, sending an email, or paying an invoice can't.
- **How far does it reach?** A change in a scratch branch affects one person. A message to a 40-person channel affects 40.
- **Does it touch something sensitive?** Secrets, billing, auth, and production data always deserve a human look.
- **Only then: how confident is the agent?** Low confidence is a reason to ask, but high confidence is never a reason to skip the checks above. An agent that is 97% sure about dropping a production table is still wrong 3% of the time, and that is too often.

The other half is what the agent does when it finds such an action. It shouldn't stop all work and wait. It **parks** the action, carries on with everything else, and hands the human one short list at the end.

For example, an agent fixing a retry bug might plan seven steps: read the failing test, edit the retry logic, rotate an API token in the config, add a regression test, pick a backoff constant, drop a stale cache table, and open a pull request. Four of those are routine and it simply does them. Three get parked:

- *Rotate the API token*, because it touches secrets.
- *Pick the backoff constant*, because the agent isn't sure which value is right.
- *Drop the stale cache table*, because it can't be undone.

The human was interrupted zero times during the run, and gets one message with three decisions, each with a reason.

How the agent reports matters as much as when it asks. A few habits that save attention:

| Costs attention | Saves attention |
|---|---|
| Asking a question it could answer by reading the code | Answering it from the code and saying where it looked |
| Stopping mid-task for a minor choice | Picking a sensible default, noting it, and moving on |
| Many small approvals spread over an hour | One batched list at a natural checkpoint |
| A 600-word summary of everything it did | Outcome first, then only the decisions you need to make |
| "Done!" with no proof | A test run, a screenshot, a diff of the behavior |

A fixed shape for the final report tells the reader where to look:

> **Outcome:** Fixed the retry bug. Verified: the regression test fails before the fix and passes after.
>
> **Decide:** (1) Rotate the API token? It touches secrets. (2) Backoff 200ms or 500ms? I picked 200ms but I'm unsure. (3) Drop the stale cache table? It can't be undone.
>
> **Not done:** Didn't test against the staging queue.
>
> **Details:** diff link, test log

The first line tells the reader whether they need to read further. The second is the only part that needs them.

## 3. Evaluation: grade and rank the agent's work

To improve, the agent needs to know how good its work was. Evaluation turns "looks fine" into a number: a **grade** for a single output, and a **rank** when there are several outputs for the same task.

Start with a **rubric**: the criteria that make the work good, each with a weight. For a bug fix, it might look like this:

| Criterion | Weight |
|---|---|
| All tests pass | 40 |
| A regression test was added | 20 |
| The diff is small | 15 |
| The final report is short and clear | 15 |
| No new compiler or lint warnings | 10 |

Check each criterion with code wherever you can (run the tests, count the changed lines, read the build output), because code checks are cheap, fast, and don't drift. Use a model as a judge, with a written rubric, only where code can't decide, such as "is the report clear?". Compare the judge's grades with human grades before you trust it.

Now grade three candidate patches for the same bug:

| Rank | Patch | Score | Grade | Missing |
|---|---|---|---|---|
| 1 | patch-1 | 80 | B | regression test |
| 2 | patch-2 | 60 | C | small diff, no new warnings, clear report |
| 3 | patch-3 | 60 | F | tests pass |

Three things in this small example matter in real graders:

- **Gates, not just weights.** `patch-2` and `patch-3` both score 60, but `patch-3` breaks a test. Some criteria are pass/fail for the whole output: failing one is an F, whatever the rest of the score says, and the output ranks last.
- **The grade explains itself.** The "Missing" column matters as much as the score. A grade without reasons tells the agent *that* it did badly. A grade with reasons tells it *what to fix*, which is what hill climbing needs.
- **Ranking is useful even without a perfect grade.** If the agent makes three attempts, the ranker picks the best one to show the human. Comparing two outputs is often easier and more reliable than giving one output an absolute score.

Grade the whole run too, not only the final output: how many steps it took, what it cost, and how often it asked a human. An agent that gets an A by asking for review at every step has failed section 2.

Agents are random, so one run per task says little. Run each task several times and choose how to report it:

- **pass@k** asks "did at least one of k tries succeed?". It fits when a human picks the best of k attempts.
- **pass^k** asks "did all k tries succeed?". It fits when the agent runs alone, again and again.

The gap can be large. A task the agent passes 7 times out of 10 has a pass@3 of about 0.99, but a pass^3 of only about 0.29. With a human picking the best attempt, it looks solved. Running alone three times a day, it fails most days. For an agent that runs on the loop, pass^k is the number that counts.

Where the tasks come from matters more than how many there are. Every time a human catches the agent doing something wrong, that case becomes a graded task. Twenty real failures beat two hundred made-up examples.

## 4. Hill climbing: the agent improves itself from its grades

Hill climbing is the simplest way to improve something you can score: make a change, grade it, keep it if the grade went up, undo it if not, and repeat. The grade from section 3 is the height of the hill. The agent climbs it at two levels.

### Level 1: improve one output

Inside a single task, the agent reads the grader's "Missing" list, fixes the criterion that cost it the most points, and grades the result again. It stops when the grade is perfect or stops improving. Take `patch-2` from the table above:

| Step | What the agent fixed | Score | Grade |
|---|---|---|---|
| 0 | (first attempt) | 60 | C |
| 1 | Cut the diff down to the minimal fix | 75 | B |
| 2 | Rewrote the report to be short | 90 | A |
| 3 | Removed the new warnings | 100 | A |

Each fix is a model call, so a step can fail or even make things worse. That is why the agent grades every new version and keeps the old one when the new one isn't better. The stop rule also limits cost: the agent doesn't polish forever.

### Level 2: improve the agent itself

Level 1 fixes one output. Level 2 fixes the agent, so the next task starts better. The agent reads its lowest-graded runs, looks for a pattern ("I often skip the regression test", "my reports run long"), and proposes a change to its own setup: a new rule in its instructions, a different tool, a planning step. Each proposal is graded on the whole set of tasks and kept only if the overall grade goes up.

The catch is **noise**. Suppose the agent proposes three changes to itself, one at a time: "plan before editing" helps a lot, "always run the tests" helps somewhat, and "use a longer, more detailed prompt" hurts a little. The agent doesn't know that. It has to find out from grades on a set of 40 tasks.

If each task is run only 3 times, the results can easily come out like this:

- The longer prompt, which hurts, gets **kept**, because a lucky set of runs put it a few points ahead.
- Planning first, the big win, gets kept, because its gain is too large for noise to hide.
- Running the tests, which helps, gets **reverted**, because its real gain is smaller than the noise.

Two of the three decisions are wrong, and the agent is confident about all of them. Run each task 10 times instead and all three decisions come out right, and a separate set of tasks the agent never trained on confirms the gain. Nothing changed except the number of runs.

Rules that keep self-improvement honest:

- **Know the noise floor.** Grade the *same* setup twice and see how far the score moves. Any "improvement" smaller than that is a coin flip. Keep changes only when they beat it by a clear margin, or add runs and tasks until the noise is small.
- **One change at a time.** If the agent changes its instructions and its tools together and the grade goes up, nobody knows which change did it, or whether one of them hurt.
- **Keep a holdout set the agent never climbs on.** Every keep-or-undo decision fits the practice tasks a little. After enough steps the agent is tuned to those tasks, not to the real work. The holdout set tells you whether the gains are real.
- **Don't let the agent edit its own grader.** If it can change the rubric, the easiest way up the hill is to lower the bar. The grader and the holdout set belong to the human.
- **Climb more than one number.** A change that adds 3 points of pass rate but doubles the cost, or makes the agent ask a human twice as often, isn't a win.
- **Try big changes first.** Small tweaks to wording are hard to measure. Better tools, better context, and a planning step can move the grade enough to see.

## How the four fit together

The four ideas form a cycle:

1. The agent runs **on the loop**, doing the work without interrupting anyone.
2. It spends **human attention** only on the actions it detects as needing review, and on its final report.
3. Every output and every run gets a **grade** or a **rank**, and each mistake a human catches becomes a new graded task.
4. The agent **hill climbs** on those grades: it revises its output within a task, and its own setup across tasks.
5. As the grades for a kind of action become reliably high (pass^k, not pass@k), that action can move off the review list, and the human's attention goes to the next thing the agent can't do yet.

The aim isn't to remove the human. It's to spend their attention only where judgment still matters, and to let grades and hill climbing take back every part where it no longer does.
