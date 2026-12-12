# Proof of Work Consensus

Smilo has real proof of work again, as an engine of the Smilo node (go-smilo), chosen by the `pow` key of the genesis file. It is Ethash, or Etchash (the epoch length of ECIP-1099, as Ethereum Classic has it) from a fork block of the chain.

## What it is

* **Every header is checked:** the seal (the nonce and the mix digest), the difficulty, the time. A node never takes a block which was not mined.
* **An Ethereum chain:** the genesis needs `noSmiloPay` and has no `isSmilo` (the fees and the accounts are the ones of Ethereum: the miner gets the fees and the reward).
* **Etchash:** from the fork block `pow.ecip1099Block` an epoch of the dataset has 60000 blocks instead of 30000, and the dataset grows half as fast. Without the fork block it is Ethash.
* **The protocol is eth/68:** the sync of a chain of proof of work needs the total difficulty, which the status of eth/69 does not have.

## Ethereum Classic

The node has the rules of Ethereum Classic (ETC) as a section of the `pow` engine, `pow.classic`: the price of EXP before the empty accounts, the difficulty bomb pause and removal (ECIP-1010, ECIP-1041), the block and uncle rewards by era (ECIP-1017), and of London and Shanghai only what ETC took (Mystique: EIP-3529 and EIP-3541; Spiral: EIP-3651, EIP-3855, EIP-3860). `geth --classic` and `geth --mordor` start the main network and the test network of Ethereum Classic, with their genesis, bootnodes and DNS discovery.

* **Checked against the real chain:** the difficulty of 886 real blocks of ETC and Mordor around every fork, the rewards of real Mordor blocks (from the balances of an archive node), the genesis hashes and the fork ids of both networks (the ids of core-geth), and the seals of real ETC blocks.
* **Sync:** see the verification notes in the go-smilo repository for how far the sync of each network went.

## What it does not do yet

* ECBP-1100 (MESS), the rule of the choice of the chain which ETC had against deep reorganisations. It is not a rule of the validity of a block.
* A remote sealer: the node mines on the CPU.

The parameters and the genesis file are in [Proof of Work parameters](./pow-parameters). The source and the tests are in the
[go-smilo repository](https://github.com/smilofoundation/go-smilo/blob/master/docs/pow.md).
