# 21. Author reads are planned by greedy set cover, with ties to the relay seen first

## Status

Accepted

## Context

NIP-65: "When downloading events **from** a user, clients SHOULD use the **write** relays of that user." Reading a set of authors therefore means choosing relays from their outbox (write) lists so that each author is read from up to the redundancy target, with as few relays as possible: every relay is a connection and a subscription. Choosing the fewest relays that cover everyone is the set cover problem, for which no efficient exact method is known, and a feed may follow thousands of authors across hundreds of relays.

The greedy method, which repeatedly takes the relay that reaches the most authors still short of the target, runs in time proportional to the relays times the authors and is close to the best cover in practice. It leaves open which relay to take when two reach equally many, and the answer must not depend on anything but the arguments (ADR-0006).

## Decision

The router plans author reads by greedy set cover. At each step it takes the relay reaching the most authors still below the redundancy target, counts each of those authors as read once more, and stops when no relay reaches such an author. Routes come in the order they were picked.

A tie goes to the relay seen first when walking the authors in input order and each author's outbox in list order. The corpus states the rule (`route-author-reads.json`, ADR-0007), so both implementations break ties alike.

## Consequences

- The same authors and directory always give the same routes, in the same order.
- A plan may use more relays than the smallest possible cover. Finding the smallest is too slow at the sizes a feed reaches, and the difference is small.
- Putting an author earlier in the input, or a relay earlier in an outbox list, can change which of two equal relays is read. That is the caller's ordering, not chance.
- Do not replace the tie-break with a score, a random choice or a sort the corpus does not state.
