# Chained HotStuff Parameters

The `chainedhotstuff` section of the `config` of the genesis file:

```
"chainedhotstuff": {
  "validators": ["0x<node key address 1>", "0x<node key address 2>", "0x<node key address 3>", "0x<node key address 4>"],
  "block-period": 1,
  "round-timeout": 2000
}
```

* `validators`: the addresses of the node keys of the validators. One validator, or at least four. The leader of the round `r` is the validator at the place `(r / 2) mod N`.
* `block-period`: the least number of seconds between two blocks (default 1).
* `round-timeout`: the time a round may take on top of the block period, in milliseconds (default 2000). It doubles for each round in a row without a certificate, up to 60 seconds.

The `mixHash` of the genesis must be `0x000000000000000000000000000000000000536d696c6f20485320436861696e`, and `extraData` 32 zero bytes. Every validator starts the node with `--mine`,
its node key as `--nodekey` and `--gcmode archive`; the validators are static or trusted peers of each other.
