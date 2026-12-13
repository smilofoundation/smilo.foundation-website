# ZBFT Consensus

ZBFT is a Byzantine fault tolerant engine of the Smilo node (go-smilo), chosen by the `zbft` key of the genesis file. It is the Tendermint algorithm with open staking in the node itself: no contract, no operator key, and keys which change every term.

## What it is

* **Native staking:** anybody bonds whole seats of the native coin with an ordinary transaction to a reserved account. The stake is the weight; the rewards are the fees of the blocks, nothing is minted.
* **Term keys:** every seat has a new key for each term (a term is a number of epochs). The committee is made of these keys, one vote each, so the key which signed yesterday is not the one which signs tomorrow.
* **A committee drawn at random:** at the end of each epoch the committee of the next one is drawn from the keys of the term, with a seed which the members make together (a beacon: each member reveals a BLS signature in its window of the epoch, and the reveals make the seed two epochs ahead).
* **A lottery for the proposer:** each member has a verifiable random ticket for each round, so nobody knows who may propose before the parent block exists.
* **Penalties:** a key which signs two things at one height and round is proved guilty on chain by a transaction of evidence; a part of its stake is burned (a tenth of that goes to who reported it; each further guilty key of the same term costs one percent more) and the staker is jailed for some terms. Every node sends the evidence it finds, from its own account. The node refuses a new genesis which changes the parameters of a chain which has blocks. A member which does not reveal is fined a little, and jailed after three misses in a row.
* **Messages over the node's own p2p server:** the consensus messages travel on the `zbft` capability next to `eth`, to a few random peers; nodes outside the committee relay them.
* **Social recovery:** if more than a third of the committee is gone for good the chain halts, by design. The operators can agree on a fork block in the config which names a new committee for the rest of that epoch and ejects the missing stakers.

## What is checked, and what is not

* Unit tests of the staking, the draw, the beacon, the penalties, the lottery and the detector (with mutation checks), and tests with real processes: a network, one node down, two down, staking, relays, term rotation, the lottery, evidence, the beacon (also a member which does not reveal), a restart of every validator, a partition in two halves, and the recovery (one member, and four members).
* **Not proved:** that the rules of accountability of Tendermint hold with a lottery of proposers and a drawn committee. The safety of the votes does not depend on who proposes, but this was argued and tested, not proved.
* **A bias, not a proof of randomness:** every member which reveals after others can choose to reveal or lose its fine, so a group of k members chooses among 2^k seeds. The price of it is the fines.
* **A hard fork:** a chain with ZBFT is a new chain; it is not a change of an existing one.

The parameters and the genesis keys are in [ZBFT parameters](./zbft-parameters). The white paper, the reference and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/zbft.md).
