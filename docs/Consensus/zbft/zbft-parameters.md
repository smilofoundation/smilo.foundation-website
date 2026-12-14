# ZBFT Parameters

The `zbft` section of the `config` of the genesis file:

```
"zbft": {
  "block-period": 1,
  "epoch-period": 1800,
  "seat-size": 1000000000000000000,
  "unbonding-period": 100000,
  "max-committee-size": 100,
  "transport": "engine",
  "term-length": 86400,
  "term-freeze": 3600,
  "lottery": true,
  "lottery-winners": 2,
  "lottery-window-ms": 200,
  "slash-equivocation-bps": 1000,
  "slash-correlation-bps": 100,
  "slash-reveal-bps": 10,
  "reporter-share-bps": 1000,
  "jail-terms": 2,
  "stakers": [ ... ]
}
```

* `block-period`, `epoch-period`: seconds between blocks and blocks of an epoch (default 1800).
* `seat-size`: wei of one seat. A bond is a whole number of seats. `unbonding-period`: blocks which a seat waits after an unbond, and the window in which evidence of an equivocation can be proved (the statement must be at most this old). A staker which has term keys is not released before the end of the last term it has a key for plus this window, so a penalty can always be taken from its stake. The keys of a term are deleted from the state when its window closes (`getPrunedTerms` says how many terms are done).
* `max-committee-size`: the most members of a committee (default 100). A committee has one member or at least four.
* `transport`: `"engine"` (the `zbft` capability of the p2p server), the only one; the key may be left out. The chain keeps no enode of a staker.
* `term-length` (blocks, a multiple of the epoch period; 0 means no terms) and `term-freeze` (blocks before a term when the registration of its keys closes; at least two epochs).
* `lottery`, `lottery-winners`, `lottery-window-ms`: the proposer lottery. It needs terms.
* `slash-equivocation-bps` (10% of the stake of a key which signed two things), `slash-correlation-bps` (one percent more for each other key of the same term which is guilty, whichever is reported first), `slash-reveal-bps` (0.1% for each missed reveal), `reporter-share-bps` (10% of what an equivocation burns goes to who proved it; on a chain with `reward-share-bps` the reward is paid from the fee pool of the term of the reported key at the moment of the report, the whole penalty is burned, and the share must be below 100%), `jail-terms`.
* `reward-share-bps`, `silent-bps`, `min-sample` (all default 0 = off, they need terms, and a chain with blocks can not take them up): the part of each fee which is set aside for the keys of the term; the penalty, in basis points of one seat, of a staker for each of its keys which was silent; the least number of measured blocks before a key is judged. At the end of the evidence window of a term the pool is shared equally between the active keys (a key is silent if it was absent from more than half of the activity proofs of the blocks it was seated for). The fee share needs `isGasRefunded` false, as a fee must exist. The unbond of a staker with keys is not paid before its keys are settled. A staker which reports itself pays its debts out of the reporter reward. RPC: `getParticipation(seal)`, `getRewardPool(term)`, and `debtSilent` in `getStaker`.
* `stakers`: the stakers of the genesis block: the address, the seats, the BLS key with its proof of possession, and the keys of the term 0.
* `recovery-forks`: a list of `{"block", "members", "eject"}`: from the block to the end of its epoch the committee is the members listed (one, or at least four, and registered term keys) and the stakers in `eject` are jailed. The block must be the one right after the highest head of the nodes which are alive.

## Staking

Transactions to the reserved account `0x0000...5a42`: `0x01` bond, `0x02` unbond, `0x03` claim, `0x04` term keys, `0x05` evidence of an equivocation. The RPC module `zbft` has `getCommittee`, `getStaker`, `isGuilty`, `getEvidence`, `getBeacon` (a finished epoch says `pruned`), `getPrunedTerms` and `getMissed`; the module `zbftadmin` (not public) has `reportEvidence`, which sends an evidence from the account of the node after it checked it.

## Node flags

* `--zbft.keys <file>`: the term keys of the node. `--zbft.sealkey <file>`: the seal key of the term 0. `--zbft.payout <address>`: the staker who gets the fees of the blocks the node proposes.
* One node runs one key: a staker with k seats runs k nodes.
