# Chained HotStuff Parameters

The `chainedhotstuff` section of the `config` of the genesis file:

```
"chainedhotstuff": {
  "validators": ["0x<node key address 1>", "0x<node key address 2>", "0x<node key address 3>", "0x<node key address 4>"],
  "block-period": 1,
  "round-timeout": 2000,
  "relay": false,
  "validator-vote-block": 1,
  "epoch": 30000,
  "leader-reputation": { "window": 24, "active-weight": 10, "inactive-weight": 1 },
  "bls-keys": {
    "0x<validator 1>": { "key": "0x<48 bytes>", "proof": "0x<96 bytes>" },
    "0x<validator 2>": { "key": "0x<48 bytes>", "proof": "0x<96 bytes>" }
  }
}
```

* `validators`: the addresses of the node keys of the validators. One validator, or at least four. The leader of the round `r` is the validator at the place `(r / 2) mod N`.
* `block-period`: the least number of seconds between two blocks (default 1).
* `round-timeout`: the time a round may take on top of the block period, in milliseconds (default 2000). It doubles for each round in a row without a certificate, up to 60 seconds.
* `relay` (optional, default false): the validators pass signed messages on, so that they need only be connected through each other (a line, a ring, a star) instead of being peers of every other one. It costs up to (N-1)(N-2) more copies of each proposal in a full mesh, and is a setting of the whole chain: set it on every validator from the genesis, never on a running chain.
* `validator-vote-block` (optional, left out by default): the first block which may carry a vote to add or drop a validator (at least 1). Without it the validators are the ones of the genesis, for ever. With it the validators change by votes in the block headers (`chainedhotstuff.propose`), at a checkpoint every `epoch` blocks, by at most one validator an epoch, and the change counts once its checkpoint is committed; until then a certificate needs a quorum of the old list and of the new one. The genesis needs at least four validators. It is a setting of the whole chain: set it from the genesis (block 0) on every node, and never add, change or remove it on a chain which has blocks (the node refuses to start). See [the voting page](https://github.com/smilofoundation/go-smilo/blob/master/docs/validator-voting.md#jolteon-and-chained-hotstuff).
* `epoch` (optional, default 30000, at least 8): the number of blocks between two checkpoints, only with `validator-vote-block`. The first checkpoint is the first multiple of `epoch` at or after `validator-vote-block`. The open votes are dropped at each checkpoint.
* `leader-reputation` (optional, left out by default, from `v1.17.11.52`): the leaders follow a schedule in which a validator which authored a block in the last `window` blocks has `active-weight` places (default 10) and one which did not has `inactive-weight` (default 1), spread over the cycle; with equal weights it is the rotation. A validator which is down then leads one round in thirty-one with four validators and not one in four. `window` is at least 8, at most 1024 and at least three for each validator; the weights are at most 100 and the first is not below the second. Every validator needs the headers of the blocks of the window to know the leader, so a node which lacks them waits for them. It is part of the genesis and cannot change on a chain which has blocks; the key is read in this section only (in another section it is ignored). A chain whose validators grow by votes needs a window for the largest list. [Details](https://github.com/smilofoundation/go-smilo/blob/master/docs/chainedhotstuff.md#leader-reputation).
* `bls-keys` (optional, left out by default): the BLS key and its proof of every validator, from `geth hotstuffblskey --chainid <id> <datadir>/geth/autonitykeys`. With it the QC of every block is one aggregate signature of 96 bytes and a bitmap instead of a list of signatures (with 4 validators 136 bytes against 239, with 1000 validators 263 bytes against 44.7 KB), and the TC is a short list of such groups. There has to be one entry for every validator, and none twice. It is a setting of the whole chain: set it from the genesis on every validator, never on a running chain (a node refuses a changed one). The leader checks each vote with a pairing, which costs more time than an ECDSA vote at every number of validators; no cryptographer has read this construction. See [the engine page](https://github.com/smilofoundation/go-smilo/blob/master/docs/chainedhotstuff.md#bls-aggregate-certificates).

The `mixHash` of the genesis must be `0x000000000000000000000000000000000000536d696c6f20485320436861696e`, and `extraData` 32 zero bytes. Every validator starts the node with `--mine`,
its node key as `--nodekey` and `--gcmode archive`; the validators are static or trusted peers of each other (or, with `"relay": true`, connected through each other).
