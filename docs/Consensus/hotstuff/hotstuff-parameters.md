# HotStuff parameters

## Genesis file options

HotStuff is switched on by the `hotstuff` section of the `config` of the genesis file, and by the extra data of the genesis
block, which names the validators. All validators and nodes of a network use the same genesis file.

```json
{
  "config": {
    "chainId": 2017,
    "homesteadBlock": 0, "eip150Block": 0, "eip155Block": 0, "eip158Block": 0,
    "byzantiumBlock": 0, "constantinopleBlock": 0, "petersburgBlock": 0,
    "isSmilo": true, "isGas": true, "isGasRefunded": true,
    "hotstuff": { "epoch": 30000, "policy": 0, "block-period": 1, "request-timeout": 2000 }
  },
  "extraData": "<the output of geth qbftextradata>",
  "mixHash": "0x000000000000000000000000000000000000536d696c6f20486f745374756666",
  "difficulty": "0x1",
  "gasLimit": "0x20000000",
  "alloc": {}
}
```

### extraData

The extra data of the header is the one of QBFT. Make it from the addresses of the validators with the node:

```
geth qbftextradata 0x<validator 1> 0x<validator 2> 0x<validator 3> 0x<validator 4>
```

### mixHash

It has to be the HotStuff digest above: it tells the node that the headers are HotStuff headers.

### block-period

The least number of seconds between two blocks. Every node uses it to check the time of the blocks, so it should not be changed
once the network runs. The default is `1`.

### request-timeout

The time in milliseconds before the first view of a block gives up and the validators go to the next one. Each next view waits
`2^view` seconds more, up to 60 seconds. The default is `10000`.

### policy

Which validator leads: `0` round robin (the default), `1` sticky.

### epoch

The open votes about the validators are dropped at every block whose number divides by `epoch` (default `30000`).

### validator-vote-block

From this block on the validators can be added and removed by vote. Without it they are the ones of the genesis. On a running
chain: the block has to be above the head; stop each node, run `geth init` with the changed genesis file and start it.

### bls-block and bls-keys

From `bls-block` on the certificates are BLS aggregates. `bls-keys` has the key and the proof of every validator, under its
address: `{"0x<validator>": {"key": "0x<48 bytes>", "proof": "0x<96 bytes>"}}`. `geth hotstuffblskey --chainid <id>
<datadir>/geth/autonitykeys` prints the entry of a validator. A validator without a key stops the chain at `bls-block`.

## Running a validator

* Start the node with `--mine` and with the key of the validator as the node key (`--nodekey`).
* The validators have to be **connected** through each other (static or trusted peers, `admin_addPeer`, or `StaticNodes`). In a
  full mesh a vote goes to the leader only; a validator which is not a peer of the leader sends to its peers, which pass it on.
* The node writes the file `hotstuff-safety` into its data directory before it votes. Keep it: do not delete it on a validator. If
  it exists and cannot be read the validator does not vote at that height. A validator of a chain with blocks which lost the file
  does not start: restore it, or, accepting that it may vote twice, create the empty file `hotstuff-rejoin` next to it.
* Run validators with `--gcmode archive`: a head which goes back after a crash leaves the validator waiting.
* The chain makes blocks while a quorum (`ceil(2N/3)`) of the validators runs: with 4 validators, 3 of them; with 7, 5.

A genesis file which names no consensus, or more than one, is refused by the node.
