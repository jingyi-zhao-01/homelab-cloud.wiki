# ADR 0007: Bound Triage Retries And Require Tool-Capable OpenHands Models

- Status: Accepted
- Date: 2026-06-12

## Context

`control-plane-triage-agent` is a long-running worker. It polls GitHub Actions,
builds an incident bundle for failed runs, asks OpenHands to diagnose the
failure, and then posts the result to Discord.

During production debugging, the namespace memory graph looked like a memory
leak: memory kept climbing for hours without restarts. At first glance this
looked like "Python RSS never goes down", but the runtime behavior told a more
specific story:

- the same failed GitHub Actions run ids were being triaged over and over
- OpenHands diagnosis was failing repeatedly
- the configured model path had been set to `openrouter/free`
- the failure returned from OpenRouter was effectively "no endpoint available
  for tool use"
- the agent only marks a run as seen after diagnosis and notification complete

That combination means the agent can get stuck in this loop:

1. detect a failed workflow run
2. download logs and build incident context
3. call OpenHands
4. diagnosis fails before completion
5. run is never marked seen
6. next poll cycle treats the same run as new again

This is not best explained as a single naked heap leak. It is better explained
as:

`repeated failed triage work + long-lived process memory not fully returning to the OS`

In other words, the retry behavior amplifies normal long-lived Python/OpenHands
memory retention until it looks like a chronic leak.

## Decision

We will make two design constraints explicit for `control-plane-triage-agent`:

1. triage retries must be bounded and stateful
2. OpenHands must run on a model/provider path that actually supports the tool
   use required by this agent

## Design

### 1. A failed diagnosis must not cause infinite replay

The agent should no longer treat "diagnosis failed before completion" as if the
run had never been seen.

We will extend triage state beyond a flat `seen_run_ids` list and persist enough
metadata to answer:

- how many times this run has already been attempted
- when it is allowed to retry again
- whether it has already been terminalized as `seen_with_failure`
- what the last error class/message was

The target behavior is:

- first failures can retry
- retries should back off
- retries should stop after a bounded threshold
- after the threshold, the run should be recorded as a failed triage outcome,
  not reprocessed forever

This keeps the poller from turning one bad run into unbounded repeated work.

### 2. We distinguish `triaged successfully` from `seen with failure`

The current mental model is too binary:

- success -> `mark_seen`
- everything else -> act as if nothing happened

We need a second terminal bucket:

- `triaged_successfully`
- `seen_with_failure`

`seen_with_failure` means:

- we did inspect this run
- we failed to complete diagnosis/notification enough times
- operators may still need manual follow-up
- the agent should stop retrying it forever

This is still operationally better than pretending the run is brand new every
two minutes.

### 3. Retry policy must be visible in logs

When retries do happen, the logs should make it obvious.

At minimum, logs should include:

- `run_id`
- `attempt_count`
- `next_retry_at` or backoff duration
- whether the run is still retryable or has been terminalized as failure-seen

This makes it much easier to tell the difference between:

- one real new incident
- one bad incident being replayed repeatedly

### 4. Tool-capable model/provider paths are required

This agent is not a plain text completion client. It depends on OpenHands flows
that require tool use / terminal capability.

Because of that, "provider-qualified model string" is not enough by itself.
The configured model path must also be operationally compatible with this
workflow.

`openrouter/free` is not a safe default for this agent because it can route to
providers/endpoints that do not support the required tool-use path. When that
happens, the diagnosis stage fails before the run can be marked complete, which
feeds the retry loop above.

Operationally, the model choice must satisfy both:

- explicit provider prefix
- confirmed support for the tool-use path needed by OpenHands

## Consequences

Benefits:

- one bad run can no longer trigger infinite repeated triage
- memory growth from repeated failed incident assembly should be reduced
- logs become much easier to reason about during incidents
- model misconfiguration becomes easier to spot because the agent contract is
  clearer

Tradeoffs:

- state management becomes more complex than a single `seen_run_ids` list
- some failed runs will stop retrying automatically and require manual review
- retry/backoff policy needs tuning so we do not suppress genuinely transient
  failures too aggressively

## Notes

This ADR does not claim that Python/OpenHands memory retention is irrelevant.
It says the retry storm is the first thing to fix because it is the clearest
amplifier of the observed behavior.

If memory still grows unacceptably after retries are bounded and model routing
is fixed, we should then investigate process-level retention separately with a
cleaner workload.

## Related files

- `apps/control-plane-triage-agent/src/run_time/service.py`
- `apps/control-plane-triage-agent/src/run_time/event_handlers.py`
- `apps/control-plane-triage-agent/src/core/state.py`
- `apps/control-plane-triage-agent/src/core/config.py`
- `apps/control-plane-triage-agent/README.md`
