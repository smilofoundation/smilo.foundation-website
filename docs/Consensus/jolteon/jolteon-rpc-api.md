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
