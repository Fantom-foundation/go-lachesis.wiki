## Origination of transactions

Just like in conventional blockchains (like Bitcoin or Ethereum), transactions in Lachesis are first sent into the transactions pool (tx pool).

Transaction is called `originated` when it's included into an event, check out [consensus algorithm](aBFT-Consensus).

#### Conficting transactions

Unlike conventional blockchains, nodes in Lachesis don't create or exchange blocks, and events emitting is independent to blocks calculation from events.
That being said, when transaction is being originated, the validator doesn't yet know
an exact order which this transaction will have, and may not yet know the order of some previous transactions as well.

This asynchrony implies that some originated transactions may be faulty after they are confirmed -
if they conflicted with other transactions from the same sender.

If it's being discovered that confirmed transaction is faulty (either occupied tx nonce or insufficient amount to pay `fee+value`), then transaction
is called `skipped`. Skipped transactions are stored within events but don't get indexed - it's impossible to retrieve them from API, just like if they never were originated. Skipped transactions don't consume sender's `fee`, but do consume originator's `gas power` as a penalty for originating a conflicting transaction.

#### Protection from conficting transactions

Alice is a tx sender, Bob is a validator (originator).

- Alice sends her transaction into tx pool, exactly as she would do it in the `eth62` protocol. The transaction is propagated to all the nodes within period << `TxTurnPeriod`. Practically tx is propagated within ~300ms.
- When Bob receives the transaction from his tx pool, he memorizes the time when he received the transaction as `tx arrival time`.
- Since tx is within Bob's tx pool, then tx has already passed the checks within tx pool. It means that tx may be executed correctly on top of last finalized block (known by Bob). It worth to note that Alice's tx will get confirmed in future of 2-3+ blocks.
- Bob calculates transaction's `turn hash` = sha3(`Alice's address`, `tx.nonce`/`TxTurnNonces`, `current epoch number`)
- Bob calculates the deterministic (weighted by stake) permutation of validators against `turn hash`. The permutation defines the order in which validators are assigned to originate this tx.
- Bob calculates his `turn index` = ((`now` - `tx arrival time`) / `TxTurnPeriod`) % `number of validators`
- If it's Bob's turn (i.e. `permutated validators`[`turn index`] == `Bob`)
  - If Bob doesn't know any not confirmed (but originated) tx from Alice
    - then Bob originates the tx

Mainnet constants:
- `TxTurnNonces` = 8
- `TxTurnPeriod` = 4 seconds

This algorithm implies that Alice's transactions capacity is limited by `TxTurnNonces` / `TTF`. If Alice has to send more transactions per second, then she has to
send them from multiple addresses.

The chances of originating a conflicting transaction are reasonably low, although still possible. As an example, 3.17% of transactions were skipped up to mainnet block 68370.

The clocks on different validators don't need to match, because relative local time (`now` - `tx arrival time`) is used instead of absolute time.

#### Reasoning of tx pool

We prefer to use tx pool, because it has several advantages over direct submission of transactions to a validator (such method is used by some other DAG aBFT protocols):
- User (wallet client) doesn't need to choose a validator, the validators will decide themself. It makes wallet simpler.
- User (wallet client) doesn't need to know validator's IP to submit the transaction. It allows validator to hide his IP behind sentry nodes as a DoS protection.
- User (wallet client) doesn't need to re-submit the transaction if chosen validator is offline or failed to originate the transaction.
The network itself will assign a different validator after `TxTurnPeriod`. Hence it improves availability of the network.
- User (wallet client) has no opportunity to secretly send conficting transactions to multiple validators simultaniously, provoking them to originate conflicting transactions.
