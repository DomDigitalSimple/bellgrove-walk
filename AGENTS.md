# Agent Instructions

## Engineering, UX and System Resilience Standards

Proactively consider these techniques when planning, designing, developing, reviewing, debugging or optimising software:

- **Coyote time:** Allow brief, forgiving interaction windows where appropriate; never weaken authorisation, validation or transaction boundaries.
- **Hitstop and impact frames:** Use purposeful microinteractions to communicate significant actions and outcomes without blocking usability; respect reduced motion.
- **Perceived latency:** Improve both measured performance and perceived responsiveness.
- **Optimistic UI:** Provide immediate feedback for safe, reversible operations, with rollback and reconciliation on failure; never present unconfirmed consequential outcomes as completed.
- **Graceful degradation:** Preserve useful, safe functionality during partial failures, outages and dependency loss; expose limitations truthfully.
- **Progressive disclosure:** Reveal complexity contextually, keeping essential actions and information discoverable.
- **Information scent:** Make navigation, labels and actions clear, predictable and discoverable.
- **Liveness:** Ensure asynchronous operations make progress under stated assumptions or terminate with actionable feedback.
- **Deadlock freedom:** Prevent circular waits and permanently blocked processing states.
- **Linearizability:** Preserve a single real-time-respecting order of concurrent operations where correctness requires it; retain authoritative server state.
- **Vacuous truth:** Identify assertions, empty test cases and validations that pass without exercising meaningful behaviour.

Apply selectively, not indiscriminately. Preserve existing project constraints, accessibility, security, data integrity and design-system conventions. Verify intended outcomes empirically using representative user journeys, measurements, failure/recovery scenarios, concurrency checks and meaningful regression tests as applicable. Passing tests alone does not establish that the intended objective has been achieved.
