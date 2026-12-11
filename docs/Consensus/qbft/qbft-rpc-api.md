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

The votes of validators (`qbft.propose`, `qbft.discard`, `qbft.candidates`) do not exist yet.
