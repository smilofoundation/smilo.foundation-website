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

## What it does not do

* Changing the validators, BLS aggregation of the certificates, evidence of faulty validators.
* Passing messages on: every validator has to be a peer of every other one.
* Run every validator with `--gcmode archive`: after a crash the head of a node can go back otherwise.

The parameters and the genesis file are in [Chained HotStuff parameters](./chainedhotstuff-parameters), the RPC API in
[Chained HotStuff RPC API](./chainedhotstuff-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/chainedhotstuff.md).
