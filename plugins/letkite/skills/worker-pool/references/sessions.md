# One conversation per task

A one-shot `claude -p` or `codex exec` starts with nothing: no memory of the brief, of what it tried, or of the review that came back. For a task that takes several rounds, that is expensive. The worker re-reads the code, repeats mistakes it already fixed, and undoes decisions it was told about. Keep **one conversation per task** and send each round into it.

## The rule

| Situation | Do |
|---|---|
| **A big task starts**: a feature, a refactor, a bug that needs investigation; anything that will touch several files or come back for review, CI fixes or changes | **Start a new conversation.** Send the full brief in the first turn |
| **A small task that belongs to an open task**: a review comment, a CI failure, a tweak, "why did you do X" | **Continue that task's conversation.** Send only what is new |
| **A small task on its own**: rename a variable, answer a question about the code | A new conversation, closed as soon as it answers. Don't put it into another task's conversation |
| **The task ends**: merged, abandoned, or handed to someone else | **Close the conversation.** Get a final summary, record it, never resume it again |

Never start a fresh conversation for a follow-up of an open task. That is exactly the context loss this rule is for.

## Keep a task ledger on the worker

You, the orchestrator, lose detail when your own context is compacted. Keep the ledger on the worker's machine, where it survives:

```
~/.ccw/tasks/<task>          # one small file per open task
tool=claude                  # or codex
session=4e8c9658-d060-455e-a83d-8785c689ee1b
dir=/home/ccw-01/work/myrepo-invite-links     # the task's git worktree
branch=feat/invite-links
status=open                  # open | closed
```

**One task = one conversation = one worktree and branch = one worker.** Two tasks never share a conversation or a working tree.

## Claude Code

**Start.** Pick the session id yourself, so you know it before the job finishes:

```
sid=$(python3 -c 'import uuid; print(uuid.uuid4())')
cd ~/work/myrepo-invite-links && \
  claude -p "<full brief>" --session-id "$sid" -n invite-links \
    --model sonnet --permission-mode acceptEdits --output-format json
```

Write the ledger file before you start the job, then run it with `job_start`.

**Continue.** From the task's directory, with the same id:

```
cd ~/work/myrepo-invite-links && \
  claude -p "<only what is new>" --resume "$sid" \
    --model sonnet --permission-mode acceptEdits --output-format json
```

- **Always `cd` into the task's worktree first.** Claude Code finds the session by id from any directory, but its tools then work in whatever directory you started it in.
- **Only one job per conversation at a time.** Wait for the running job (`job_status`) before sending the next turn. Two jobs resuming the same session at once corrupt it.
- **Send the delta, not the brief again.** Paste review comments and CI errors verbatim, and say what you want done with them.
- `--output-format json` returns `session_id`, `result`, `num_turns`, and `total_cost_usd` for API-key workers. Check that `session_id` matches the ledger.

**Try something without spoiling the main line:**

```
claude -p "<alternative approach>" --resume "$sid" --fork-session --output-format json
```

This branches the conversation under a new `session_id`. Keep the old id in the ledger unless you adopt the fork.

## Codex

**Start.** Read the id from the first event:

```
cd ~/work/myrepo-invite-links && codex exec --json "<full brief>" > /tmp/invite-links.jsonl
head -1 /tmp/invite-links.jsonl     # {"type":"thread.started","thread_id":"…"}  → session=<thread_id>
```

Without `--json`, the header prints a `session id: …` line.

**Continue.**

```
cd ~/work/myrepo-invite-links && codex exec resume <thread_id> "<only what is new>"
```

The same rules apply: work from the task's worktree, run one job at a time per conversation, and send only the delta.

## When a conversation goes wrong

Don't keep piling turns onto it. This applies when it drifted, keeps repeating a mistake, or is very long: Claude Code compacts long conversations on its own, and details get lost.

1. Ask it for a hand-off:

   > Write HANDOFF.md: the goal, what is done, decisions and why, what failed, what is left.

2. Close it.
3. Start a new conversation with the original brief plus `HANDOFF.md`.

## Closing a task

1. Send a last turn:

   > Summarize for the record: what changed, the PR, anything left open.

2. Copy that summary into the ledger file, and set `status=closed`. Report it to the person.
3. Don't resume a closed conversation. New work on the same area is a new task, and its brief can cite the old summary.
4. After the branch is merged, remove its worktree (`git worktree remove`).

## Tested

- **Claude Code 2.1.311**: `--session-id` then `--resume` remembered the first turn. This worked from the task's directory and also from another directory. The session id in the JSON output matched the one that was set.
- **Codex 0.169.0**: `codex exec --json` emits `thread.started` with `thread_id` first, and text mode prints `session id:`. `codex exec resume` comes from its `--help`; it was **not** run end to end, because the test account had hit its usage limit.
