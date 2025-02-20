## 2025-02-20

### Weekly simulation testing update by SA

Shelved the work on coverage and coverage-guidence for now, because
with the merger of AB's PR:
https://github.com/pragma-org/amaru/pull/114/files , the work to combine his
and my work has taken priority. During the implementors
[meeting](https://github.com/pragma-org/amaru/discussions/91) we also decided
to demo something in this regard for the next demo day.

AB mentioned that he still finds the implementation of the test driver
unclear, so I started thinking about how to document that (it's a natual
continuation of my previous posts).

We also had a meeting about doing a trial with Antithesis. Seems everybody
thinks it's a good idea and we'll go ahead with it.

In the light of this, as well as me starting to work more closely with the
consensus node, I got a question:

  What is the workload (request generator and property) that is supposed to be
  checked?

In addition, and I raised this in the chat on two occasions: 

  What are the faults under which the above workload is valid?

I'm not saying we need the answer to these questions now, but it would be good
to start working on defining these things in detail. Note that
both Jepsen/Maelstrom and Antithesis have the concept of workload and faults,
so these questions need to be answered if we want to get further with those
tests.

The current plan for the demo is to use a generator which picks a path through
a pregenerated "block tree" (because block forging isn't implemented yet) and
have the property be: the "tip" we end up on is the same as the block we last
picked in the generator.

This feels a bit off to me, because we are writing a system test without having
the whole system. Also the clients, making the generated requests, are the
"block forging" nodes rather than something that looks like a real client (from
Jepsen's perspective), i.e. something that uses the system as a blackbox (send
an input and gets an output). The property we are checking is a liveness
property, but what is it for? Liveness properties are typically there to
support some safety property. What is the safety property?

I understand that maybe a safety property doesn't make sense at the current
stage of the implementation (e.g. without "block forging"), but when I asked AB
to sketch an future scenario when the whole system is implemented: what would
be a safety property then? I.e. what is a guarantee we can give a client/user
of the system, which is useful for them to building something useful with. I
got:

> The core property we need to test for is really the consensus property (or
> rather properties) the main one being: al honest nodes in the network
> ultimately converge to the same chain in no more than k blocks given there’s
> less than 50% adversarial stake

Which again is a liveness property, which by itself seems useless to a
client/user. Or with other words: given this core property, what minimal use
case can a client construct?

Compare this with:

  * https://jepsen.io/analyses/tendermint-0-10-2
    ([comments](https://news.ycombinator.com/item?id=15175984))
  * https://jepsen.io/analyses/radix-dlt-1.0-beta.35.1
    ([comments](https://news.ycombinator.com/item?id=30221187))

If you look under "test design" you see that in the Tendermint case the
workload was a "CAS register" and a "Set of values", these are standard
workloads that already exist in Jepsen can are shared to test many different
databases. Or for Radix a sort of "bank account transfer" workload was used,
which could be translated to the standard "list-append" workload.

On top of the guarantee that we got a working CAS register we can start
building useful things, i.e. more complicated atomic datastructutres. Or if we
know that we can transfer funds between accounts withot creating or destroying
funds in the process, then that's also useful as a basis to build upon.

I don't see what the equivalent in the Amaru case is. Again it doesn't have to
be possible to run the workload with the current implementation, but where are
we heading? What workload should eventually be possible to run?

## 2025-02-13

### Weekly simulation testing update (by SA)

I finished documenting the sources of non-determinism in the
Maelstrom/Jepsen approach and sketched a high-level plan on how to fix
the problem:

  https://github.com/pragma-org/simulation-testing/blob/main/blog/src/03-simulation-testing-echo-example.md

Other than that I presented what I've done so far at the Amaru demo and
I reviewed Arnaud's first PR that tries to connect what he has done with
consensus and I've done with simulation testing.

I also started on the last Maelstrom example: Raft. I had to extend the
node language with a PRNG (for random sleeps to avoid contention) and a
way of getting the current time (to set/reset leader election
deadlines).

Next up I'd like to work on adding a way to report coverage from within
the SUT, and potentially use that to drive the generation (a la
coverage-driven fuzzers).

## 2025-02-10

### Connecting [simulation-testing](https://github.com/pragma-org/simulation-testing) and [amaru](https://github.com/pragma-org/amaru) (by AB)

Started work towards connecting simulation testing and amaru, first as a slow but "simple" out-of-process test environment that talks to the SUT through stdin/stdout.
I have created a new crate with a new executable `amaru-sim` for that purpose, and then spent some time trying to get the ingress part right. The [maelstrom-node](https://github.com/sitano/maelstrom-rust-node) seems quite promising as it contains already types and logic to fly around messages, connect nodes, run various parts asynchronously, etc. The [protocol](https://github.com/jepsen-io/maelstrom/blob/main/doc/protocol.md) is quite simple but I wasted some time fiddling around with serde, and how to deserialize the `MessageBody` which can contain reserved fields plus any other fields for payload.

Initially I had an `enum Content` with 2 variants, one for roll forward and one for rollbacks, but the `MessageBody` deserializer did not like the default layout, so I serialized those `untagged` which unfortunately does not work if there are multiple variants! I ended up with two different `structs` discrimniated by a custom `type` field.



## 2025-02-07

### Linking spans across stages (by AB)

In the [Observability ADR](https://github.com/pragma-org/amaru/blob/7bf5c8d2b07557e17e861cc0c27c4d6351371eef/engineering-decision-records/007-observability.md#L1) we advocates for the liberal use of `spans` to record execution traces for all Amaru components. While working on multi-stage consensus I realised the way we are using leads to make each stage its own silo which is reflected in Jaeger UI. It would be much more helpful to be able to trace and display all the steps across various stages.

This was implemented by threading a `Span` structure along each `Stage` which works but is quite inelegant. There should be a way to make that threading transparent to the developer so that one does not have to care to pass it around in messages and could just pull it from the current stage it's in.

## 2025-02-06

### Slimer logs for consensus (by AB)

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

### Consensus <-> Ledger pipeline (by AB)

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
