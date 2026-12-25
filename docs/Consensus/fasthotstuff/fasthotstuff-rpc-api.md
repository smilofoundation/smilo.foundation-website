# Fast-HotStuff RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,fasthotstuff"` (or `--http.api`)
2. `geth attach`

## API Reference

### fasthotstuff.status
The state of the engine on this node: the validators, the round, the leader of the round, the round and the hash of the highest QC, the number of the highest committed block.
```
fasthotstuff.status()
```

### fasthotstuff.validators
The addresses of the validators of the network.
```
fasthotstuff.validators()
```

### fasthotstuff.blsKey
The BLS key of this node and the proof for its address on this chain, which go into the `bls-keys` of a genesis (the same as `geth hotstuffblskey` prints). Only on a node of a chain which has `bls-keys` (it needs the chain id).
```
fasthotstuff.blsKey()
```

## Validator votes (only on a chain with `validator-vote-block`, from `v1.17.11.45`)

### fasthotstuff.propose
Vote to add (`true`) or to drop (`false`) a validator, in the blocks this node proposes. Kept in memory only. On a chain with `bls-keys` a vote to add carries the BLS key and its proof of the new validator (what `fasthotstuff.blsKey` shows on the new node).
```
fasthotstuff.propose("0x<address>", true)
fasthotstuff.propose("0x<address>", true, "0x<BLS key>", "0x<proof>")
```

### fasthotstuff.discard
Stop voting about an address.
```
fasthotstuff.discard("0x<address>")
```

### fasthotstuff.proposals
What this node votes for.

### fasthotstuff.getVotes
The open votes since the last checkpoint, at a block (`"latest"`).
```
fasthotstuff.getVotes("latest")
```

### fasthotstuff.getValidators
The validators in effect for the next block, at a block.
```
fasthotstuff.getValidators("latest")
```
The answer of `fasthotstuff.status` has `pending`: the list of a checkpoint which is not committed yet.
