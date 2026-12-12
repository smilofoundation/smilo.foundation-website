# MonadBFT Parameters

The `monadbft` section of the `config` of the genesis file:

```
"monadbft": {
  "validators": ["0x<node key address 1>", "0x<2>", "0x<3>", "0x<4>"],
  "block-period": 1,
  "round-timeout": 2000
}
```

* `validators`: the addresses of the node keys. At least four. The leader of the view `v` is the validator at the place `v mod N`.
* `block-period`: the least number of seconds between two blocks (default 1).
* `round-timeout`: the time a view may take on top of the block period, in milliseconds (default 2000). It doubles for each view in a row without a certificate, up to 60 seconds.

The `mixHash` of the genesis must be `0x0000000000000000000000000000000000000000000000000000536d696c6f204d6f6e6164`, and `extraData` 32 zero bytes. Every validator starts the node with `--mine`,
its node key as `--nodekey` and `--gcmode archive`; the validators are static or trusted peers of each other.
