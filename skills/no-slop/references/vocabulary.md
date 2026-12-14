# Vocabulary that compresses intent

You can only ask for what you can imagine, and a word is a compressed
package of intent. Use these to turn a vague quality ask into one concrete
instruction. From Lauren Tan's vocabulary post.

| Term | Meaning | Prompt move |
|---|---|---|
| coyote time | 80–150ms grace window after a threshold, so an input that just missed still lands (platformer jumps, gesture release) | "add coyote time to the gesture release threshold" |
| hitstop | A deliberate ~30–100ms freeze at the moment of impact, giving actions weight | "add a 3-frame hitstop on critical hits" |
| impact frame | 1–3 high-contrast stylized frames at the peak of an action | "insert 1–2 impact frames at the peak of the transition" |
| perceived latency | How fast the system feels, distinct from actual latency | "reduce perceived latency on submit and navigation" |
| optimistic UI | Update the UI as if the mutation succeeded, roll back cleanly on failure | "implement optimistic UI with rollback on error" |
| graceful degradation | When a dependency fails, fall back to a working core instead of crashing | "degrade gracefully when the upstream API times out" |
| progressive disclosure | Essential controls up front; advanced details deferred | "apply progressive disclosure to secondary filters" |
| information scent | How clearly a label signals what lies behind it | "strengthen information scent on nav labels and cards" |
| liveness | Something good eventually happens (jobs run, requests complete) | "check both safety and liveness properties" |
| deadlock freedom | No cycle of tasks can wait on each other forever | "guarantee deadlock freedom via strict lock ordering" |
| linearizability | Every operation takes effect atomically at one point; behaves like a single copy | "this ledger write requires linearizability, not eventual consistency" |
| vacuously true | A universal claim that holds because zero cases satisfy the premise: green tests that checked nothing | "verify none of these invariants are vacuously true" |
