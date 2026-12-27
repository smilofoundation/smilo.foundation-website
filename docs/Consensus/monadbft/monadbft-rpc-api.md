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

## Validator votes (only on a chain with `validator-vote-block`, from `v1.17.11.49`)

There is no `getEvidence` on `monadbft` yet (the next release of its round of work). On a node of a release before `v1.17.11.49` these calls do not exist.

### monadbft.propose
Vote to add (`true`) or to drop (`false`) a validator, in the blocks this node proposes. Kept in memory only. On a chain with `bls-keys` a vote to add carries the BLS key and its proof of the new validator (what `monadbft.blsKey` shows on the new node).
```
monadbft.propose("0x<address>", true)
monadbft.propose("0x<address>", true, "0x<BLS key>", "0x<proof>")
```

### monadbft.discard
Stop voting about an address.
```
monadbft.discard("0x<address>")
```

### monadbft.proposals
What this node votes for.

### monadbft.getVotes
The open votes since the last checkpoint, at a block (`"latest"`).
```
monadbft.getVotes("latest")
```

### monadbft.getValidators
The validators in effect for the next block, at a block.
```
monadbft.getValidators("latest")
```
The answer of `monadbft.status` has `pending`: the list of a checkpoint which is not committed yet.
