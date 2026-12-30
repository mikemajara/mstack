# Rex pane orchestration

Rex is the terminal runtime, not the agent. Use the existing Rex server and
[orchestrator procedure](../SKILL.md#execution-cycle). No Herdr installation,
Rex hook or native subagent is required. This mapping covers local Rex panes;
check the installed `rex version` and command help against the
[Rex CLI guide](https://www.superlogical.com/rex/docs/automate/shell-scripting).
The examples use Rex 1.0.1. Live agent handoff and autonomous recovery remain
unvalidated. Do not start a server, install a skill or change user settings.

## Locate the panes before assigning work

```bash
rex --autostart=false whoami --json
rex --autostart=false ls --json
rex --autostart=false session inspect "$session" --json
rex --autostart=false block ls -s "$session" --json
```

1. Resolve the requested session or `runtimeOptions.session` to one full ID.
   For “here”, verify the controller's `REX_BLOCK` against `whoami` and session
   membership. If the context is stale, ambiguous or absent, ask only for the
   missing target. Never guess from a project name, focused window or first row.
2. A tab is a window; a pane is a block. Match names or positions against the
   current window layout, then bind full IDs. Distinguish **use these agents**
   from **open new panes**. Don't replace existing agents with new ones or type
   into an existing shell to launch a worker. For a split, identify the requested
   anchor or the verified controller pane. The anchor is not the new worker.
3. Check current claims, worker identities, `git worktree list --porcelain`,
   branch, HEAD and working tree status in each assigned checkout. Respect
   existing edits and reservations. Give concurrent writers separate, authorized
   worktrees or serialize them. A pane provides no filesystem isolation.
   Unattended runs require external exclusive project admission across all
   sessions and checkouts. A Rex session, label or tracker claim is not a lock.
4. Keep a routing table for the run: story, phase, actor, harness/model,
   checkout/branch, server instance, session/window/block IDs and result location.
   Report the assignments concisely. Recheck membership and occupant before
   input or cleanup. If a target moved, disappeared or changed hands, reconcile
   before acting. Never use another pane just because it has the same label.

## Start a new worker

After admission, choose one command array for the resolved harness. Verify
executable, account, model, permissions and required options first. Use a fresh
private directory per assignment outside the checkout for `result_dir` (absolute
path); retain its location for recovery. Keep credentials out of prompts and
Rex arguments. Pass the mandate as data, including the assigned workspace,
limits and required evidence. Never interpolate task text into shell source.

```bash
# Bash; select only the resolved harness. Use configured supported options only.
case "$harness" in
  fx) worker=(fx ask --json --no-save --model "$model" -- "$mandate") ;;
  codex) worker=(codex exec -m "$model" -o "$result_dir/final" -- "$mandate") ;;
  agent-cursor) worker=(cursor-agent --print --output-format json --model "$model" -- "$mandate") ;;
  *) exit 2 ;;
esac
rex --autostart=false split -s "$session" -b "$anchor" --split=right \
  -c "$checkout" --label "$label" --focus=false --keep-open --shell=none --json \
  -- sh -c 'umask 077; dir=$1; shift; exec "$@" >"$dir/output"' sh "$result_dir" "${worker[@]}"
```

For a separate tab use `run -s "$session"` instead of `split -s "$session"
-b "$anchor" --split=right`. Preserve focus. Record `.block_ids[0]` from the
creation JSON immediately, then inspect it for `.block.window_id`. Creation
confirms a terminal, not agent startup. If creation times out or returns no
usable ID, inspect the session and result directory before any retry. The label
helps locate candidates but does not establish ownership.

## Observe and reconcile

```bash
rex --autostart=false block inspect "$block" -s "$session" --json
rex --autostart=false capture -s "$session" -b "$block" --trim
rex --autostart=false wait "$block" -s "$session" --for 10s --json
```

Use capture only for relevant diagnostics or input requests. Limit waits to the
remaining run budget and recheck controls between waits. `--keep-open` keeps
fast exits observable. Check the wait payload for a child exit, not just the
CLI status: timeout, disconnect, missing block and child failure can look alike.
If uncertain, retain ownership and observe; never duplicate the assignment.

Require successful child exit and a complete result: for [fx](fx.md) check
`output` JSON `exit_code` and `final_output`; for Codex read `final`; for
Cursor verify a successful, non-error JSON result with a nonempty answer in
`output`. Missing, malformed or partial results are not success. Reconcile
against repository, tracker and workflow evidence. A new phase uses a fresh
assignment, with a different actor for independent QA. Never type a follow-up
into an exited one-shot worker. After reconciliation close only the run's own
finished block with `rex --autostart=false block close -s "$session" "$block"`.
Protect retained results; do not commit raw transcripts.

## Existing interactive panes

For an explicitly requested existing Codex, Cursor or fx agent, verify its identity,
workspace, model, idle prompt and authority to receive this assignment. Inspect
only the intended block. If the occupant, prompt or current work cannot be
confirmed, ask rather than send. Never send text into a shell, approval dialog,
busy agent or unknown UI. This supervised path does
not use one-shot result parsing or authorize native delegation.

For a verified ready prompt, send a single plain-text line without control
characters (reference a private assignment file for multiline instructions).
Check the staged text and recipient before pressing Enter:

```bash
printf '%s' "$line" | rex --autostart=false send -s "$session" -b "$block"
rex --autostart=false capture -s "$session" -b "$block" --trim
```

Only after confirming that the intended prompt contains exactly the staged
line and has not already submitted it:

```bash
rex --autostart=false send-key -s "$session" -b "$block" enter
```

Confirm receipt and collect the requested durable result. `wait` observes the
terminal child, not an interactive turn. Do not resend on silence. Continue only
the same verified agent within the same admitted run; never resume a previous
controller's conversation. Leave user-owned panes open.

## Stop and recovery

Use `drain`: stop new dispatches and reconcile admitted work. Hard deadline
halt and usage guards are unsupported. On an explicit stop, close admission;
for a verified owned worker, `rex --autostart=false send-key -s "$session"
-b "$block" ctrl+c` requests interruption only. Neither key delivery nor closing
a block proves process-tree termination. Never kill a session to stop a worker.
Retain uncertain claims and checkpoint the recovery condition. A later controller
must follow [recovery-only admission](../SKILL.md#autonomous-sessions) before
new work. Do not infer completion from a restored pane or scrollback.
