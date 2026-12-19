# HotStuff Consensus

HotStuff (Yin, Malkhi, Reiter, Gueta and Abraham, PODC 2019) is a proof of authority consensus with immediate finality: a block is final when a quorum of the validators committed it, so the chain has no forks.

Smilo has its basic form, with one block per height. It is chosen by the `hotstuff` key of the genesis file. It runs in the
Smilo node (go-smilo) next to QBFT, Istanbul DAO, Sport, Sport DAO and Tendermint DAO, needs no smart contract, and its blocks
have the same header as the blocks of [QBFT](../qbft/qbft).

## How it differs from QBFT

* **The votes go to the leader, not to everybody.** In each view one validator is the leader. It sends the block, collects the
  votes of the validators into a quorum certificate (QC: the signatures of a quorum), and sends the certificate. The votes are
  linear in the number of validators (`O(N)`), where every QBFT validator sends its votes to all. The blocks and certificates are
  passed on by every validator, so that a partial mesh works: a view still costs up to `O(N^2)` messages.
* **Three voting phases** (PREPARE, PRECOMMIT, COMMIT) and the decision. The validators lock on the block when they hold the
  PRECOMMIT certificate. The latency is seven message delays, QBFT's is three.
* **View change.** A validator whose view timed out goes to the next one and tells the leader of it the certificate it holds,
  with its block. The new leader proposes the block of the highest certificate, so a block which was prepared is not replaced.
  A proposal is only voted for if it does not conflict with the lock, and a proposal with a certificate for another block does
  not unlock a validator.
* **The safety data is on disk.** Before a vote leaves a validator, what it voted, its certificate and its lock are written to
  a file: a validator which restarts does not vote twice in a view.

The quorum is `ceil(2N/3)` validators, as in QBFT.

## Changing the validators

From the block `validator-vote-block` on, the validators add and drop validators by votes in the block headers: more than half of
the current validators are needed. Without that key the validators are the ones of the genesis.

## BLS certificates

From the block `bls-block` on, a certificate is one BLS signature of 96 bytes and a bitmap of who signed, instead of a list of
signatures. Each validator registers its BLS key, with a proof that it holds it, in `bls-keys` or in the vote which adds it.

## Evidence

On a chain with BLS certificates a node keeps the proof when it sees a validator sign two things where an honest one signs one,
and shows it over RPC. There is **no penalty**: the other validators can vote it out.

## What it does not do

* It is not pipelined: one block is decided before the next is proposed. The pipelined forms are engines of their own:
  [Chained HotStuff](../chainedhotstuff/chainedhotstuff), [Jolteon](../jolteon/jolteon),
  [Fast-HotStuff](../fasthotstuff/fasthotstuff) and [MonadBFT](../monadbft/monadbft).
* Validators cannot come from a smart contract.
* Without `bls-block` votes are ECDSA signatures in a list, not an aggregate, and no evidence is kept.

## Using it

The parameters and the genesis file are in [HotStuff parameters](./hotstuff-parameters), the RPC API in
[HotStuff RPC API](./hotstuff-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/hotstuff.md).
