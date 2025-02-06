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
