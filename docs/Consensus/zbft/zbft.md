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

## What was measured

Checking an aggregated certificate of a committee costs about one millisecond whatever its size (0.8 to 1.2 ms from 4 to 1000 members, one core of an i7-11800H); aggregating the signatures grows slowly (16 us for 4 members, 0.3 ms for 1000). Checking one vote alone costs about 0.85 ms; the core checks the votes of a round in batches (one check for all the votes for one value), whose cost was not benchmarked. On one host with real validators in Docker and a delay added to their traffic (4 to 25 validators, one run for each cell): up to 10 validators make a block a second up to 300 ms of delay, 25 validators up to 100 ms (0.79 blocks a second at 200 ms, 0.34 at 500 ms); failed rounds start at 700 ms with 25 validators; 1 % packet loss at 100 ms made no difference at 16 and 25; a validator uses at most 0.12 of a core and 81 KB a block. Committees of 64 or more, a wide area network and large blocks were not measured. A node refuses to start with a database which lost the headers the chain needs, and finds the committee of an old height from its epoch header (about 6 microseconds at any age). A validator which signs two prevotes of a round is found by the other nodes, which send the evidence themselves, and the key is guilty on the chain (end to end test with a byzantine node).
