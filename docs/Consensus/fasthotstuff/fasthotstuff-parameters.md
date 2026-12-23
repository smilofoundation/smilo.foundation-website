# Fast-HotStuff Parameters

The `fasthotstuff` section of the `config` of the genesis file:

```
"fasthotstuff": {
  "validators": ["0x<node key address 1>", "0x<2>", "0x<3>", "0x<4>"],
  "block-period": 1,
  "round-timeout": 2000,
  "relay": false
}
```

* `validators`: the addresses of the node keys. One validator, or at least four. The leader of the round `r` is the validator at the place `r mod N`.
* `block-period`: the least number of seconds between two blocks (default 1).
* `round-timeout`: the time a round may take on top of the block period, in milliseconds (default 2000). It doubles for each round in a row without a certificate, up to 60 seconds.
* `relay` (optional, default false): the validators pass signed messages on, so that they need only be connected through each other (a line, a ring, a star) instead of being peers of every other one. It costs up to (N-1)(N-2) more copies of each proposal in a full mesh, and is a setting of the whole chain: set it on every validator from the genesis, never on a running chain.

The `mixHash` of the genesis must be `0x0000000000000000000000000000536d696c6f2046617374486f745374756666`, and `extraData` 32 zero bytes. Every validator starts the node with `--mine`,
its node key as `--nodekey` and `--gcmode archive`; the validators are static or trusted peers of each other (or, with `"relay": true`, connected through each other).
