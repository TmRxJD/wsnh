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

1. Pick the install folder for your host. Here `~` means your home folder on Linux and your user profile folder on Windows.

   | Host | Install folder | Verify in a new session |
   | --- | --- | --- |
   | [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/wsnh` | Find `wsnh` in `/skills` or type `$wsnh`. |
   | [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/wsnh` | Find `wsnh` in `/skills` or type `/wsnh`. |
   | [Hermes](https://hermesagent.com/docs/user-guide/features/skills) | `<active Hermes home>/skills/wsnh` | Check `hermes skills list`, then type `/wsnh` in chat. |

   The [Hermes home](https://hermesagent.com/docs/user-guide/profiles) is usually `~/.hermes` for the default profile or `~/.hermes/profiles/<profile>` for a named profile. Use the profile's actual `HERMES_HOME` if customized. For a named profile, check with `hermes -p <profile> skills list`. If Hermes runs in WSL, use its Linux home.

2. Create the parent `skills` folder if needed. If the skill is already installed, keep your existing copy. For a fresh install, run this in your terminal and replace `INSTALL_FOLDER` with the full path from the table.

   ```sh
   git clone --branch main https://github.com/TmRxJD/wsnh.git "INSTALL_FOLDER"
   ```

   You can also [download the repository as a ZIP](https://github.com/TmRxJD/wsnh/archive/refs/heads/main.zip). Extract the repository contents directly into the install folder so `SKILL.md` sits directly in `skills/wsnh/`. Keep `references/` and `agents/` next to `SKILL.md`.

3. Open a new session in the same host or profile and check the skill using the table.

To update an unmodified clone of this repository, run `git pull --ff-only origin main` from the installed folder. For a ZIP install or a customized copy, download the new version into a separate folder, compare the files, and merge any changes you want to keep.

> $wsnh Find the smallest change that makes retries honor the same timeout as the first attempt. Identify the shared owner and the checks that cover both paths.

For multi-file or blocked work, the [skill instructions](SKILL.md) show how to compare problem framings, track dependencies, plan valid commits, and qualify shared-runtime interactions before isolated tuning.

Follow existing host authorization when carrying out the plan.

The [decision cases](references/decision-cases.md) provide worked applications.

</details>
