# QBFT Consensus

QBFT is the successor of Istanbul BFT. It is a proof of authority consensus with a fixed set of validators and
immediate finality: a block is final when a quorum of the validators committed it, so the chain has no forks and a
transaction is final in the block which has it.

It is chosen by the `qbft` key of the genesis file. It runs in the Smilo node (go-smilo) next to Istanbul DAO, Sport,
Sport DAO and Tendermint DAO, and it does not need a smart contract: the validators are in the header of the blocks.

## What QBFT fixes in IBFT

* **The quorum is `ceil(2N/3)` validators**, for any number `N` of validators. IBFT counts `2F+1`, and with 5
  validators two quorums of 3 can share only one validator, which can be the faulty one.
* **A round change proves what was prepared.** A validator which asks for the next round says which block it
  prepared and sends the signed `PREPARE` messages of a quorum which prove it. The proposer of the next round has to
  propose the block of the highest prepared round it was told of, and its `PRE-PREPARE` carries the signed messages, so
  every validator checks the choice. A block which was prepared cannot be replaced by another.
* **The committed seals sign the round.** The seal of a validator is the signature of the hash of the block with
  the round of the commit. The hash of the block itself has neither the seals nor the round, so a block has one hash in
  every round which tries it.

## How it works

For each block (height) the validators go through rounds. In round `r` one validator is the proposer.

1. The proposer sends the block (`PRE-PREPARE`).
2. A validator which accepts the block sends `PREPARE`. Before it does, it executes the block: the state root, the gas
   used and the receipts must be the ones in the header.
3. With a quorum of `PREPARE` messages the block is *prepared*, and the validator sends `COMMIT` with its committed seal.
4. With a quorum of `COMMIT` messages the block is final. The seals are written into the header.
5. If a round does not finish in time (the timeout of the first round is the `request-timeout`, and each round waits
   longer) the validators send `ROUND-CHANGE` for the next round with the proof of what they prepared.

Messages go between the validators over the `qbft/1` capability of the node, next to `eth`.

## What it does not do yet

* Validators cannot be added or removed by vote: the set of the genesis is the set of the chain.
* The validators cannot be taken from a smart contract.
* It is not compatible with Hyperledger Besu or GoQuorum: the header and the messages are Smilo's own.
* Like Istanbul, it makes one block at a time with `O(N^2)` messages: it is not meant for hundreds of validators.
* Very large blocks (a few MB) are not supported on a network of ten validators: the proof of a prepared block carries
  the block.

## Using it

The parameters and the genesis file are in [QBFT parameters](./qbft-parameters), the RPC API is in
[QBFT RPC API](./qbft-rpc-api). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/qbft.md).
