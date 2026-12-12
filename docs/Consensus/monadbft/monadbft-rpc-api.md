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
