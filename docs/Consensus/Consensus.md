
With no need for POW/POS in a permissioned network, Smilo instead offers multiple consensus mechanisms that are more appropriate for consortium chains:  

* __Istanbul DAO (Byzantine Fault Tolerance) Consensus__: A PBFT-inspired consensus algorithm with immediate transaction finality and Smart contracts, by Autonity.  See [Istanbul BFT Consensus documentation](./ibft/ibft), the [RPC API](./ibft/istanbul-rpc-api), and this [technical web article](https://medium.com/@smilofoundation/smilo-v1-9-2-2-smilodon-populator-autonomous-community-geth-1-9-2-6aa7d65ab3d9) for more information

* __HotStuff (Byzantine Fault Tolerance) Consensus__: The basic form of HotStuff, one block per height, by Smilo Team: a leader collects the votes into quorum certificates, final blocks, a quorum of `ceil(2N/3)`, a view change which keeps a block that was prepared, and the safety data of a validator on disk; validators voted in and out, BLS certificates and evidence of double signing. It needs no smart contract. See [HotStuff Consensus documentation](./hotstuff/hotstuff), the [parameters](./hotstuff/hotstuff-parameters) and the [RPC API](./hotstuff/hotstuff-rpc-api)

* __Chained HotStuff (Byzantine Fault Tolerance) Consensus__: The pipelined form of HotStuff, by Smilo Team: a block in every round, votes to the next leader, the lock and the three-block commit of the paper, fixed validators. See [Chained HotStuff Consensus documentation](./chainedhotstuff/chainedhotstuff), the [parameters](./chainedhotstuff/chainedhotstuff-parameters) and the [RPC API](./chainedhotstuff/chainedhotstuff-rpc-api)

* __Raft (Crash Fault Tolerance) Consensus__: A leader orders the blocks through the Raft log, by Smilo Team on the etcd Raft library. **Not Byzantine fault tolerant**: for one operator who trusts every member. See [Raft Consensus documentation](./raft/raft).

* __ZBFT (Byzantine Fault Tolerance) Consensus__: Tendermint with open native staking, by Smilo Team: keys which change every term, a committee drawn at random with a seed the members make together, a lottery for the proposer, penalties for equivocation proved on chain, and a social recovery fork. See [ZBFT Consensus documentation](./zbft/zbft).

* __Proof of Work Consensus__: Real Ethash, or Etchash from a fork block, by Smilo Team: every header is checked (seal, difficulty, time), an Ethereum chain (`noSmiloPay`), eth/68. See [Proof of Work Consensus documentation](./pow/pow).

* __Fast-HotStuff (Byzantine Fault Tolerance) Consensus__: The Jolteon engine with the view change of Fast-HotStuff, by Smilo Team: the first timeout goes to the next leader only, who proves with an aggregated QC that it extends the highest QC; two-block commit; fixed validators. See [Fast-HotStuff Consensus documentation](./fasthotstuff/fasthotstuff).

* __MonadBFT (Byzantine Fault Tolerance) Consensus__: The chained consensus of the Jolteon family with tail-forking resistance, no-endorsement certificates and speculative commit, by Smilo Team. See [MonadBFT Consensus documentation](./monadbft/monadbft).

* __Jolteon (Byzantine Fault Tolerance) Consensus__: The chained consensus of DiemBFT v4 with the two-block commit rule, by Smilo Team: a block in every round, votes to the next leader, timeouts which make a certificate, fixed validators. See [Jolteon Consensus documentation](./jolteon/jolteon).

* __QBFT (Byzantine Fault Tolerance) Consensus__: The successor of Istanbul BFT: a fixed set of validators, immediate finality, a quorum of `ceil(2N/3)` and a round change which proves the block that was prepared, by Smilo Team. It needs no smart contract. See [QBFT Consensus documentation](./qbft/qbft), the [parameters](./qbft/qbft-parameters) and the [RPC API](./qbft/qbft-rpc-api)

* __Sport (Byzantine Fault Tolerance) Consensus__: A PBFT-inspired consensus algorithm with immediate transaction finality and mining rewards, by Smilo Team. See [Sport BFT Consensus documentation](./sport/sport), the [RPC API](./sport/sport-rpc-api)

* __Sport DAO (Byzantine Fault Tolerance) Consensus__: A PBFT-inspired consensus algorithm with immediate transaction finality, by Smilo Team, inspired by Autonity Istanbul codebase.  See [Sport DAO Consensus documentation](./sportdao/sportdao), the [RPC API](./sportdao/sportdao-rpc-api), and this [technical web article](https://medium.com/@smilofoundation/smilo-v1-9-2-2-smilodon-populator-autonomous-community-geth-1-9-2-6aa7d65ab3d9) for more information

* __Tendermint DAO (Byzantine Fault Tolerance) Consensus__: A Tendermint POS Smart contracts consensus algorithm, by Smilo Team, inspired by Autonity Tendermint codebase.  See [Tendermint Consensus documentation](./tendermintdao/tendermintdao), the [RPC API](./tendermintdao/tendermintdao-rpc-api), and this [technical web article](https://medium.com/@smilofoundation/smilo-update-tendermint-consensus-2cc446bd163c) for more information

* __Clique POA Consensus__: a default POA consensus algorithm bundled with Go Ethereum.  See [Clique POA Consensus Documentation](https://github.com/ethereum/EIPs/issues/225) and a [guide to setup clique json](https://hackernoon.com/hands-on-creating-your-own-local-private-geth-node-beginner-friendly-3d45902cc612) with [puppeth](https://blog.ethereum.org/2017/04/14/geth-1-6-puppeth-master/)

## Block size

A message between nodes is 10 MiB at most. Under every engine, from `v1.17.11.25`, the node keeps the receipts of the
transactions of a block it builds within 8 MiB less 1,000,000 bytes, and fetches receipts which fit no message in parts, so
that a new node can sync past them. A genesis can make a limit of 9 MiB a rule of the chain (`receiptsLimitBlock`). See
[block size limits](https://github.com/smilofoundation/go-smilo/blob/master/docs/block-limits.md).

## The header of a block is checked against its parent

From `v1.17.11.29` every Byzantine engine and Raft check the gas used, the gas limit and the base fee of a header against
its parent, and only the genesis is block 0. Before, every engine but Tendermint and ZBFT took a header of number 0 for
the genesis and checked no seal: under Sport one unsigned block from any peer became the head of a young chain.

Upgrade all nodes, the validators together: a new node refuses an earlier block which breaks one of the rules. Then ask
each node for `eth_getBlockByNumber("0x0")`. If the hash is not the one of your genesis, the node took such a block:
remove its chain data and sync again, the upgrade does not repair it. See
[the header rules](https://github.com/smilofoundation/go-smilo/blob/master/docs/block-limits.md#number-gas-limit-base-fee-and-coinbase-of-a-header).

## A block is executed before the vote

From `v1.17.11.26` a validator of Istanbul, Sport and Sport DAO executes a proposed block and compares the result with its
header before it votes, as the other Byzantine engines do. Before, a proposer with a faulty or modified node could get a
block committed which no node can import.

The same release fixes Istanbul and Sport DAO networks of more than one validator, where no node imported a block with a
fee from another one, and gives Sport DAO its default round timeout of 10 seconds and one second between blocks. A chain of
one validator which ran an earlier release has fee blocks which no other node can import. Upgrade all validators
together: on a chain with `londonBlock`, a node of an earlier release stops at a block with a dynamic fee transaction. See
[Fees and SmiloPay](https://github.com/smilofoundation/go-smilo/blob/master/docs/fees.md#changes).
