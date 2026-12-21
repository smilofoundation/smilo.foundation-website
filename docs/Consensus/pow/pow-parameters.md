# Proof of Work Parameters

The `pow` section of the `config` of the genesis file:

```
"pow": {
  "ecip1099Block": null
}
```

* `ecip1099Block`: the fork block of Etchash. Null or absent: Ethash, with epochs of 30000 blocks for ever. A number: from that block an epoch has 60000 blocks (Ethereum Classic mainnet 11,700,000, Mordor 2,520,000). Once the chain is past it, a node refuses a config which moves it.

The rest of the config of the genesis: `"noSmiloPay": true` is required, `isSmilo` is refused. `chainId` 1 (Ethereum mainnet) is for a chain like this one only: a Smilo chain (`isSmilo`) with chain ID 1 is refused, because the V of a transaction of chain 1 (37 and 38) is the V of a private transaction on a Smilo chain. The difficulty of the genesis is at least 131072. Mine with `--mine --miner.etherbase <address> --miner.threads <n>`.
The first dataset is about 1 GB and takes a while to make. `geth makecache <block> <dir> [etchash fork block]` and `geth makedag ...` make the caches and the datasets before.
A developer network can use the tiny dataset with `PowMode = 2` in the `[Eth]` section of the config file of the node: the seals are searched and checked, but there is no security in them.

## Ethereum Classic parameters

The section `pow.classic` of the genesis (see the source in the go-smilo repository, `docs/pow.md`, for the whole genesis of both networks):

```
"pow": {
  "ecip1099Block": 11700000,
  "classic": {
    "eip160Block": 3000000, "ecip1010PauseBlock": 3000000, "ecip1010Length": 2000000,
    "ecip1017Block": 5000000, "ecip1017EraRounds": 5000000, "ecip1041Block": 5900000,
    "eip3529Block": 14525000, "eip3541Block": 14525000,
    "eip3651Block": 19250000, "eip3855Block": 19250000, "eip3860Block": 19250000
  }
}
```
The forks which are the same as Ethereum's (`homesteadBlock`, `eip150Block`, `eip155Block`, `eip158Block`, `byzantiumBlock`, `constantinopleBlock`, `petersburgBlock`, `istanbulBlock`, `berlinBlock`) are in the top level of the config. `londonBlock`, `shanghaiTime` and the later forks must not be set: their parts which ETC has are the single EIPs above. `petersburgBlock` is set to the block of `constantinopleBlock` (EIP-1283 is not in ETC).
