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