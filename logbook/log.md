## 2025-02-06

### Slimer logs for consensus

Consensus pipeline has been split in two parts, with ledger's block validation in between, so it now looks like:

```mermaid
flowchart LR
  id1[receive & process header] --> id2[validate block]
  id2[validate block] --> id3[store & forward block]
```

The last stage is currently just used for logging the outcome of the block validation, but we'll next plug in block storage and peer forwarding, which is the most involved part as we'll need to implement chain sync and block fetch protocol servers.

A possible solution to the "error handling" problem we outlined yesterday would be to use some _state versioning_ scheme, similar to how MVCC works in Databases. We could leverage the fact that headers contain a reference to their parent, and _snapshot_ the state indexed by header hash:

* When a header $H_1$ is received, we validate it and compute a candidate chain, then download/validate block, etc.
* The candidate chain $C_1$ is tracked in the `ChainSelector` as one possible future of the selected chain
* When another header $H_2$ is received, there are several options:
  * the new header has $H_1$ as parent and $H_1$ processing has finished: we can proceed with $H_2$, creating a new candidate chain indexed by it
  * the new header has $H_1$ as parent and $H_1$ is still in the pipeline: this means we need to wait so we can _retry_ the stage until $H_1$ is no longer in the pipeline
  * the new header has not $H_1$ as parent: this means we have a possible fork, we proceed with $H_2$ processing, creating a new candidate chain indexed by it
* When header $H_1$ reaches the end of the pipeline, we need to update _atomically_ the chain state from the candidate chain induced by it, depending on the longest chain rule

S. suggested this is something [Scott Wlaschin](https://scottwlaschin.com) talked at length about, and we make a small experiment to study the problem and how to solve it.

While working on this, I also tried to clean up and organise logs and spans in a better way. An small problem is that by splitting the pipeline in several stages, we lose "automatic" span computations for the various steps, so we need to reconstruct that in some ways, possibly passing down spans through the various stages?

## 2025-02-05

### Consensus <-> Ledger pipeline

Started working on implementing block validation in the pipeline of consensus. Currently, the consensus just outputs the result of chain selection from header received (or rollbacks) as an event sent to the ledger, hence the actually validity of the block is not checked. The chain selected should be only considered a _candidate_ until the block is deemed valid, and then the chain can be selected and forwarded to downstrem peers (eg. _followers_).
  * I leave aside the issue of _consensus pipeline_ which speeds up delivery of blocks by making them available to _followers_ _before_ they have been validated, which requires specific conditions to be triggered

The following diagram represents the main steps of the pipeline to validate new block:

```mermaid
flowchart TD
    id1[receive header] --> id2[store header]
    id2[store header] --> id3[validate header]
    id3[validate header] --> id4[select chain]
    id4[select chain] --> id5[download block]
    id5[download block]  -->  id6[validate block]
    id6[validate block] --> id7[store block]
    id7[store block] --> id8[forward chain]
```

Currently, there's a single gasket stage for the whole of consensus and the validation result of the block is ignored.

I want to implement the ledger's block validation as an intermediate processing stage, which implies splitting the current monolithic consensus process. This is relatively straightforward so far, but there's a particular challenge which I don't know (yet) how to solve with gasket: How to ensure a failure to validate the block by the ledger cancel the whole _pipeline_?

In other words, the chain selection pipeline must be _transactional_: a failure in any step should rollback any change in the overall state. Moreover, this failure should be reported to the upstream network layer so that the "adversarial" peer can be sanctioned accordingly, usually by killing the connection.

An obvious option is to share some state between the various stages and have a downstream failure modify the changes to the state that happened before. This won't work if the steps are run in parallel and will only lead to race conditions and concurrency bugs. In Haskell this issue is solved by working with _Software Transactional Memory_ effects, but we don't have that available here!
