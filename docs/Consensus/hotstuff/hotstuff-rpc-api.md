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

The votes of validators do not exist yet.
