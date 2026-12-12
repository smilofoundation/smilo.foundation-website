# Raft Parameters

The `raft` section of the `config` of the genesis file:

```
"raft": {
  "members": ["0x<node key address 1>", "0x<node key address 2>", "0x<node key address 3>"],
  "block-period": 1,
  "tick-ms": 200,
  "election-ticks": 10
}
```

* `members`: the addresses of the node keys of the members. One member, or at least three. The id of a member in the cluster is its
  place in the list, from 1.
* `block-period`: the least number of seconds between two blocks (default 1).
* `tick-ms`: the length of a tick of the Raft clock, in milliseconds (default 200).
* `election-ticks`: the ticks without a leader before a member stands for election (default 10, so about two seconds).

The `mixHash` of the genesis must be `0x000000000000000000000000000000000000000000000000536d696c6f2052616674`. Every member starts the
node with `--mine` and its node key as `--nodekey`; the members are static or trusted peers of each other.
