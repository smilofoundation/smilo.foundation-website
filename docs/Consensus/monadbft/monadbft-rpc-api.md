# MonadBFT RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,monadbft"` (or `--http.api`)
2. `geth attach`

## API Reference

### monadbft.status
The state of the engine on this node: the validators, the view, the leader of the view, the view and the hash of the highest QC, the number of the highest committed block.
```
monadbft.status()
```

### monadbft.validators
The addresses of the validators of the network.
```
monadbft.validators()
```

### monadbft.blsKey
The BLS key of this node and the proof for its address on this chain, which go into the `bls-keys` of a genesis (the same as `geth hotstuffblskey` prints). Only on a node of a chain which has `bls-keys` (it needs the chain id). The console object `monadbft` exists from `v1.17.11.48`; before it the call was the RPC method `monadbft_blsKey`.
```
monadbft.blsKey()
```
