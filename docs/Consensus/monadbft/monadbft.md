# MonadBFT Consensus

MonadBFT (Jalalzai, Babel, Komatovic, Klenze, Das, Elsheimy, Setrin, Bergschneider and Gilkalaye, 2025) is a chained BFT consensus of the HotStuff and Jolteon family, with fixed validators and immediate
finality. Smilo has it in the Smilo node (go-smilo), chosen by the `monadbft` key of the genesis file. It needs no smart contract.

## What it adds to Jolteon

* **Tail-forking resistance.** When a view fails, the next leader must propose again the block which most validators voted for (the "high tip" of the timeout certificate), so a block which f+1 correct validators voted for cannot be dropped by a leader which only wants the slot.
* **The no-endorsement certificate (NEC).** If the leader cannot get that block, validators which did not vote for it sign a no-endorsement; with a quorum of them the leader proposes a fresh block instead.
* **Speculative commit.** A block is committed speculatively when its own view certifies it (the `safe` tag), and for good with the next block (the `finalized` tag).
* **Votes to two leaders, and fast recovery** (from `v1.17.11.51`). Each vote goes to the leader of the view and of the next one. The leader of a view counts the votes sent to it, makes the QC of its own view and broadcasts it (the *backup QC*, message code 12), so a leader which fails after its predecessor proposed costs one timeout and not two (*leader fault isolation*). A quorum of the tip votes carried by the timeout messages is a QC too, made before a timeout certificate. A QC is checked once, from any peer (with a relay), within a budget for each sender. **A new message and a vote to a second leader: validators of a release before `v1.17.11.51` refuse the message and drop the peer, so upgrade them together.** With five validators of which one is silent, the validator after it now makes blocks. Measured on four real processes (one validator down, 50 ms on every link, to a final block): about 1.8 seconds for MonadBFT, 3 for Tendermint and 15 for Jolteon, on a loaded machine; with every validator up the block period of one second is most of the time (details in the repository documentation).

The quorum is `ceil(2N/3)`; the leader of the view `v` is the validator `v mod N`; at least four validators.

* **A node which is not a validator** has as its head the block which the header of a child certifies: when it imports a block, the parent of that block (whose QC the header holds) becomes its head, and the block itself, which has no certificate of its own yet, is kept without being the head. So from `v1.17.11.37` its `latest` block is a block behind the newest block it has, and a block which only a faulty leader signed is never its head. A validator keeps its head with the certificates it sees.

## What it does not do yet

* Speculation which a block explorer can read: the `latest` and `safe` blocks can still be reverted if their leader signed two blocks of the view (the paper's section 3.2.3); the evidence says so, no validator is punished by a contract.
* The accountability guarantee of the paper (*Accountable MonadBFT*, DISC 2026: at least two validators blamed when safety is broken). It needs a change of the unhappy path of the protocol (a certificate for a proposal again, complete TCs, a second delay bound) which this engine does not have. What it has, from `v1.17.11.50`, is evidence of double signing and of proposals which do not hold (below).
* **Leader reputation (optional).** With the genesis key `leader-reputation` (from `v1.17.11.54`) the leader of a view is read from a schedule whose weights follow who authored a block lately, so a validator which is down leads rarely and the chain spends fewer views on timeouts. With four validators and one down, on real processes, 8% of the 60 blocks came after skipped views. It needs no vote and no contract; it is set in the genesis and cannot change later. See [the parameters](./monadbft-parameters).
* **Evidence** (from `v1.17.11.50`): a node keeps the proof when it sees the leader of a view sign two proposals of it, a validator sign votes for two blocks of one view, two QCs of one view, or the leader sign a proposal whose QC, TC or NEC does not hold; `monadbft.getEvidence()` shows it. Nothing is done to the validator. **A proposal with a TC or an NEC carries a `Bind` (the leader's signature over the proposal id and the hashes of the TC and the NEC): validators of a release before `v1.17.11.50` and of this one do not agree on those proposals, so upgrade them together.** No cryptographer has read this construction.
* Validator votes: from `v1.17.11.49` the validators change by votes at checkpoints if the genesis has `validator-vote-block` (see the parameters page and the RPC page), and never otherwise. With five validators of which one is silent every validator which is up is needed for a quorum. Before `v1.17.11.51` the one which comes after the silent one made no block of its own, so its vote never reached a header; from `v1.17.11.51` it does make blocks (the backup QC), and its vote reaches a header like the others.
* BLS aggregation for a running chain: from `v1.17.11.48` a chain has BLS aggregate certificates if its genesis has `bls-keys` (see the parameters page), and has them from block 1 or never.
* Run every validator with `--gcmode archive`.

The parameters and the genesis file are in [MonadBFT parameters](./monadbft-parameters), the RPC API in [MonadBFT RPC API](./monadbft-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/monadbft.md).
