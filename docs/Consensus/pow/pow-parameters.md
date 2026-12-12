# Proof of Work Parameters

The `pow` section of the `config` of the genesis file:

```
"pow": {
  "ecip1099Block": null
}
```

* `ecip1099Block`: the fork block of Etchash. Null or absent: Ethash, with epochs of 30000 blocks for ever. A number: from that block an epoch has 60000 blocks (Ethereum Classic mainnet 11,700,000, Mordor 2,520,000). Once the chain is past it, a node refuses a config which moves it.

The rest of the config of the genesis: `"noSmiloPay": true` is required, `isSmilo` is refused. The difficulty of the genesis is at least 131072. Mine with `--mine --miner.etherbase <address> --miner.threads <n>`.
The first dataset is about 1 GB and takes a while to make. `geth makecache <block> <dir> [etchash fork block]` and `geth makedag ...` make the caches and the datasets before.
A developer network can use the tiny dataset with `PowMode = 2` in the `[Eth]` section of the config file of the node: the seals are searched and checked, but there is no security in them.
