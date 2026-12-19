# QBFT parameters

## Genesis file options

QBFT is switched on by the `qbft` section of the `config` of the genesis file, and by the extra data of the genesis
block, which names the validators. All validators and nodes of a network use the same genesis file.

```json
{
  "config": {
    "chainId": 2017,
    "homesteadBlock": 0, "eip150Block": 0, "eip155Block": 0, "eip158Block": 0,
    "byzantiumBlock": 0, "constantinopleBlock": 0, "petersburgBlock": 0,
    "isSmilo": true, "isGas": true, "isGasRefunded": true,
    "qbft": { "epoch": 30000, "policy": 0, "block-period": 1, "request-timeout": 2000 }
  },
  "extraData": "<the output of geth qbftextradata>",
  "mixHash": "0x00000000000000000000000000000000000000000000536d696c6f2051424654",
  "difficulty": "0x1",
  "gasLimit": "0x20000000",
  "alloc": {}
}
```

### extraData

Make it from the addresses of the validators with the node:

```
geth qbftextradata 0x<validator 1> 0x<validator 2> 0x<validator 3> 0x<validator 4>
```

### mixHash

It has to be `0x00000000000000000000000000000000000000000000536d696c6f2051424654` (the QBFT digest, as in the example above): it
tells the node that the headers are QBFT headers.

### block-period

The least number of seconds between two blocks. Every node uses it to check the time of the blocks, so it should not be
changed once the network runs. The default is `1`.

### request-timeout

The time in milliseconds before the first round of a block gives up and the validators ask for the next one. Each next
round waits `2^round` seconds more, up to 60 seconds. The default is `10000`.

### policy

Which validator proposes: `0` round robin (the default), `1` sticky.

### epoch

The open votes about the validators are dropped at every block whose number divides by `epoch` (default `30000`).

### validator-vote-block

From this block on the validators can be added and removed by vote. Without it they are the ones of the genesis. On a
running chain: the block has to be above the head; stop each node, run `geth init` with the changed genesis file and
start it.

## Running a validator

* Start the node with `--mine` and with the key of the validator as the node key (`--nodekey`).
* The validators find each other through static or trusted peers (`admin_addPeer`, or `StaticNodes`).
* A node which is not a validator follows the chain like any other node.
* The chain makes blocks while a quorum (`ceil(2N/3)`) of the validators runs: with 4 validators, 3 of them; with 7, 5.
  Below that it stops, and goes on when the validators are back.

A genesis file which names no consensus, or more than one, is refused by the node.
