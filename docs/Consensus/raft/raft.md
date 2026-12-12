# Raft Consensus

> **Raft is not Byzantine fault tolerant.** One leader decides the order of the blocks. A leader (or any member) which lies, is hacked
> or is run by a dishonest party can write any history it wants, and no other member can detect or prove it. Use Raft only when every
> member belongs to **one operator** who trusts all of them. Never use it for a consortium of parties who do not trust each other, and
> never present the chain as decentralised.

Raft (Ongaro and Ousterhout, 2014) is a crash fault tolerant consensus: a leader which the members elect orders the blocks through a
replicated log, and a block is final when a majority of the members has it. The chain has no forks. It tolerates the loss of a minority
of the members (one of three, two of five), and nothing worse than a crash.

Smilo runs it with the library `go.etcd.io/raft` in the Smilo node (go-smilo). It is chosen by the `raft` key of the genesis file, needs no
smart contract, and is meant for a private chain of one company: a test network, a staging network, an internal ledger.

## How it works

* The members are the addresses of the node keys listed in the genesis (one, or three or more: two are refused). They cannot be added
  or removed yet.
* The leader signs the block its miner built (the signature is in the extra data of the header, as in Clique) and proposes it to the log.
  Every member applies the committed blocks in the order of the log. If two leaders propose a block at one height after an election,
  the first one in the log is applied and the second is dropped, on every member alike.
* The log of a member is a file in its data directory (`raft`). A member which has blocks and no log does not start.

## What it does not do yet

* Add, remove or replace a member; transfer the leadership by order.
* Blocks every less than a second, or no blocks without transactions.
* Announce the blocks to nodes which are not members (they follow through the normal sync, a few seconds later).

The parameters and the genesis file are in [Raft parameters](./raft-parameters), the RPC API in [Raft RPC API](./raft-rpc-api). The source and the
tests are in the [go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/raft.md).
