## Todo
1. Add explanation regarding `baseAmount`, `targetAmount` and `transactionAmount` in a more "friendly" or "humanly" manner. Explain how both of these doesn't necessarily mean the actual transactional amount, and that it works in tandem with the type of transaction.
2. Explain the supposed restrictions made to some fields (i.e. currency) when certain criterions are met (i.e. type of transaction.)
3. Turn the documentation copy-paste into an expandable section (if possible.)
4. Explain also the nuance of `exchangeRate`, that is, how it specifically means `baseAmount * exchangeRate`. Therefore to get the `baseAmount`, it'll be `targetAmount * 1/exchangeRate`.

---

Transactions are the backbone of the app (obviously) and the way I designed the data structure of the transactions aims to be simple and robust. Whether I achieved that is up for debate.

# `Transaction` Entity
All details of a transaction is encapsulated into the `Transaction` entity (with further composition using `FundDetails` and `TransferDetails`). The structure of this is very much simple, as it merely contains metadata of the transaction. Below lists some of its arguments, this may be outdated but the point still stands:

1. `id` - The id of said transaction
2. `creatorUid` - The id of its creator
3. `name` - The name of the transactions
4. ... (other related data)
5. `fundDetails` - represents the numerical information of the transaction
6. `transferDetails` - represents the transfer information of the transaction

# `FundDetails` Entity
This is where the juicy stuff is kept. Below is the documentation:
```dart
/// [FundDetails] is a value object that encapsulates the details of a transaction.
///
/// Note: Direct interaction with this class's fields (`baseAmount/Currency`, `targetAmount/Currency`) is discouraged.
/// For transaction calculations, use the [transactionAmount] getter.
///
/// [transactionAmount] Logic:
/// This getter is designed to abstract the determination of the "real" amount in the transaction
/// based on the transaction type. In a debit transaction, money is taken from the base currency
/// account, hence the `baseAmount` is considered the real transaction amount.
/// In a credit transaction, money is added to the target currency account. If there's a target
/// amount (in multi-currency transactions), it's considered the real transaction amount;
/// otherwise, the `baseAmount` is used (in single-currency transactions).
///
/// To retrieve the main currency associated with this transaction, use the [transactionCurrency] getter.
///
/// If a transaction is single-currency, ensure that [exchangeRate], [targetAmount], and [targetCurrency]
/// are null when creating a new instance.
///
/// For multi-currency transactions, [exchangeRate], [targetAmount], and [targetCurrency] must all
/// be provided. The provided target amount must closely match the computed target amount
/// (baseAmount * exchangeRate) within a small tolerance to account for potential floating point errors.
///
/// Throws [TransactionsException] if:
/// - In a multi-currency transaction, any one or two (but not all) out of [exchangeRate], [targetAmount],
///   and [targetCurrency] are provided.
/// - The provided target amount significantly differs from the computed target amount.
/// - The transaction type is invalid when calling [transactionAmount] or [transactionCurrency].
```
This documentation should have explained a lot, I'll add more explanation as necessary.

# `TransferDetails` Entity
This encapsulates information regarding a transfer transaction. If a transaction is not a transfer transaction, `TransferDetails` should be null, and vice versa. Other than that, this entity is fairly simple. It has:

1. `linkedAccountId` which holds the id for the corresponding account. (It's the other account it's related to, not the account it is a part of)
2. `linkedTransactionId` which is exactly the same as I said in 1., but the transaction itself.
3. `transactionDescription` the description. Simple.