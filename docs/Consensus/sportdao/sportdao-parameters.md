# Sport DAO parameters

## CLI options

### Block period

`--smilobftdao.blockperiod 1`

The minimum number of seconds between the time stamps of two blocks. Every node checks it, so it should not change after a
network has settled on a value. Without the flag nodes check no minimum, and a proposer puts one second between blocks
(from `v1.17.11.26`).

Releases before `v1.17.11.26` ignored this flag and used the value of `--smilobft.blockperiod` (1 by default). A chain
which was started with the flag was built with that value: on upgrade, drop the flag or set it to 1.

### Request timeout

`--smilobftdao.requesttimeout 10000`

The time in milliseconds after which a round which did not finish is followed by another one. The timeout grows as it is
hit more often; this is its minimum. The default is `10000` (from `v1.17.11.26`; before it was zero when the flag was not
given).

## Genesis file options

`genesis.json` has a section of the engine in `config`:

```
{
    "config": {
        "sportdao": {
            "epoch": 30000,
            "policy": 0
        },
        ...
    },
    ...
}
```

### Epoch

The number of blocks after which pending votes are dropped.

### Policy

How the proposer is chosen. `0`, round robin: the next validator in turn. `1`, sticky: the same validator until it fails.

## The users of the Autonity contract

`config.autonityContract.users` lists the accounts of the Autonity contract, each with a `type`: `validator`, `stakeholder` or `participant`.
From `v1.17.11.38` only the users of type `validator` are validators of the chain: the genesis block lists them, in the order of the users, as
the validators of block 1, and the contract holds the same list from block 2 on. A stake holder or a participant runs no validator and is
no member of the committee. A genesis whose users have no validator is refused.

Before `v1.17.11.38` the genesis block listed every user as a validator, so a chain with a stake holder waited for the votes of a node
which does not run, and a node which read the genesis file again at its next start refused it. The genesis hash of a chain whose users
include a stake holder or a participant is another one with this release (a chain whose users are all validators keeps its hash).
