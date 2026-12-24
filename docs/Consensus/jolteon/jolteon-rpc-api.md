# Jolteon RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,jolteon"` (or `--http.api`)
2. `geth attach`

## API Reference

### jolteon.status
The state of the engine on this node: the validators, the round, the leader of the round, the round and the hash of the highest QC, the number of the highest committed block.
```
jolteon.status()
```

### jolteon.validators
The addresses of the validators of the network.
```
jolteon.validators()
```

## Validator votes (only on a chain with `validator-vote-block`)

### jolteon.propose
Vote to add (`true`) or to drop (`false`) a validator, in the blocks this node proposes. Kept in memory only. On a chain with `bls-keys` a vote to add carries the BLS key and its proof of the new validator (what `jolteon.blsKey` shows on the new node).
```
jolteon.propose("0x<address>", true)
jolteon.propose("0x<address>", true, "0x<BLS key>", "0x<proof>")
```

### jolteon.discard
Stop voting about an address.
```
jolteon.discard("0x<address>")
```

### jolteon.proposals
What this node votes for.

### jolteon.getVotes
The open votes since the last checkpoint, at a block (`"latest"`).
```
jolteon.getVotes("latest")
```

### jolteon.getValidators
The validators in effect for the next block, at a block.
```
jolteon.getValidators("latest")
```
The answer of `jolteon.status` has `pending`: the list of a checkpoint which is not committed yet.
