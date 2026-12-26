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
The BLS key of this node and the proof for its address on this chain, which go into the `bls-keys` of a genesis (the same as `geth hotstuffblskey` prints). Only on a node of a chain which has `bls-keys` (it needs the chain id). The console object `fasthotstuff` exists from `v1.17.11.48`; before it the call was the RPC method `fasthotstuff_blsKey`.
```
fasthotstuff.blsKey()
```

### fasthotstuff.getEvidence
The proofs of validators which signed two things where an honest one signs one, or sealed a block whose proof does not hold, newest last; `[]` when there is none. Each entry has a `kind` (`proposal`: the leader of a round sealed two blocks of it; `vote`: a validator signed votes for two blocks of one round; `certificate`: two QCs of one round, naming the validators in both; `badproposal`: the leader of a round sealed a block whose QC or AggQC does not verify, whose round does not follow from them, or which extends below the highest QC of its AggQC) and the headers, signatures or QCs, so that someone who did not see the fault can check it. Only what reaches this node is kept: at most 256 entries, 16 for one validator. A timeout is never evidence. From `v1.17.11.46`.
```
fasthotstuff.getEvidence()
```

## Validator votes (only on a chain with `validator-vote-block`, from `v1.17.11.45`)

### fasthotstuff.propose
Vote to add (`true`) or to drop (`false`) a validator, in the blocks this node proposes. Kept in memory only. On a chain with `bls-keys` a vote to add carries the BLS key and its proof of the new validator (what `fasthotstuff.blsKey` shows on the new node).
```
fasthotstuff.propose("0x<address>", true)
fasthotstuff.propose("0x<address>", true, "0x<BLS key>", "0x<proof>")
```

### fasthotstuff.discard
Stop voting about an address.
```
fasthotstuff.discard("0x<address>")
```

### fasthotstuff.proposals
What this node votes for.

### fasthotstuff.getVotes
The open votes since the last checkpoint, at a block (`"latest"`).
```
fasthotstuff.getVotes("latest")
```

### fasthotstuff.getValidators
The validators in effect for the next block, at a block.
```
fasthotstuff.getValidators("latest")
```
The answer of `fasthotstuff.status` has `pending`: the list of a checkpoint which is not committed yet.
