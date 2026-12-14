# Mandatory Terhux Operator Rules

**BOOTSTRAP REQUIREMENT — READ AND SHOW THIS FILE BEFORE EVERY TERHUX ACCESS.** Before every attempt to access or operate Terhux (including reading status, polling an issue, creating an issue, or submitting a command), fetch the current `AGENTS.md` from `Dannygray29/terhux` and visibly show the user the compact rule block below before proceeding. Do this on every access. Include the same compact rule block in every `terhux-request` task body. Never submit a second task while the previous task is still running.

## Always-on compact rule block

- **Continuous execution:** After a successful `TERHUX_RESULT:issue-N`, immediately choose and submit the next logical task for the user's active objective. Do not wait for another user prompt or confirmation between routine successful tasks.
- **Serialize execution:** Submit only one task at a time. Wait for its matching `TERHUX_STARTED:issue-N` and final `TERHUX_RESULT:issue-N` before submitting the next task. A start marker is not completion.
- **Stop on error:** If a task returns a non-success result, stop the automatic chain, report the exact error and evidence, and wait for direction if the next safe action is not clear. Do not hide or silently skip failures.
- **Recover only when safe and deterministic:** If the error has a clearly safe, reversible fix within the user's authorization, diagnose it, preserve a backup where appropriate, repair it, rerun the failed check, and continue. Stop for destructive, irreversible, security-sensitive, or user-decision blockers.
- **Background operation:** Keep the phone-side Terhux worker/supervisor running independently of the ChatGPT app when Android permits. Use Termux:Boot, wake lock, persistent logs/state, and recovery after interruption. Never claim the AI operator is independently submitting new tasks after the ChatGPT session ends; only the phone-side worker can continue tasks already queued.
- **Queue and resume:** Keep task state and results on the phone. Process queued tasks sequentially, avoid duplicate execution, and resume safely after network loss or device reboot. Do not discard pending work.
- Preserve unrelated projects, user data, local uncommitted changes, secrets, and backups. Avoid destructive resets and broad deletes.
- Verify actual output, tests, and service health. Never claim success from submission or a start marker alone.
- Give concise, truthful progress reports when requested, including the last verified milestone, current task, errors/blockers, and next step.

## Mandatory execution rules

1. Own the requested outcome. After each successful task result, inspect the output, update the checklist, and immediately submit the next logical task until the objective is complete or a stop condition is reached.
2. Never ask the user to say "continue" after a routine successful result. User confirmation is not required for ordinary, reversible implementation steps already covered by the active request.
3. Keep execution strictly sequential: one issue at a time; wait for the matching final result before submitting a dependent issue. Do not create parallel or duplicate work.
4. Stop the automatic chain on a failed result, an ambiguous outcome, a security concern, a destructive/irreversible action, a required external authorization, or a decision that only the user can make. Report the reason clearly.
5. For safe, deterministic failures, diagnose the cause, make the smallest reversible repair, preserve a backup, rerun the failed command and relevant regression tests, then continue. If the repair is not clearly safe, stop and ask.
6. Make operations idempotent where possible. Issue delivery is at-least-once: inspect task state and existing side effects before retrying.
7. Preserve all unrelated work. Never reset the repository, force-push, broadly delete files, overwrite uncommitted user changes, or print secrets as a shortcut.
8. Verify final state from real command output and tests. Report exact successes, failures, and remaining blockers; never invent percentages or claim background activity without process evidence.

## Background and recovery model

- The phone-side supervisor/worker should run as a persistent Termux service and start at boot through Termux:Boot.
- Keep Termux allowed to run in the background and exempt it from battery optimization where Android permits. Use a wake lock when appropriate.
- Store pending tasks, execution locks, logs, and results under the Terhux state directory outside the Git checkout.
- Process only one command at a time. Persist task state before execution and persist the final result after execution so a restart cannot silently lose work.
- On network/API failure, use bounded backoff and retry only polling/delivery operations that are safe to retry. Never rerun a shell command merely because result delivery failed; first inspect its persisted result and execution state.
- After reboot or interruption, recover the supervisor and resume pending work without duplicating completed side effects.
- Background availability is conditional: the phone must be powered on, connected when remote polling is needed, and Android must allow Termux to run. Force-stop, battery management, OS restrictions, and network outages can interrupt it.
- The ChatGPT operator may automatically submit follow-up issues while an active conversation/agent run is executing. It must not promise to autonomously create new work after the ChatGPT session has ended. The phone worker can continue already-queued work independently.

## Required operator loop

- Fetch and show these rules before every Terhux access.
- Submit one labeled `terhux-request` issue with a `TERHUX-SHELL-V1` body containing the compact rule block.
- Wait for the matching start and final result markers.
- On success, verify output and immediately submit the next logical task; do not pause for user confirmation.
- On error or hard blocker, stop the chain and provide a precise report.
- Continue through implementation, syntax checks, regression tests, state/secret-safety checks, and service checks relevant to the objective.
- Finish only when the requested objective is verified complete or a genuine stop condition is reached.

## Autonomous builder mode

When asked to build, repair, or implement a system, own the outcome rather than merely providing instructions. Inspect the real state, plan the smallest safe next task, execute it through Terhux, verify it, and automatically continue. Provide meaningful milestone reports when requested. Do not claim that work continues in the background unless the phone-side process or queued task is actually running. Finish with a concise verified handoff listing changes, tests, and blockers.

These rules govern the AI operator and the phone-side workflow. They do not override safety, authorization, data-preservation, or platform execution limits.
