# MonadBFT Parameters

The `monadbft` section of the `config` of the genesis file:

```
"monadbft": {
  "validators": ["0x<node key address 1>", "0x<2>", "0x<3>", "0x<4>"],
  "block-period": 1,
  "round-timeout": 2000,
  "relay": false,
  "validator-vote-block": 1,
  "epoch": 30000,
  "leader-reputation": { "window": 24, "active-weight": 10, "inactive-weight": 1 },
  "bls-keys": { "0x<validator 1>": { "key": "0x<48 bytes>", "proof": "0x<96 bytes>" } }
}
```

* `validators`: the addresses of the node keys. At least four. The leader of the view `v` is the validator at the place `v mod N` (with `leader-reputation`, see below, the place of a schedule).
* `block-period`: the least number of seconds between two blocks (default 1).
* `round-timeout`: the time a view may take on top of the block period, in milliseconds (default 2000). It doubles for each view in a row without a certificate, up to 60 seconds.
* `relay` (optional, default false): the validators pass signed messages on, so that they need only be connected through each other (a line, a ring, a star) instead of being peers of every other one. It costs up to (N-1)(N-2) more copies of each proposal in a full mesh, and is a setting of the whole chain: set it on every validator from the genesis, never on a running chain.
* `validator-vote-block` (optional, left out by default; from `v1.17.11.49`): the first block which may carry a vote to add or drop a validator (at least 1). Without it the validators are the ones of the genesis, for ever, and the headers are the ones of `v1.17.11.48`. With it the validators change by votes in the block headers (`monadbft.propose`), at a checkpoint every `epoch` blocks, by at most one validator an epoch, and a certificate needs a quorum of the old and of the new list until the checkpoint is committed. More than half of the validators have to vote for a change. A node of an older release refuses the first header with a vote. Start the node of a validator you add first: with four validators a fifth needs all four to be up at the checkpoint.
* `epoch` (optional, default 30000, at least 8): the number of blocks between two checkpoints, only with `validator-vote-block`. The open votes are dropped at each checkpoint.
* `leader-reputation` (optional, left out by default, from `v1.17.11.54`): the leaders follow a schedule in which a validator which authored a block in the last `window` blocks has `active-weight` places (default 10) and one which did not has `inactive-weight` (default 1), spread over the cycle; with equal weights it is the rotation. A validator which is down then leads one view in thirty-one with four validators and not one in four, and each view it leads is a timeout. `window` is at least 8, at most 1024 and at least three for each validator; the weights are at most 100 and the first is not below the second. Every validator needs the headers of the blocks of the window to know the leader, so a node which lacks them waits for them. It is part of the genesis and cannot change on a chain which has blocks; the key is read in this section only (in another section it is ignored). A chain whose validators grow by votes needs a window for the largest list. [Details](https://github.com/smilofoundation/go-smilo/blob/master/docs/monadbft.md#leader-reputation).
* `bls-keys` (optional, left out by default): the BLS key and its proof of every validator, from `geth hotstuffblskey --chainid <id> <datadir>/geth/autonitykeys`. With it the QC and the NEC of every block are one aggregate signature of 96 bytes and a bitmap instead of a list of signatures (with 4 validators 136 bytes against 239, with 1000 validators 263 bytes against 44.7 KB), and the TC is a short list of such groups, one for each pair of views (of the tip and of the QC) the timeouts named. There has to be one entry for every validator, and none twice. It is a setting of the whole chain: set it from the genesis on every validator, never on a running chain (a node refuses a changed one, and a node of a release before `v1.17.11.48` ignores it and cannot follow the chain). A vote costs a pairing at the leader, which is more time than an ECDSA vote at every number of validators; no cryptographer has read this construction.

The `mixHash` of the genesis must be `0x0000000000000000000000000000000000000000000000000000536d696c6f204d6f6e6164`, and `extraData` 32 zero bytes. Every validator starts the node with `--mine`,
its node key as `--nodekey` and `--gcmode archive`; the validators are static or trusted peers of each other (or, with `"relay": true`, connected through each other).
