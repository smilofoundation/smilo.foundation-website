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
