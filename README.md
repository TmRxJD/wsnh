# WSNH — Work Smarter, Not Harder

A retry ignores the timeout.

Where would you make the fix?

The retry handler looks like the obvious place.

Follow both paths and something turns up. A shared request runner already owns the deadline, and the retry path never receives it.

That changes the job. Pass the existing deadline through, then check both attempts.

WSNH is an agent skill for making that kind of decision before editing.

Start with the outcome the user needs.

Find what the system already provides.

Choose the smallest change you can validate.

## Get the plan ready

Which requirement and owner govern the work?

What else uses the same path?

Which check could expose a regression?

Start with those questions. Name the prerequisites, affected behavior, and evidence needed before execution.

### Find the missing piece

If the contract is disputed, ask [Researcher](https://github.com/TmRxJD/researcher) to trace it to the owning specification, source, or run artifact.

If several causes fit the evidence, use [2MP](https://github.com/TmRxJD/2mp) to compare their predictions. Pick a check that can distinguish them before expanding the work.

In a Rust project, [Ungrep](https://github.com/TmRxJD/ungrep) can point to ownership and dependency evidence within its configured corpus. Verify the cited sites before adding them to the impact set.

### Check what actually happened

Run the behavior checks that match the affected paths. Give [Kritic](https://github.com/TmRxJD/kritic) the acceptance criteria, results, and any review question that remains.

Did the job stop, or is it still pending? [Jiminy](https://github.com/TmRxJD/jiminy) can use a native receipt and the task criteria to advise on one next action.

Use [Session Discipline](https://github.com/TmRxJD/session-discipline) to close delegated work at its task boundary. Keep the scoped plan, actual checks, and remaining prerequisite with the closeout, and record the ownership release or acknowledged transfer.

<details>
<summary>Install, try, and use WSNH on larger changes</summary>

Clone the repository into your personal Codex skills directory, then open a new session. Use your custom Codex home's skills directory if you configured one.

```sh
git clone https://github.com/TmRxJD/wsnh.git ~/.codex/skills/wsnh
```

> $wsnh Find the smallest change that makes retries honor the same timeout as the first attempt. Identify the shared owner and the checks that cover both paths.

For multi-file or blocked work, the [skill instructions](SKILL.md) show how to compare problem framings, track dependencies, plan valid commits, and qualify shared-runtime interactions before isolated tuning.

Follow existing host authorization when carrying out the plan.

The [decision cases](references/decision-cases.md) provide worked applications.

</details>
