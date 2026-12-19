# HotStuff RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,hotstuff"` (or `--http.api`)
2. `geth attach`

## API Reference

### hotstuff.getValidators
Returns the validators which validate the block with the given number.
```
hotstuff.getValidators(blockNumber)
```

#### Parameters
`Number|String` - The block number, or the string "latest" for the next block of the chain.

#### Returns
`[]string` - the addresses of the validators.

### hotstuff.getValidatorsAtHash
Returns the validators which validate the block after the block with the given hash: the ones its header names.
```
hotstuff.getValidatorsAtHash(blockHash)
```

#### Parameters
`String` - The hash of the block.

#### Returns
`[]string` - the addresses of the validators.

### hotstuff.propose
Sets what this validator votes for, in the blocks it proposes, from `validator-vote-block` on.
```
hotstuff.propose(address, add)
hotstuff.proposeWithKey(address, true, key, proof)   // from bls-block on, to add a validator
```

#### Parameters
`String` - the address. `Boolean` - `true` to add, `false` to drop. `key`, `proof` - what `hotstuff.blsKey()` gives on the new node.

### hotstuff.discard
Stops voting about an address.
```
hotstuff.discard(address)
```

### hotstuff.proposals
What this node votes for.
```
hotstuff.proposals
```

### hotstuff.getVotes
The validators and the open votes at a block.
```
hotstuff.getVotes(blockNumber)
```

### hotstuff.blsKey
The BLS key of this node and its proof.
```
hotstuff.blsKey()
```

### hotstuff.getEvidence
The proofs of validators which signed two things where an honest one signs one, newest last.
```
hotstuff.getEvidence()
```

Whoever reaches the `hotstuff` namespace of a validator steers its vote: do not expose it.
