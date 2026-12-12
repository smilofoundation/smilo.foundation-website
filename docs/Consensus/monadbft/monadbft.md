# MonadBFT Consensus

MonadBFT (Jalalzai, Babel, Komatovic, Klenze, Das, Elsheimy, Setrin, Bergschneider and Gilkalaye, 2025) is a chained BFT consensus of the HotStuff and Jolteon family, with fixed validators and immediate
finality. Smilo has it in the Smilo node (go-smilo), chosen by the `monadbft` key of the genesis file. It needs no smart contract.

## What it adds to Jolteon

* **Tail-forking resistance.** When a view fails, the next leader must propose again the block which most validators voted for (the "high tip" of the timeout certificate), so a block which f+1 correct validators voted for cannot be dropped by a leader which only wants the slot.
* **The no-endorsement certificate (NEC).** If the leader cannot get that block, validators which did not vote for it sign a no-endorsement; with a quorum of them the leader proposes a fresh block instead.
* **Speculative commit.** A block is committed speculatively when its own view certifies it (the `safe` tag), and for good with the next block (the `finalized` tag).
* **Votes to two leaders.** Each vote goes to the leader of the view and of the next one.

The quorum is `ceil(2N/3)`; the leader of the view `v` is the validator `v mod N`; at least four validators.

## What it does not do yet

* The backup QCs (leader fault isolation) and the QC made from the votes of timeout messages: the paper makes them an optimization of latency.
* BLS aggregation, changing the validators, accountability.
* Run every validator with `--gcmode archive`.

The parameters and the genesis file are in [MonadBFT parameters](./monadbft-parameters), the RPC API in [MonadBFT RPC API](./monadbft-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/monadbft.md).
