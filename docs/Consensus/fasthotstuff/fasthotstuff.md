# Fast-HotStuff Consensus

Fast-HotStuff (Jalalzai, Niu, Feng and Gai, IEEE TDSC 2024, [arXiv 2010.11454](https://arxiv.org/abs/2010.11454)) is a two-chain HotStuff with fixed validators and immediate finality. Smilo has it in the Smilo node
(go-smilo), chosen by the `fasthotstuff` key of the genesis file. It needs no smart contract. It is the Jolteon engine of Smilo with the view change of Fast-HotStuff.

## What it is

* **The first timeout goes to the next leader only.** When a round fails, each validator sends one signed NEW-VIEW message, with its highest quorum certificate, to the leader of the next round, not to everyone. With a quorum of them the leader makes the aggregated QC (AggQC) and proposes with it: a view change with a number of messages linear in the validators when one leader fails.
* **The AggQC is the proof.** The block carries it, and the validators check that the block extends the highest QC in it; only that one QC is checked in full.
* **Two-chain commit with a direct chain.** A block is committed when the block after it, of the next round, is certified. The attack of the Twins paper on an earlier manuscript, which committed over rounds which are not one after the other, is a test.
* **What is not the paper's:** the paper leaves the synchroniser of the validators open. From the second timeout of a round the NEW-VIEW message goes to all validators, as in Jolteon, and so does the first one of a round entered after a failed round.

The quorum is `ceil(2N/3)`; the leader of the round `r` is the validator `r mod N`; one validator, or at least four.

* **Leader reputation (optional).** With the genesis key `leader-reputation` (from `v1.17.11.53`) the leader of a round is read from a schedule whose weights follow who authored a block lately, so a validator which is down leads rarely and the chain spends fewer rounds on timeouts. With four validators and one down, on real processes, 12% of the 60 blocks came after a timeout certificate. It needs no vote and no contract; it is set in the genesis and cannot change later. See [the parameters](./fasthotstuff-parameters).
* **Evidence.** A node keeps the proof when it sees a leader seal two blocks of one round, a validator sign votes for two blocks of one round, two QCs of one round, or the leader of a round seal a block whose proof does not hold (a QC or an AggQC which does not verify, a round which does not follow from them, a block which extends below the highest QC of its AggQC: the paper says such a proposal "can be used as proof to blacklist the primary"). `fasthotstuff.getEvidence`, see the [RPC API](./fasthotstuff-rpc-api). Nothing is penalised by the engine: the proof is for the operators. From `v1.17.11.46`.
* **How it is tested, and a measurement** (from `v1.17.11.47`). The Twins attack of the paper is a test, and so is a Twins simulation of every partition of five nodes into one to three groups as the first step, and every pair of them as the first two steps (6,724 runs, all agree and go on). Validators of the test build can stay silent as leader, propose on an old QC, or send an AggQC with a broken signature; the others go on and keep the proof against the one who did it. A restart, a 2 + 2 partition (the chain stops) and a 1 + 3 partition (the three go on) run on real processes. The pacemaker, which the paper leaves open, is written down in [the engine documentation](https://github.com/smilofoundation/go-smilo/blob/master/docs/fasthotstuff.md#the-pacemaker-what-it-does-and-what-is-claimed) with what is not claimed for it. Our measurement, on four validators in Docker on one shared machine with a block period of 1 s: a transaction is in a finalized block about 3.3 to 3.5 s after it is sent, the same to within what the run can tell as on the Jolteon engine, and about 1.5 s on Tendermint; a delay of 100 or 300 ms on every validator moves it by a few hundred ms. Blocks are whole seconds in all three, one run per cell, and no round failed in it: these are our numbers, not a benchmark.
* **A node which is not a validator** has as its head the block which the header of a child certifies: when it imports a block, the parent of that block (whose QC the header holds) becomes its head, and the block itself, which has no certificate of its own yet, is kept without being the head. So from `v1.17.11.37` its `latest` block is a block behind the newest block it has, and a block which only a faulty leader signed is never its head. A validator keeps its head with the certificates it sees.

## What it does not do yet

* A penalty for a validator with proof against it (the paper's blacklisting of a primary): the engine has no contract, it keeps the proof and the validators can vote the leader out. Changing the validators by a contract or by weights.
* Validator votes: from `v1.17.11.45` the validators change by votes at checkpoints if the genesis has `validator-vote-block` (see the parameters page and the RPC page), and never otherwise.
* BLS aggregation for a running chain: from `v1.17.11.44` a chain has BLS aggregate certificates if its genesis has `bls-keys` (see the parameters page), and has them from block 1 or never.
* Run every validator with `--gcmode archive`.

The parameters and the genesis file are in [Fast-HotStuff parameters](./fasthotstuff-parameters), the RPC API in [Fast-HotStuff RPC API](./fasthotstuff-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/fasthotstuff.md).
