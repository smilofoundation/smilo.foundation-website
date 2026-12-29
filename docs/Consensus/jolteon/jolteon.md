# Jolteon Consensus

Jolteon (Gelashvili, Kokoris-Kogias, Sonnino, Spiegelman and Xiang, 2021) is the consensus of DiemBFT v4: a proof of authority consensus with a fixed set of validators and
immediate finality, chained and with a two-block commit rule. Smilo has it in the Smilo node (go-smilo), chosen by the `jolteon` key of the genesis file. It needs no smart contract.

## How it works

* **A block in every round.** The leader of a round (the validator `round mod N` of the list of the genesis) proposes a block. It carries the quorum certificate (QC) of its
  parent: the signatures of a quorum (`ceil(2N/3)`) of the validators which voted for it.
* **Votes go to the next leader.** A validator which accepts the proposal sends its vote to the leader of the next round, which makes the QC and proposes with it.
  The messages of a round are linear in the number of validators.
* **Two blocks commit.** A block is final when its child, of the next round, is certified too (the 2-chain rule). The node marks it as `finalized`.
* **Timeouts.** A validator whose round took too long stops voting in it and tells the others with its highest QC. A quorum of timeouts is a timeout certificate (TC), which takes
  everyone to the next round; the next leader proposes with it, extending the highest QC the timeouts have seen. When a validator is down its rounds end this way, and the chain goes on.
* **The head is the block of the highest QC.** A proposal is executed before it is voted for; the head of the chain moves to a block when it is certified.
* **Leader reputation (optional).** With the genesis key `leader-reputation` (from `v1.17.11.52`) the leader of a round is read from a schedule whose weights follow who authored a block lately, so a validator which is down leads rarely and the chain spends fewer rounds on timeouts. With four validators and one down, on real processes, 12% of the 60 blocks came after a timeout certificate. It needs no vote and no contract; it is set in the genesis and cannot change later. See [the parameters](./jolteon-parameters).
* **Evidence.** A node keeps the proof when it sees a leader seal two blocks of one round, a validator sign votes for two blocks of one round, or two QCs of one round (`jolteon.getEvidence`, see the [RPC API](./jolteon-rpc-api)). Nothing is penalised by the engine: the proof is for the operators. From `v1.17.11.43`.
* **A node which is not a validator** has as its head the block which the header of a child certifies: when it imports a block, the parent of that block (whose QC the header holds) becomes its head, and the block itself, which has no certificate of its own yet, is kept without being the head. So from `v1.17.11.37` its `latest` block is a block behind the newest block it has, and a block which only a faulty leader signed is never its head. A validator keeps its head with the certificates it sees.

## What it does not do yet

* The asynchronous fallback of the paper (Ditto).
* BLS aggregate certificates for a running chain: a chain has them from its genesis or never.
* Changing the validators by a contract, stake weights, removing a validator which is down by itself (the leader reputation only makes it lead less): the validators change only by votes, from a genesis with `validator-vote-block`.
* Run every validator with `--gcmode archive`: after a crash the head of a node can go back otherwise.

The parameters and the genesis file are in [Jolteon parameters](./jolteon-parameters), the RPC API in [Jolteon RPC API](./jolteon-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/jolteon.md).
