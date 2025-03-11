## 2025-03-11

### Completing workable simulator

I was able to do a first run of the `simulator` driven by Moskstraumen 🚀
However it seems the executable is crashing and the output is not very clear:

```
% RUST_BACKTRACE=1 cabal run blackbox-test -- /Users/arnaud/projects/amaru/amaru/./target/debug/simulator amaru 1 --peer-address=127.0.0.1:3000  --stake-distribution-file data/stake.json

thread 'thread 'mainmain' panicked at ' panicked at simulation/amaru-sim/src/bin/amaru-sim/simulator.rssimulation/amaru-sim/src/bin/amaru-sim/simulator.rs::99:29:
unable to open chain store at ./chain.dbthread '
main' panicked at simulation/amaru-sim/src/bin/amaru-sim/simulator.rs:thread 'main99' panicked at :29:
unable to open chain store at ./chain.db
99simulation/amaru-sim/src/bin/amaru-sim/simulator.rs::29:
unable to open chain store at ./chain.db
stack backtrace:
99:29:
unable to open chain store at ./chain.db
stack backtrace:
stack backtrace:
stack backtrace:
   0: _rust_begin_unwind
   1: core::panicking::panic_fmt
   2: simulator::simulator::bootstrap
   3: tokio::runtime::park::CachedParkThread::block_on
   4: tokio::runtime::context::runtime::enter_runtime
   5: tokio::runtime::runtime::Runtime::block_on
   6: simulator::main
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
   0: _rust_begin_unwind
   1: core::panicking::panic_fmt
   2: simulator::simulator::bootstrap
   3: tokio::runtime::park::CachedParkThread::block_on
   4: tokio::runtime::context::runtime::enter_runtime
   5: tokio::runtime::runtime::Runtime::block_on
   6: simulator::main
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
   0: _rust_begin_unwind
   1: core::panicking::panic_fmt
   2: simulator::simulator::bootstrap
   3: tokio::runtime::park::CachedParkThread::block_on
   4: tokio::runtime::context::runtime::enter_runtime
   5: tokio::runtime::runtime::Runtime::block_on
   6: simulator::main
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
   0: _rust_begin_unwind
   1: core::panicking::panic_fmt
   2: simulator::simulator::bootstrap
   3: tokio::runtime::park::CachedParkThread::block_on
   4: tokio::runtime::context::runtime::enter_runtime
   5: tokio::runtime::runtime::Runtime::block_on
   6: simulator::main
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
blackbox-test: fd:5: Data.ByteString.hGetLine: end of file
{"timestamp":"2025-03-11T17:43:07.629613Z","level":"INFO","fields":{"message":"stage bootstrap ok"},"target":"gasket::runtime","span":{"stage":"pull","name":"stage"},"spans":[{"stage":"pull","name":"stage"}]}
{"timestamp":"2025-03-11T17:43:07.629641Z","level":"INFO","fields":{"message":"switching stage phase","prev_phase":"Bootstrap","next_phase":"Working"},"target":"gasket::runtime","span":{"stage":"pull","name":"stage"},"spans":[{"stage":"pull","name":"stage"}]}
...
```

It does not crash when running standalone and is able to open the DB, so unsure what's going on here. Perhaps something with process control, or the way tokio is initialized? But that seems weird... Next step: Try to just wrap the executable from Haskell side and sned it canned messages. There's probably a need for some integration test on the simulator side.

