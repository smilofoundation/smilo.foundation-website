# QBFT RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,qbft"` (or `--http.api`)
2. `geth attach`

## API Reference

### qbft.getValidators
Returns the validators which validate the block with the given number.
```
qbft.getValidators(blockNumber)
```

#### Parameters
`Number|String` - The block number, or the string "latest" for the next block of the chain.

#### Returns
`[]string` - the addresses of the validators.

### qbft.getValidatorsAtHash
Returns the validators which validate the block after the block with the given hash: the ones its header names.
```
qbft.getValidatorsAtHash(blockHash)
```

#### Parameters
`String` - The hash of the block.

#### Returns
`[]string` - the addresses of the validators.

### qbft.propose
Sets what this validator votes for, in the blocks it proposes, from `validator-vote-block` on. It is kept in memory: a
restart forgets it.
```
qbft.propose(address, add)
```

#### Parameters
`String` - the address. `Boolean` - `true` to add, `false` to drop.

### qbft.discard
Stops voting about an address.
```
qbft.discard(address)
```

### qbft.proposals
What this node votes for.
```
qbft.proposals
```

### qbft.getVotes
The validators and the open votes at a block.
```
qbft.getVotes(blockNumber)
```

Whoever reaches the `qbft` namespace of a validator steers its vote: do not expose it.
