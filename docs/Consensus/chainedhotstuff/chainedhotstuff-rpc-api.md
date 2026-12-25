# Chained HotStuff RPC API

## Getting Started

1. Run the node with `--rpcapi "eth,net,web3,chainedhotstuff"` (or `--http.api`)
2. `geth attach`

## API Reference

### chainedhotstuff.status
The state of the engine on this node: the validators, the round, the leader of the round, the round and the hash of the highest QC, the number of the highest committed block.
```
chainedhotstuff.status()
```

### chainedhotstuff.validators
The addresses of the validators of the network.
```
chainedhotstuff.validators()
```

### chainedhotstuff.getEvidence
The proofs of validators which signed two things where an honest one signs one, newest last; `[]` when there is none. Each entry has a `kind` (`proposal`: the leader of a round sealed two blocks of it; `vote`: a validator signed votes for two blocks of one round; `certificate`: two QCs of one round, naming the validators in both) and the two headers, signatures or QCs, so that someone who did not see the fault can check it. Only what reaches this node is kept: at most 256 entries, 16 for one validator. A timeout is never evidence.
```
chainedhotstuff.getEvidence()
```

## Validator votes (only on a chain with `validator-vote-block`)

### chainedhotstuff.propose
Vote to add (`true`) or to drop (`false`) a validator, in the blocks this node proposes. Kept in memory only. On a chain with `bls-keys` a vote to add carries the BLS key and its proof of the new validator (what `chainedhotstuff.blsKey` shows on the new node).
```
chainedhotstuff.propose("0x<address>", true)
chainedhotstuff.propose("0x<address>", true, "0x<BLS key>", "0x<proof>")
```

### chainedhotstuff.discard
Stop voting about an address.
```
chainedhotstuff.discard("0x<address>")
```

### chainedhotstuff.proposals
What this node votes for.

### chainedhotstuff.getVotes
The open votes since the last checkpoint, at a block (`"latest"`).
```
chainedhotstuff.getVotes("latest")
```

### chainedhotstuff.getValidators
The validators in effect for the next block, at a block.
```
chainedhotstuff.getValidators("latest")
```
The answer of `chainedhotstuff.status` has `pending`: the list of a checkpoint which is not committed yet.