I also bit the bullet and implemented a change in `chain_selector` to allow having `Genesis` or `Origin` as the `tip` of the chain selection which will mostly be the case, at least initially, for simulations. This rippled all over the chain selection process but did entail drastic refactorings, and lead me to some nice refactoring of the [`find_best_chain`](https://github.com/pragma-org/amaru/blob/032eca86e3320a7390586425073c829b50b12bfd/crates/amaru-consensus/src/consensus/chain_selection.rs#L317) function which was the only place where handling `Genesis` was slightly annoying.

Interestingly, Haskell node has a dedicated type `WithOrigin` isomorphic to `Maybe` that's used every to wrap types that don't exist at `Genesis`. Perhaps something we should consider?

## 2025-03-10

### Fake stake distribution [[#140]](https://github.com/pragma-org/amaru/pull/140)

In order to be able to test the consensus pipeline, whether inside a simulated environment, with Moskstraumen/Maelstrom driver connected to stdin/stdout, or jepsen, with synthetic workload representing various possible scenarios, we need to be able to provide a _test double_ for:

1. the `HasStakeDistribution` interface which is used to validate headers
2. the ledger stage which receives blocks to validate
3. the block fetch stage which calls upstream server(s) to retrieve the header's body once it's been validated.

Today I implemented the stake distribution part: The simulator takes a path to a stake distribution file containing data about the known stake pools, generated from Haskell code that's also used to generate the _block tree_ we'd be testing the consensus with. Took me some time to get up to speed again and reconcile the work-in-progress branch I had, but finally nailed it down. I got hit by a mistake I made in the Haskell side: The `PoolId`  was not serialised correctly, I was actually serializing the VRF Cold key hash. This became obvious when I tried to lookup the pool on the Rust side from the `PoolId`: The `PoolId` is a 28 bytes long hash, whereas the VRF Key hash is 32 bytes! I know I should have written a proper roundtrip property: _Always implement FromJSON/ToJSON together_ to ensure consistency of your represenation.

Next steps:

1. fix the chain selector creation process, in order to be able to start from `Genesis`, which is not currently possible as we expect a concrete `Header` resolved from a `Point`
2. move the block fetching part out of the way, into its own stage, in order to be able to fake it too.
3. connect to SA's tester :rocket:

## 2025-03-07

### Continuous end-to-end tests against PreProd

We've spent some time this week to setup an integration environment for end-to-end tests. The main motivation was to ensure we could automate the snapshots checks that are the primary validation mechanism for the ledger state. The challenge being that those snapshot tests demand to run Amaru against the PreProd network for a few epochs, and then run the tests using the snapshots produced while syncing with the network.

#### Instrumenting Amaru

There's no out-of-the-box way to run Amaru for a fixed time or until a specific event, but thanks to JSON traces being readily available, we can instrument Amaru to do just that with a couple of lines of bash.

```bash
AMARU_TRACE="amaru=debug" cargo run -- --with-json-traces daemon --peer-address=$AMARU_PEER_ADDRESS --network=preprod | while read line; do
  EVENT=$(echo $line | jq -r '.fields.message' 2>/dev/null)
  SPAN=$(echo $line | jq -r '.spans[0].name' 2>/dev/null)
  if [ "$EVENT" == "exit" ] && [ "$SPAN" == "snapshot" ]; then
    EPOCH=$(echo $line | jq -r '.spans[0].epoch' 2>/dev/null)
    if [ "$EPOCH" == "$TARGET_EPOCH" ]; then
      echo "Target epoch reached, stopping the process."
      pkill -INT -P $$
      break
    fi
  fi
done
```

#### Setting up a local peer

The second challenge we faced was to get a reliable and fast-enough connection to a (Haskell) cardano-node to synchronize from. While there are public peers that are available, they are heavily rate-limited and synchronizing the dozen of epochs required by the test scenario would make the test _too slow_.

So instead, we've decided to synchronize from a local node, running in a container. To work, this however requires the node to be _somewhat synchronized_. This being a recurring problem of any client application wanting to perform e2e tests, we've re-used [an existing solution](https://github.com/CardanoSolutions/gh-action-cardano-node-ogmios-docker-sync) to synchronize a node in a [nightly workflow](https://github.com/pragma-org/amaru/blob/main/.github/workflows/NightlySynchronization.yml):

```yaml
uses: CardanoSolutions/gh-action-cardano-node-ogmios-docker-sync@v1.2.2
with:
  db-dir: ${{ runner.temp }}/db-${{ matrix.network }}
  network: ${{ matrix.network }}
  version: ${{ matrix.ogmios_version }}_${{ matrix.cardano_node_version }}
  synchronization-level: ${{ inputs.synchronization-level || 1 }}
```

To make all of this work, we've used a few tricks:

1. We've used Github caches to avoid having to re-synchronize the node on each test run. Instead, we have cron job running twice a day that refresh a cache. The cache is then used by tests in a read-only fashion:

   ```yaml
   id: cache
   uses: actions/cache@v4
   with:
     path: ${{ runner.temp }}/db-${{ matrix.network }}
     key: cardano-node-ogmios-${{ matrix.network }}
     restore-keys: |
       cardano-node-ogmios-${{ matrix.network }}
   ```

2. Github has some restrictions regarding cache accesses, but they _can_ be re-used across workflows. The cache's restore-key must obviously match on the consumer workflow, but also the _path_ into which the cache is being downloaded. Somehow, the output path is part of the cache invalidation strategy.

3. Running a containerized (Haskell) cardano-node is _relatively easy_ once one knows what the right options are and where to find configuration files.

   ```bash
   docker pull ghcr.io/intersectmbo/cardano-node:${{ matrix.cardano_node_version }}
   make HASKELL_NODE_CONFIG_DIR=cardano-node-config NETWORK=${{ matrix.network }} download-haskell-config
   docker run -d --name cardano-node \
     -v ${{ runner.temp }}/db-${{ matrix.network }}:/db \
     -v ${{ runner.temp }}/ipc:/ipc \
     -v ./cardano-node-config:/config \
     -v ./cardano-node-config:/genesis \
     -p 3001:3001 \
     ghcr.io/intersectmbo/cardano-node:${{ matrix.cardano_node_version }} run \
       --config /config/config.json \
       --database-path /db \
       --socket-path /ipc/node.socket \
       --topology /config/topology.json
   ```

4. There are some limits to both the maximum cache storage available per repository (10GB) and the Github runner _hardware requirements_, in particular with the available filesystem space (14GB). On PreProd, the node database weights already around 11GB, leaving little space for (1) growth and (2) the rest of the build (e.g. cargo dependencies). Plus, it creates needlessly large caches that are also slow(er) to download and uncompress. Since Amaru doesn't do full chain-sync, we can actually operate from a _partial immutable database_ by removing immutable chunks that are past a certain point (roughly everything before chunk 3150). This saves us about 8GB:

   ```bash
   name: prune node db
   shell: bash
   working-directory: ${{ runner.temp }}/db-${{ matrix.network }}
   run: |
     rm -f immutable/00*.chunk immutable/01*.chunk immutable/02*.chunk immutable/030*.chunk
   ```

#### Bootstrapping Amaru

As the README shows, bootstrapping Amaru is becoming more and more complicated. To ease the setup, we've computed each of the bootstrapping steps in [a Makefile](https://github.com/pragma-org/amaru/blob/main/Makefile), which comes in handy to define the Github workflow. A nice "help" is shown by default on `make`:

```
❯ make
Targets:
  bootstrap: Bootstrap the node
  dev: Compile and run for development with default options
  download-haskell-config: Download Cardano Haskell configuration for $NETWORK
  import-headers: Import headers from $AMARU_PEER_ADDRESS for demo
  import-nonces: Import PreProd nonces for demo
  import-snapshots: Import PreProd snapshots for demo
  snapshots: Download snapshots

Configuration:
  AMARU_PEER_ADDRESS ?= 127.0.0.1:3000
  HASKELL_NODE_CONFIG_DIR ?= cardano-node-config
  HASKELL_NODE_CONFIG_SOURCE := https://book.world.dev.cardano.org/environments
  NETWORK ?= preprod
```

#### Running snapshot tests in parallel

The last piece to the puzzle was to get the snapshot tests runnable in parallel since this is what `cargo test` typically does. The issue is how each test depends on 2 on-disk snapshots, and thus may open concurrent conflicting connections to the same store, causing the tests to fail arbitrarily. So instead, we know maintain a "pool" of re-usable read-only connections in a thread-safe manner, which ensures that tests can be invoked in any order, with non-conflicting ones even running in parallel:

```rs
pub static CONNECTIONS: LazyLock<Mutex<BTreeMap<Epoch, Arc<RocksDB>>>> =
    LazyLock::new(|| Mutex::new(BTreeMap::new()));

fn db(epoch: Epoch) -> Arc<impl Snapshot + Send + Sync> {
    let mut connections = CONNECTIONS.lock().unwrap();
    connections
        .entry(epoch)
        .or_insert_with(|| {
            Arc::new(
                RocksDB::for_epoch_with(&LEDGER_DB, epoch).unwrap_or_else(|_| {
                    panic!("Failed to open ledger snapshot for epoch {}", epoch)
                }),
            )
        })
        .clone()
}
```

### Weekly simulation testing update (by SA)

I started working on connecting the simulation testing work with Amaru.

So far I got: given AB's prefabricated chain.json block tree, I can
produce a sequence of sync protocol calls (Fwd and Bwd requests, where Bwd
requests are issued when we reach deadends in the tree and there's a
possibility to backtrack). These calls are not actually made against the Amaru
node yet, since that functionality isn't working yet.

Initially my plan was to do this in Clojure using Maelstrom, but given that the
outcome of the
[discussion](https://github.com/pragma-org/amaru/discussions/120) last week is
that there's no "normal" workload to speak of at the moment, I opted for doing
it in Haskell and use the simulation testing prototype (Moskstraumen) instead,
since this gives us more flexibility to do "special" workloads if necessary.

There's some glue code still needed to connect the tests and the Amaru node,
but all the pieces are there. My plan is to start with the Amaru echo example,
since that passes the Maelstrom tests and therefore it should also be able to
pass the Moskstraumen tests. That will prove that all the glue works, and then
whenever the Amaru sync protocol works we can trivially add that to the test
suite.

I also discussed with AB about future steps, which include generalsing to
multiple clients walking the block tree, partitions that can be simulated by
clients stopping to send messages, and correctness criteria in terms of slots.
But this is all still a bit abstract.

## 2025-02-28

### VRF update (by @paweljakubas)

Researched the peculiarities of both versions (`Praos` and `PraosBatchCompat`) in cardano-base. Created PR in cardano-base aiming to create golden tests for both VRFs -> https://github.com/IntersectMBO/cardano-base/pull/519
Also checked the implementations of them in the context of draft they were based on: ver03 and ver13 for `Praos` and `PraosBatchCompat`, respectively.

I have also taken those generated test vectors from cardano-base and incorporated in `txpipe/vrf` repo -> https://github.com/txpipe/vrf/pull/3
for future and proper testing.

## 2025-02-27

### Weekly simulation testing update (by SA)

The highlight of the week is that I finished documenting how the main loop in
the simulator
[works](https://github.com/pragma-org/simulation-testing/blob/main/blog/dist/04-simulation-testing-main-loop.md).

I also started a
[discussion](https://github.com/pragma-org/amaru/discussions/120) about what
the workload (client requests and properties) of the system is supposed to be.
Since there doesn't seem to be a clear answer to this question yet, this is
likely what I'll work on documenting next.

I also stumbled across a
[post](https://building-systems.xyz/deterministic-testing-next-steps/) about
simulation testing in Rust, where somebody claims that using the "sans-io"
technique is key. I don't fully understand sans-io, and the link that the posts
refers to doesn't explain it too well imo. Here's another
[post](https://www.sminez.dev/socrates-is-a-state-machine/) that does a
better job, but i still can't tell what exactly this would simplify/endable in
a simulator?

## 2025-02-26

### Notes on Praos's nonce calculations (@KtorZ)

- When applying a block, we must compute the new evolving nonce:
    - Extract and prefix the block's VRF output with UTF-8 "N" ('N' for Nonce):

      ```
      tagged_vrf = "N" ++ block.vrf_output
      ```

    - Compute $η$ (eta) from a range-extension of the tagged VRF output:

      ```
      eta = blake2b_256(blake2b_256(tagged_vrf))
      ```

    - Combine eta with the current evolving nonce to obtain the new one:

      ```
      blake2b_256(block.evolving_nonce ++ eta)
      ```

  - If `block.slot + randomness_stabilization_window`<sup>1</sup> < `next_epoch.first_slot`
    - then: set candidate nonce to newly computed evolving nonce
    - else: keep candidate nonce unchanged

  - Retain the block header's *ancestor* hash<sup>2</sup>.

- When crossing an epoch boundary, the final epoch nonce can be computed from:
    - the candidate nonce; and
    - the blake2b-256 hash digest of last block's ancestor header from two epochs ago.

  If we refer to the current epoch as `e`, then we have roughly:

  ```
  nonce(e) = blake2b_256(candidate_nonce(e - 1) | blake2b_256(last_block(e - 2).ancestor.header))
  ```

> [!NOTE]
>
> <details><summary>[1] About randomness stabilization window</summary>
>
> The _randomness stabilization window_ corresponds to the number of slots before the next epoch start for which VRF outputs do not contribute to the epoch randomness. This ensures that The randomness for the leader election is somewhat stable when the epoch start (such that an adversary attempting to game the randomness at the end of an epoch cannot influence the schedule for the next epoch).
>
> In Conway onwards, its value is set to: $\lceil\frac{4 \cdot k}{f}\rceil$ ($=$ 172800 slots (48h) on Mainnet).
>
> From Shelley to Babbage, this value was set to $\lceil\frac{3 \cdot k}{f}\rceil$
> </details>
>
> <details><summary>[2] About LABNonce</summary>
> The Haskell's consensus also keep track and rotate a thing called 'LABNonce' where LAB stands for 'Last Applied Block'. It corresponds to the (blake2b-256) hash of the *previous/parent block header hash* of the last applied block. This nonce is only when crossing the _next_ epoch boundary, combined with the candidate nonce for the epoch that just ended.
>
> Technically, we only need the hash of the ancestor of the last block of the previous epoch; but we can't know in advance which block is going to be the last. So in practice, we keep a rolling hash around which we then fix at the epoch boundary (i.e. when the current epoch changes, indicating that we processed the last block of the previous epoch).
> </details>

## 2025-02-25

### Generating chains for testing purposes

* Been working again on a chain generator in `ouroboros-consensus` repository to be used as test data for consensus.
* I switched to strategy whereby the generator tracks SPOs and all the chains that are generated along they way, indexing produced headers by their slot. The goal is to try to generate _Block trees_ which are an artifact useful to represent the evolution of a chain and potential adversarial behaviour a node has to cope with.
* Turns out I am having a hard time generating forks longer than 1 block which is a testimony to the robustness of Ouroboros but still annoying. Browsing the consensus code I noticed they actually implemented some chains generator in the context of Genesis, so it should be possible to reuse those for Amaru. This is the direction I will take now as we really need to make progress on this.

## 2025-02-21

### Rework of the ouroboros crate (by @KtorZ)

I spent some time between yesterday and today's morning to re-shape a bit the `ouroboros` crate. The name is somewhat of a misnomer because there's quite little about Ouroboros in the end in this crate. Rather, it's (now) focused on three areas:

1. A module wrapping the crypto related to Verifiable Random Functions (VRF)
2. A module wrapping the crypto related to Key Evolving Signatures (KES)
3. A module performing different validations on a block header

The latter is arguably the "ouroboros" part. The previous design was somewhat a bit unclear, instantiating a "BlockValidator" wrapping a block header, and providing a method to validate it on multiple dimensions (valid VRF, KES, certificates + few static checks), dispatching sub-validations to internal functions.

The rework mainly consisted in exposing those internal functions as the chosen default API, while still providing a top-level `assert_all` entrypoint to bundle all validations together (and choose, for example, to run them in parallel).

Doing so, I have made the error (1) more granular and scoped by each kind of validation, and (2) more strongly typed, where before they were mostly namespaces with string values.

Besides, more work than I anticipated went into the vrf and kes modules, which felt somewhat inconsistent and not _idiomatic_. So I've opted to embracing some standard Rust traits such as `From`, `TryFrom`, `AsRef` and `Deref` as the basis for the API. In the end, those modules feel like they shouldn't exist within Amaru but be upstreamed to Pallas and be the default API.

## 2025-02-20

### Weekly simulation testing update (by SA)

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

### Weekly simulation testing update (by SA)

The main highlight for this week is that I finished documenting how
Maelstrom works:

  https://github.com/pragma-org/simulation-testing/blob/main/blog/src/02-maelstrom-testing-echo-example.md

I've also added Maelstrom/FoundationDB style "workloads", which group
generation of messages and the property to check into a separate
construct.

I also implemented shrinking, so we can display minimal counterexamples
when an error is found.

I also finish the slides for tomorrow's demo:
  https://excalidraw.com/#room=5a22d1da02dd75fff478,aRtMV0TItYb5nqGFqnYnWg

Finally I had two meetings with Arnaud about pipelining consensus. Which
made me start thinking about:

  1. Can we extract a toy example which has the same characteristics?
  2. How can we introduce pipelining into the simulation without
     breaking determinism, especially if speculative execution is
     involved.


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

## 2025-01-24

### Some notes on Consensus design

Like the rest of Amaru, the consensus is structured as as [gasket](https://lib.rs/crates/gasket) stage leveraging Rust's asynchronous programming model and [tokio](https://lib.rs/crates/tokio) reference implementation. Conceptually, a gasket _Stage_ is part of pipeline that acts upon messages from an upstream component and sends messages to a downstream component.

Here is the current structure of pipeline for consensus, illustrated with simple example of a `RollForward` denoting a new header received from a peer:

```mermaid

sequenceDiagram
   pull ->> consensus : RollForward
   consensus ->> header_validation : validate header
   header_validation -->> consensus : ok
   consensus ->> consensus : chain selection
   consensus ->> fetch : fetch block
   fetch -->> consensus : block
   consensus ->> ledger : forward block
```

The following diagram represents a simplified version of the various "objects" involved and their interactions:

```mermaid

classDiagram
   class Consensus
   link Consensus "https://github.com/pragma-org/amaru/blob/ef2f176e1dadb285a955aac5abb52210232d51d4/crates/amaru/src/consensus/mod.rs#L38" "Link to code"
   class ChainSelector
   link ChainSelector "https://github.com/pragma-org/amaru/blob/ef2f176e1dadb285a955aac5abb52210232d51d4/crates/amaru/src/consensus/chain_selection.rs#L56" "Link to code"
   class HeaderValidation
   link HeaderValidation "https://github.com/pragma-org/amaru/blob/ef2f176e1dadb285a955aac5abb52210232d51d4/crates/amaru/src/consensus/header_validation.rs#L17" "Link to code"
   class Ledger
   class ChainStore {
     <<interface>>
   }
   link ChainStore "https://github.com/pragma-org/amaru/blob/7e67a10e3f547154c4705947762faeb85d445770/crates/amaru/src/consensus/store.rs#L25" "Link to code"
   class Peer
   link Peer "https://github.com/pragma-org/amaru/blob/7e67a10e3f547154c4705947762faeb85d445770/crates/amaru/src/consensus/peer.rs#L22" "Link to code"
   class Fragment {
      Peer peer
      Header anchor
      List[Header] headers
   }
   link Fragment "https://github.com/pragma-org/amaru/blob/7e67a10e3f547154c4705947762faeb85d445770/crates/amaru/src/consensus/chain_selection.rs#L14" "Link to code"
   class Header {
      <<interface>>
   }
   link Header "https://github.com/pragma-org/amaru/blob/7e67a10e3f547154c4705947762faeb85d445770/crates/amaru/src/consensus/header.rs#L10" "Link to code"
   class PeerSession
   link PeerSession "https://github.com/pragma-org/amaru/blob/7e67a10e3f547154c4705947762faeb85d445770/crates/amaru/src/consensus/peer.rs#L22" "Link to code"

   Consensus --> PeerSession
   Consensus --> HeaderValidation
   HeaderValidation --> Ledger
   Consensus *-- ChainSelector
   ChainSelector "1" --> "*" Fragment
   Fragment --> Peer
   Fragment --> "*" Header
   Consensus --> ChainStore
```

### Limitations

There are a lot of limitations and missing features we'll need to address in the short-term. This is non exhaustive and just lists the most glaring ones.

* ChainDB is not part of chain selection logic which it should
* Node does not expose ChainSync so cannot be followed
* Chain DB does not store block bodies, which it should if it must serves BlockFetch
* Node is configured with a single peer, which obviously does not exert any kind of chain selection logic
* No validation is actually performed on the headers. It requires the nonce and accurate stake distribution we need to pull from the ledger, which we don't have yet.
* No considerations of security and adversarial behaviour from peers is being taken care of. This will require bi-directional interactions between the network and consensus layers in order to notify the former about misbehaviours and penalise those peers.
* BlockFetch logic and block validation is wrong
* Interface with the ledger needs to be revisited in order to minimise interactions: The header validaiton only needs stake distribution and updated nonces once per epoch
* ...

### Weekly simulation testing update (by SA)

Had a meeting with Arnaud about connecting my simulation testing work
with his consensus work. Here's a diagram of the main components of the
simulation testing:

  * https://excalidraw.com/#room=7b2a8ed11b568e50603a,YmrFWAZQCKBIiTee5KkhGg

We also looked at Arnaud's "naive block selection" PR:

  * https://github.com/pragma-org/amaru/pull/75

As well as my code so far:

  * https://github.com/pragma-org/simulation-testing/tree/main/moskstraumen/src/Moskstraumen

Here are some of my post-meeting thoughts (where you = Arnaud):

I thought a bit about a, and I think an argument against something like
madsim is: if you rely on it, then something equivalent must exist
in other SUT languages, i.e. Go, TypeScript, etc. You could argue
that Haskell has io-sim, but I'm sure it works quite differently to
madsim, so now you have an integration problem between "async runtime"
(e.g. tokio + madsim) and the simulation testing (request generation,
state machine model checking, LTL liveness checking, etc). What I
mean is that connecting this "async runtime" with the simulation
testing will look slightly different for each programming language
(assuming that there exists something madsim-like to begin with).

Furthermore, if we use different "madsim"s in different languages,
it's going to be a pita to understand those libraries and extend them
to our needs. io-sim is a good example of this problem.

That's why I propose to create a simple deterministic event loop
(i.e. "async runtime"), which by construction integrates well with
the simulation and make that easily portable to whatever SUT language
using whatever concurrency primitives are available there. That way
we own this core part. I know you're worried about having to maintain
a language, but I'd like to stress that the Maelstrom language is
small and has already been ported to many different languages
(including Rust, Go and JavaScript):

  * https://github.com/jepsen-io/maelstrom/tree/main/demo

We can't just use those implementations though, because they are not
necessarily deterministic. But still I'd say it's fairly conservative
in terms of effort. Also like I said, if we can leverage the examples
that Maelstrom already has, but simulation test them instead Jepsen's
black box tests, and show that we can get a massive speed up in terms
of test execution due to simulated time, then we've are in a good spot
(both in terms of testing consensus, but also to explain the benefit
vs the industry standard aka Jepsen).

How to make this event loop performant is a separate issue. I think
the key is Disruptor pipelining, rather than SEDA/gasket, because the
former is deterministic while the latter isn't. Medium term SEDA can
be run with worker pool size of 1, to avoid non-determinism. Longer
term, we probably want to make gasket use Disruptors instead. Immediate
term, like I said, none of this matters because Jepsen/Maelstrom
doesn't rely on determinism, so it's fine.

Btw I've thought and written on the topic of deterministic pipelining
(or an event loop that uses parallelism) over here:

  * https://stevana.github.io/parallel_stream_processing_with_zero-copy_fan-out_and_sharding.html
  * https://stevana.github.io/scheduling_threads_like_thomas_jefferson.html

Both posts mentions SEDA (which gasket is based upon).

Anyhow it seemed like you are only artificially using gasket
stages currently, and the four stages can be combined using function
composition into one stage. My current event loop can be thought of
as a one stage pipeline, so that part should be fine for now as well
(until we figure out how extend the event loop with Disruptors and
properly parallelise the stages).

Regarding your comment about parallelising the whole simulation
itself. A while ago I asked one of the guys from Antithesis how they
do it, and he said they simply generate N seeds and run N simulations in
parallel completely independent from each other, because of randomness,
they'll likely not test the same paths so much. One could try to be
more fancy and remember which seeds have been tested with already
and avoid those, e.g. using a shared bloom filter across the N
simulations, but this something we can think about later.

After this meeting with Arnaud, he organised another one with Santiago
also (who maintains gasket), here are some post-meeting thoughts of
mine:

I think the idea of organising processing in stages, where a stage can
be e.g. read a message from socket, parse, validate, apply business
logic, serialise, write to socket, and the stages run in parallel and
are connected with queues is the "right way" to exploit parallelism
on a single node.

This isn't gasket specific. One of the earliest proponents, that I
know of, of this idea was Jim Gray. If you listen to his Turing
award interview, he says that this is how they built and scaled
databases (using parallelism without losing determinism).

The SEDA paper, which gasket is based upon, by Brewer et al (of CAP
theorem fame) is based on the same idea, however they sacrifice
determinism (perhaps because one key part of the paper is that they can
elastically scale stages which is easier with a thread pool per stage).

Martin Thompson et al's Disruptor "fixes" SEDA by restoring determinism,
but otherwise again crucially depends on stages to achieve pipelining
parallelism. It seems to me that the Disruptor is fine-tuned and
over-provisioned for a specific workload, thus making elastic scaling
less important (if needed they could probably rescale it during
downtime at night).

And now with Clojure's
[async.flow](https://clojure.github.io/core.async/flow.html), we can add
Rich Hickey to the list of proponents of the general idea, although
determinism is lost again. I like async.flow though, because how simple
their stages are. It's literally a function: `input -> state -> (state,
output)`, and a "flow" is merely a directed graph connecting the in and
outputs of said stages together with a source and a sink.

Disruptor's more low-level and imperative, but I think one
can build a higher-level abstraction on top of it that looks
more like async.flow. I've written a bit about this over
[here](https://stevana.github.io/parallel_stream_processing_with_zero-copy_fan-out_and_sharding.html).

If needed, I also think SEDA elastic scaling can be recovered, although
afaik this would require a bit of novel work.  (It could be that Martin
et al have solved this in [Aeron](https://github.com/aeron-io/aeron),
but I find Aeron difficult to understand.) I've written
a bit about this problem and done some experiments
[here](https://stevana.github.io/scheduling_threads_like_thomas_jefferson.html).

## 2025-01-23

### Weekly simulation testing update (by SA)

The main highlight this week is that I finished the simulation testing
[introduction](https://github.com/pragma-org/simulation-testing/blob/main/blog/src/00-introduction.md),
which explains what I'm working on and what the current plan is.

I had a couple of meetings this week. The first one with Arnaud, where I showed
what I got so far and what the plan is, and he seems to agree that it's the
right way forward. The second was an onboarding with the team, were I got a bit
of background about everyone, and this year's milestones and budget was also
shared. Finally, I joined the Amaru maintainer committee, it was very short
because most people were away, but Damien asked if I could show something for
the next demo day and I said I could.

Otherwise I've been continuing to extend the "node language" to add more
features that Maelstrom has. This week I added timeouts for RPC calls, periodic
timers and synchronous RPC calls (this is something that Arnaud also seemed to
need).

To test that these constructs work I implement the Maelstrom examples
(broadcast, CRDT and key-value store) and run the Maelstrom tests. The
key-value store example is still failing on the second part. Once the key-value
store is done, there's one final Maelstrom example (raft), once that's done the
"node language" should be expressive enough. The effort can then shift to
simulating this language (as opposed to deploying it and using Maelstrom). The
Maelstrom results will be used as sanity checks, as well as coverage and
performance baseline.

Next I hope to document how these Maelstrom examples work and show how
simulation testing can be 1000x faster.

## 2025-01-16

### Weekly simulation testing update (by SA)

I started working on a simulation testing library/framework that can be used
for testing the consensus nodes written in Haskell, Go, TypeScript and Rust (or
any other language).

For those unfamiliar with simulation testing, see Will Wilson's Strange Loop
2014 [talk](https://www.youtube.com/watch?v=4fFDFbi3toc) or if you prefer
reading have a look at Tyler Neely's [post](https://sled.rs/simulation.html).

I say library/framework, because I hope that it can be used as both. My goal is
to keep it as small as possible, break it up in stages and document how to
implement each stage in about an afternoon. So the idea is that it should be
possible to port the test library to any other language. But it's also a
framework in that you can test node written in a different programming language
via IPC.

For example the current
[prototype](https://github.com/pragma-org/simulation-testing/moskstraumen/)
that I got is written in Haskell, so I want to be able to import the Haskell
consensus node and test it as a library all in one process. But I also want to
be able to spawn a Rust consensus node and let the test communicate with it via
a pipe (or whatever IPC mechanism), in which case it feels more like a
framework with one process per node. It should also be easy to mix the two,
i.e. test nodes implemented in different languages against each other.

So far I've implemented a small language for writing distributed system nodes.
It's the same language that is used in Jepsen's Maelstrom, which allows for
sending messages, replying, making rpc calls and setting timers.

For those who don't know, Maelstrom was used in a series of distributed systems
challenges designed by [Kyle Kingsbury](https://github.com/jepsen-io/maelstrom)
and [Fly.io](https://fly.io/dist-sys/). It's basically a small framework where
you write your nodes in the small language I mentioned above, and then Jepsen
is used to generate traffic and check the correctness with respect to some
workload/model. Maelstrom spawns the nodes in separate process and uses pipes
to stdin and stdout to send and receive messages to the nodes.

So I've done the same, except I've added an interface between the test driver
and the nodes which can be implemented using pipes, or any other IPC mechanism,
or even bypassing the networking and encoding/decoding of messages completely
if used as a in process library.

The other major difference between what I've done and Maelstrom is that the
simulator that is used to drive the tests is completely deterministic, while
Jepsen (which backs Maelstrom) isn't. Determinism is important for reproducible
test results as well as test case minimisation aka shrinking (which is
something Jepsen cannot do).

Yet another difference is that the simulator can also simulate the passage of
time, which means we don't have to wait for timeouts to happen. Jepsen has to
wait for timeouts in real time, which slows down the tests considerably. It
also cannot be used as a library in-process, which adds additional overhead for
networking and message encoding/decoding.

So far I've implemented enough of the node language to be able to do the two
echo and broadcast (part 1) challenges in Maelstrom. My plan is to implement
all of them and test the nodes that I implement first using Maelstrom and then
test the same node without changing any code using the simulator. This gives us
a baseline for what coverage and testing speed that we can then try to improve
upon!
