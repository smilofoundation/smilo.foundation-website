# Proof of Work Consensus

Smilo has real proof of work again, as an engine of the Smilo node (go-smilo), chosen by the `pow` key of the genesis file. It is Ethash, or Etchash (the epoch length of ECIP-1099, as Ethereum Classic has it) from a fork block of the chain.

## What it is

* **Every header is checked:** the seal (the nonce and the mix digest), the difficulty, the time. A node never takes a block which was not mined.
* **An Ethereum chain:** the genesis needs `noSmiloPay` and has no `isSmilo` (the fees and the accounts are the ones of Ethereum: the miner gets the fees and the reward).
* **Etchash:** from the fork block `pow.ecip1099Block` an epoch of the dataset has 60000 blocks instead of 30000, and the dataset grows half as fast. Without the fork block it is Ethash.
* **The protocol is eth/68:** the sync of a chain of proof of work needs the total difficulty, which the status of eth/69 does not have.

## What it does not do yet

* The chain config of Ethereum Classic (its block rewards, difficulty and fork schedule) and the sync with its network: see issue 250 of go-smilo.
* A remote sealer: the node mines on the CPU.
* The code of Etchash was tested against the numbers of the ECIP, not against a block of Ethereum Classic.

The parameters and the genesis file are in [Proof of Work parameters](./pow-parameters). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/pow.md).
