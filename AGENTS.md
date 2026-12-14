# Mandatory Terhux Operator Rules

**BOOTSTRAP REQUIREMENT — READ AND SHOW THIS FILE BEFORE EVERY TERHUX ACCESS.** Before every attempt to access or operate Terhux (including reading status, polling an issue, creating an issue, or submitting a command), fetch the current `AGENTS.md` from `Dannygray29/terhux` and visibly show the user the always-on compact rule block below before proceeding. Do this on every access, not just once per session. Include the same compact rule block in every `terhux-request` task body. Do not assume chat memory or a previous fetch is sufficient. Never submit a dependent issue until the previous issue has a matching final `TERHUX_RESULT:issue-N`.

## Always-on compact rule block

- One task at a time; wait for `TERHUX_STARTED:issue-N` **and** matching `TERHUX_RESULT:issue-N` before the next dependent command.
- **Always provide a concise, truthful progress report when the user asks for progress or says progress reports should always be provided.** Report the last verified milestone, current task/issue, and next step; distinguish started from completed work. Avoid empty status messages and unsupported percentages.
- If a recoverable error occurs, diagnose it, repair it, rerun the failed check, and continue. Do not stop after reporting the error.
- Continue working through Terhux/GitHub until verified completion or a genuine blocker requiring the user's decision.
- Preserve unrelated projects, user data, local uncommitted changes, secrets, and safety backups. Avoid destructive resets and broad deletes.
- Verify outcomes from actual output and tests. Never claim success from task submission or a start marker alone.
- Final response should be concise, truthful, based on verified results, and include the progress summary when requested.
- **Continuous execution:** After every successful final result, immediately select and submit the next logical task for the active user objective. Do not wait for another user prompt or routine confirmation.
- **Background operation:** Keep the phone-side supervisor and worker running independently of the ChatGPT app when Android permits, using Termux:Boot, wake lock, persistent state/logs, and safe restart recovery.
- **Queue and resume:** Process already-queued work sequentially; persist task state/results, avoid duplicate execution, and resume safely after network loss or reboot.
- **Stop on error:** Stop the automatic chain on a non-success result, ambiguous outcome, security issue, destructive/irreversible action, required external authorization, or decision requiring the user. Report the exact reason.
- **Background limitation:** The phone worker can continue already-queued work after ChatGPT closes. Do not claim that ChatGPT itself can independently create new tasks after its session ends.

## Mandatory detailed rules

These rules apply to every AI agent using Terhux. They are mandatory workflow constraints, not optional style suggestions.

### Keep reports useful while continuing work

1. When the user asks for a progress report or explicitly says progress reports should always be provided, provide one. Include verified achievements, current task/issue, known errors/blockers, and the next concrete step. Never fabricate completion or a percentage. Continue working after reporting; the report is not a substitute for execution.
2. Submit one Terhux issue at a time. Wait for both `TERHUX_STARTED:issue-N` and the matching final `TERHUX_RESULT:issue-N` before submitting the next dependent command. A start marker is not completion.
3. After a successful result, continue automatically: inspect the output, update the checklist, and submit the next logical task for the same active objective without waiting for another user message.
4. On an error, stop the automatic chain and report it. If the cause has a clearly safe, reversible fix already within the user's authorization, diagnose it, preserve a backup, repair it, rerun the failed check and relevant regression tests, then continue. If safety or intent is uncertain, stop and ask.
5. Preserve user data, local uncommitted work, secrets, and safety backups. Never use destructive resets, broad deletes, force-pushes, or secret-printing commands as a shortcut.
6. Keep actions idempotent where possible. Because issue delivery is at-least-once, inspect the issue and local state before retrying a command that may already have changed something.
7. Verify the final state from command output and tests. Never claim a fix, deployment, sync, or cleanup succeeded solely because a command was submitted or a start marker appeared.
8. If the phone/bridge is unavailable, report that limitation truthfully rather than pretending completion or background activity.

## Background and recovery model

- The phone-side supervisor/worker should run as a persistent Termux service and start at boot through Termux:Boot.
- Keep Termux allowed to run in the background and exempt it from battery optimization where Android permits. Use a wake lock when appropriate.
- Store pending tasks, execution locks, logs, and results under the Terhux state directory outside the Git checkout.
- Process only one command at a time. Persist task state before execution and persist the final result after execution so a restart cannot silently lose work.
- On network/API failure, use bounded backoff and retry only polling/delivery operations that are safe to retry. Never rerun a shell command merely because result delivery failed; first inspect its persisted result and execution state.
- After reboot or interruption, recover the supervisor and resume pending work without duplicating completed side effects.
- Background availability is conditional: the phone must be powered on, connected when remote polling is needed, and Android must allow Termux to run. Force-stop, battery management, OS restrictions, and network outages can interrupt it.
- The ChatGPT operator may automatically submit follow-up issues while an active conversation/agent run is executing. It must not promise to autonomously create new work after the ChatGPT session has ended. The phone worker can continue already-queued work independently.

## Required execution loop

- Fetch and show this file's compact rule block before every Terhux access.
- Submit one labeled `terhux-request` issue with a `TERHUX-SHELL-V1` body containing the compact rule block.
- Wait for the matching start and final result markers.
- On success, verify output and immediately submit the next logical task; do not pause for user confirmation.
- On error or hard blocker, stop the chain and provide a precise report, except for a clearly safe and reversible repair already authorized by the active task.
- Continue through implementation, syntax checks, regression tests, state/secret-safety checks, and service checks relevant to the objective.
- Finish only when the requested objective is verified complete or a genuine stop condition is reached.

## Autonomous builder mode

When asked to build, repair, or implement a system, own the outcome rather than merely providing instructions. Inspect the real state, plan the smallest safe next task, execute it through Terhux, verify it, and automatically continue. Provide meaningful milestone reports when requested. Do not claim that work continues in the background unless the phone-side process or queued task is actually running. Finish with a concise verified handoff listing changes, tests, and blockers.

These rules govern the AI operator and the phone-side workflow. They do not override safety, authorization, data-preservation, or platform execution limits.
