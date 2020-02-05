# Validator guide

## Validator role

Validator has exactly 1 role in DAG aBFT consensus - it creates and signs DAG vertexes (events).
Check out [consensus algorithm](aBFT-Consensus).

In DAG aBFT validators don't create blocks.
Blocks also aren't synced between nodes, but independently calculated on each node from DAG events.
In other words, validators don't vote for blocks, validators only create events which contain information about transactions
and events they observe.

Aside consensus algorithm, validator also may have governance roles in [SFC contract](https://github.com/Fantom-foundation/fantom-sfc).

## Economy scores

#### Economy scores

Validator's reward is weighted by 2 independent numbers: `transactions reward weight` and `base reward weight`.
- `transactions reward weight` weights share of transaction fees which validator will receive at the end of epoch.
- `base reward weight` weights share of base reward (newly minted coins) which validator will receive at the end of epoch.

Reward weights are calculated at the end of each epoch using formulas below:
- `transactions reward weight` = (`originated fee` + `0.45` * `sent fee`) * `uptime`
- `base reward weight` = `stake` * (`uptime` ^ 2)

, where:
- `stake` is sum of validator’s stake and delegations to validator
- `uptime` is number of nanoseconds validator was online in the epoch (i.e. was creating events).
It's also called `validation score`.
- `originated fee` is total fee of transactions validator originated in the epoch ("originated" means "included into event").
It's also called `origination score`.
- `sent fee` is total fee of transactions validator and his delegators have created (their impact is weighted by their stake amount/delegation amount) within last 30 days.
It's also called `Proof Of Importance (PoI)`

A list of properties which may be concluded from formulas:
- `originated fee` may be roughly estimated as `stake share` * `uptime` * `network fee per nanosecond`.
If we substitute estimation into `transactions reward weight` formula, then we'll get
(`stake share` * `uptime` * `network fee per nanosecond` + `0.45` * `sent fee`) * `uptime`.
If we also assume that `sent fee` is 0, then we'll get a formula proportional to `base reward weight`.
- Uptime influences reward non-linearly. If validator has 50% uptime in epoch, then he'll
receive ~4 times less rewards in that epoch.
- `stake` influences base reward linearly, and influences `transactions reward weight` not
linearly because of `sent fee` influence.
- `sent fee` influences `transactions reward weight` for 30 days,
which also may be seen as a discount for sent transactions.

#### Rewards distribution

Rewards distribution is fully controlled by SFC contract. It's worth to mention that SFC contract can be upgraded by
governance at any time without hardfork.

30% of transaction fees is held by SFC contract (those funds aren't used). Remaining 70% of transaction fees are
distributed between validators proportional to their `transactions reward weight`.

`Base rewards` = `epoch duration in second` * `base reward per second`.
At the launch, base reward per second is 16.483988584467592592 FTM per second.
Hard limit which SFC contract cannot exceed is 32.967977168935185184 FTM per second.

`Base rewards` are distributed between validators proportional to their `base reward weight`.

Reward between validator and his delegators is distributed proportional to their stake,
with exception that delegator pays 15% of his rewards to validator (as a validator commission).

#### Downtime

Downtime is calculated as a difference `time of last block`-`time of last block where validator had at least 1 event`.

Downtime has 2 numbers: `number of missed blocks` and `time of missed blocks`. If was missed only <= 4 blocks, then
downtime should be interpreted as 0, because it may be possible that validator does emit events,
but they are located higher in DAG than last Atropos.

Uptime in an epoch is calculated differently. It's reset to 0 every epoch,
and during processing of i'th block, uptime is incremented by
`block[i].time`-`block[i - min(number of missed blocks, 4)].time`.

According to the formulas above, missing of no more than 4 blocks in a raw doesn't affect uptime.

Block isn't confirmed by events of this frame, but by events from future frames (it's aBFT, not sync BFT).
Every event participates in virtual elections from 2+ previous frames (typically 2 or 3, but it's not limited above).
It's justifies why number 4 was chosen - typically virtual election doesn't take more than 4 frames.

If validator has downtime >= 24 hours (but not less than 1000 blocks), then he's permanently pruned from validators list.
In this case, validator and delegators have to withdraw their stake via SFC contract using the withdrawal procedure.

## Doublesign

Doublesign is creation of at least one pair of fork events in DAG. Check out [fork rules](Fork-Mechanics).

Creator of fork events is called a cheater.

If fork is created, then it'll do no harm to other users unless 1/3W
of validators cheat simultaneously.

#### Doublesign punishment

Punishments of detected cheaters is fully controlled by SFC contract.
It's worth to mention that SFC contract can be upgraded by
governance at any time without hardfork.

SFC slashes 100% of the stake of cheater validator and his delegators.

Pay attention that exact same security rules are applied to delegators, with no exceptions -
it's necessary because delegators increase validator's weight in consensus algorithm.
If delegators wouldn't have the same possible punishment, then validator would delegate to himself
to minimize punishment.

#### Doublesign on migration or node update

Fork is created when validator doesn't use his last event as self-parent of every created event.

It means that validator always must have his previous event in DB,
which implies 2 reasons for a doublesign by accident:
1. 2+ instances of the same validator are running simultaneously (and hence may create events simultaneously),
and all heuristics failed to determine that another instance is running.
2. On re-downloading or due to a loss of data, validator hasn't downloaded all his previous events, and all heuristics
failed to determine that node hasn't synced up.

It means that on migration or upgrade, validators should ensure that their new node has downloaded all previous events
of previous node.

On migration to another server, follow the steps:
1. Stop previous node
2. Ensure the node has stopped and wasn't restarted!
3. Copy `datadir` to new server (optional, but it'll ensure that previous events are in DB)
4. Backup keystore (copy `datadir/keystore` directory). Erase keystore and password from old server!
5. Follow steps from `How to ensure previous events are downloaded`
6. Start node as non-validator on new server. Ensure it does connect to the network, and everything is working as you assumed.
7. Restart node as validator on new server (only one instance!)

On node upgrade, follow the steps to prevent doublesign:
1. Stop the node
2. Ensure the node has stopped and wasn't restarted!
3. Backup keystore (copy `datadir/keystore` directory)
4. Re-build or replace the go-lachesis executable (follow `Node update` instructions)
5. Follow steps from `How to ensure previous events are downloaded`
6. Start node as non-validator. Ensure it does connect to the network, and everything is working as you assumed.
7. Restart node as validator (only one instance!)

#### How to ensure previous events are downloaded

Ensure node has synced up (do any 2):
* Launch a non-validator node first. Check that it has last block >= last block in explorer [explorer](http://explorer.fantom.network/validators).
* Launch a non-validator node first with `--exitwhensynced` flag. Wait until it has stopped.
* Find previous event ID of your validator by greping logs. Launch a non-validator node first. Wait until it has synced up. Ensure it has received
previous last event by greping logs. Alternatively, you may request events by ID using [API](API)
(enable `--rpc` before that)

Ensure that there's no parallel instance of the same validator:
* After previous node has stopped, wait 60-90 minutes.
Wait until [explorer](http://explorer.fantom.network/validators) shows that your validator has downtime >= 40 minutes.
* Launch a non-validator node. Search in logs any events from your validator with ID=X: `grep log.txt | "by=X "`.
Wait 40 minutes, ensure new events aren't emitted.

Node has multiple heuristics which it uses to detect not downloaded previous events, or a parallel validator instance.
Those heuristics are probabilistic, it's impossible to provide a fully accurate detection of those
conditions in a decentralized network. It implies that validators should 
follow the steps above manually and not rely on heuristics.

#### Data loss

DB data may be lost due to the following reasons:
1. The node was terminated using `kill -9`, or node has crashed, or server stopped. After this, node will either refuse
to start (if DB is corrupted), or it'll start from previous flushed state
(data is flushed every epoch, every 10 minutes, when DB buffer is exceeded).
2. Disk failure. Disk failure may lead to corrupted DB state, hence node may not start at all.

## Node update

Stop the node. Ensure the node has stopped and wasn't restarted!
```shell script
killall lachesis
```

If needed, erase previous DB files (node won't start if new version isn't compatible with previous DB):
```shell script
rm -r /path/to/datadir/*-ldb
````

Update and build latest version

```shell script
git pull origin master
make build
```

Build output is found in `./build/`
