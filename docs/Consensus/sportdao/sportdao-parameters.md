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
