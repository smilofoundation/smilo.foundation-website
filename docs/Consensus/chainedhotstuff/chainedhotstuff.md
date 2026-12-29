# Chained HotStuff Consensus

Chained HotStuff (Yin, Malkhi, Reiter, Gueta and Abraham, PODC 2019, [arXiv 1803.05069](https://arxiv.org/abs/1803.05069)) is a proof of
authority consensus with a fixed set of validators and immediate finality. Smilo has it in the Smilo node (go-smilo), chosen by the
`chainedhotstuff` key of the genesis file. It needs no smart contract.

## How it works

* **A block in every round.** The leader of a round proposes a block, which carries the quorum certificate (QC) of its parent. Each
  validator leads two rounds in a row.
* **Votes go to the next leader.** The messages of a round are linear in the number of validators.
* **The lock.** A validator locks on the parent of the highest certified block it has seen, and does not vote for a block which
  conflicts with the lock.
* **Three blocks commit.** A block is final when the two blocks after it, of the two next rounds, are certified too. The node marks it
  as `finalized`.
* **Timeouts.** A round which takes too long ends by a timeout certificate, and the next leader goes on.

For a new chain [Jolteon](../jolteon/jolteon) commits one block sooner with the same messages: use this engine when the rules of the
HotStuff paper are what you need.

* **Leader reputation (optional).** With the genesis key `leader-reputation` (from `v1.17.11.52`) the leader of a round is read from a schedule whose weights follow who authored a block lately, so a validator which is down leads rarely and the chain spends fewer rounds on timeouts. With four validators and one down, on real processes, 5% of the 60 blocks came after a timeout certificate. It needs no vote and no contract; it is set in the genesis and cannot change later. See [the parameters](./chainedhotstuff-parameters).
* **Evidence.** A node keeps the proof when it sees a leader seal two blocks of one round, a validator sign votes for two blocks of one round, or two QCs of one round (`chainedhotstuff.getEvidence`, see the [RPC API](./chainedhotstuff-rpc-api)). Nothing is penalised by the engine: the proof is for the operators. From `v1.17.11.43`.
* **A node which is not a validator** has as its head the block which the header of a child certifies: when it imports a block, the parent of that block (whose QC the header holds) becomes its head, and the block itself, which has no certificate of its own yet, is kept without being the head. So from `v1.17.11.37` its `latest` block is a block behind the newest block it has, and a block which only a faulty leader signed is never its head. A validator keeps its head with the certificates it sees.

## What it does not do

* BLS aggregate certificates for a running chain: a chain has them from its genesis or never.
* Changing the validators by a contract, stake weights, removing a validator which is down by itself (the leader reputation only makes it lead less): the validators change only by votes, from a genesis with `validator-vote-block`.
* Passing messages on: every validator has to be a peer of every other one.
* Run every validator with `--gcmode archive`: after a crash the head of a node can go back otherwise.

The parameters and the genesis file are in [Chained HotStuff parameters](./chainedhotstuff-parameters), the RPC API in
[Chained HotStuff RPC API](./chainedhotstuff-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/chainedhotstuff.md).
