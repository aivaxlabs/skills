# Partial Failure

Use when a chain of AIVAX calls fails mid-way. Some stages have completed; others have not. The agent must decide whether to roll back, skip the failed stage, or report partial state.

## Objective

Leave the account in a state that is either fully consistent with the user's goal, fully rolled back, or explicitly marked as partial — never ambiguous.

## Preconditions

- A pipeline of AIVAX calls was executing.
- One stage failed; earlier stages may have completed.

## Decision Tree

1. What is the actual state of the failed stage and of each completed stage? Inspect it; do not assume that a call that failed client-side had no effect.
2. Is the failed stage optional (the pipeline can still meet the user goal without it)? Skip it. Document the skip.
3. Can the failed stage be retried safely? Retry only when the error is retryable and repeating the stage is safe. See `situations/idempotent-retry.md`.
4. Is recovery not possible and are the completed stages reversible, with their pre-state known? Roll them back. This is the safest path.
5. Did any completed stage produce an irreversible effect (an external side effect, a sent message, a published web chat talk URL)? The pipeline cannot be rolled back. Mark the state as partial and surface the partial result to the user.
6. None of the above? Stop. Do not continue. Surface the partial state and ask the user.

## Actions

1. Capture the exact stage that failed, the error class, and the resource IDs that were created or modified before the failure.
2. For each completed stage, determine if the effect is reversible, optional, or permanent.
3. If rolling back, capture the pre-state for each completed stage (the pipeline should have recorded this; if not, the rollback is unsafe — stop and surface).
4. If skipping, document the skipped stage and the impact on the user-facing result.
5. If marking partial, list exactly which stages completed and which did not, and what the user should do.
6. Update the trace with the failure class, the decision, and the IDs involved.

## Validation

- The account state is one of: rolled back, partial-but-marked, or completed with a documented skip.
- The trace is updated and links to the failed stage.
- The user is informed in plain language of the final state.

## Limits

- Do not continue a failed pipeline hoping the next stage will fix the problem. The next stage usually compounds the failure.
- Do not roll back a stage that has external side effects. Surface instead.
- A pipeline that frequently needs rollback is a pipeline that needs redesign. Add pre-conditions and validation between stages.
