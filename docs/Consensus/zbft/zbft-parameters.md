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
* `slash-rule-bps` (default 0 = off, it needs terms, and a chain with blocks can not take it up), `innocence-window` (default 120 blocks, shorter than the unbonding period), `accountability-range` (default 128 heights, at most 256), `accountability-delta` (default 10 blocks): the rules of the paper (PN, PO, PVN, PVO, PVO12, C, C1). A key which breaks one is punished with `slash-rule-bps` of its stake, like an equivocation (one verdict for a key); a suspicion is put on the chain as an accusation and the key has the window to prove its innocence with the messages it received, or it is punished. A node keeps the messages of the range, runs a rule engine over the heights which are delta blocks old, and sends what it finds as an operation `0x06` from its account, which has to be a staker. The proposer rules are not enforced (the lottery), and the severities, history and jail factors of Autonity are not copied. `zbft_getAccusation(seal)` shows the open accusation of a key.
* `oracle` (an object, default none = off, and a chain with blocks can not take it up): the price oracle of the stakers, the oracle contract of Autonity as native code. `symbols` (the names of the prices, at most 8, 1 to 32 bytes each), `vote-period` (default 30 blocks, at least 10: a round), `outlier-percent` (default 10: a report that far from the median is dropped and fined), `slash-threshold` (default 225), `slash-base-bps` (default 10), `slash-cap-bps` (default 1000: the most one fine takes, of the stake of the voter), `reveal-threshold` and `reveal-reset` (default 3 and 10: missed reveals in a window of rounds before a fine), `quorum-bps` (default 3334 of the bonded seats which must have reported), `min-reporters` (default 3), `min-seats` (default 1), `max-voters` (default 128, at most 256: voters in a round, first come), `share-bps` (default 0 = no reward, at most 5000: the part of the pool of each term which pays the voters by the confidence and seats of their good reports; it needs terms and `reward-share-bps`). The `unbonding-period` must be more than twice the `vote-period`. A zero field takes its default. A staker votes with an operation `0x07` (commit of the report of this round and the reveal of the round before); a block closes the round, takes the median by seats, drops and fines the outliers, and keeps the price of the last 16 rounds. A call with `0x08` reads a price, also in a STATICCALL; `zbft_getPrice(symbol)`, `zbft_getOracle()` and `zbft_getOracleVoter(address)` read it too. The fine burns the seats of the voter and has no floor for the committee, a quorum of seats sets the price, and there is no price feeder in the node: voters run their own.
* `stakers`: the stakers of the genesis block: the address, the seats, the BLS key with its proof of possession, and the keys of the term 0.
* `recovery-forks`: a list of `{"block", "members", "eject"}`: from the block to the end of its epoch the committee is the members listed (one, or at least four, and registered term keys) and the stakers in `eject` are jailed. The block must be the one right after the highest head of the nodes which are alive.

## Staking

Transactions to the reserved account `0x0000...5a42`: `0x01` bond, `0x02` unbond, `0x03` claim, `0x04` term keys, `0x05` evidence of an equivocation, `0x06` a proof, an accusation or an answer of the rules of the paper, `0x07` a vote of the oracle, and `0x08` the read of a price (a call, no transaction needed). The RPC module `zbft` has `getCommittee`, `getStaker`, `isGuilty`, `getEvidence`, `getBeacon` (a finished epoch says `pruned`), `getPrunedTerms`, `getMissed`, `getAccusation` and `getCommitteeHash`; the module `zbftadmin` (not public) has `reportEvidence`, which sends an evidence from the account of the node after it checked it.

## Node flags

* `--zbft.keys <file>`: the term keys of the node. `--zbft.sealkey <file>`: the seal key of the term 0. `--zbft.payout <address>`: the staker who gets the fees of the blocks the node proposes.
* One node runs one key: a staker with k seats runs k nodes.
