> GPT-Assisted

# Transfer Transactions
A transfer transaction involves moving funds from one account (sourceAccount) to another (destinationAccount).

## Fields Involved (`repo` Public Method)
1. `sourceAccount`: The account from which the funds are to be transferred.
2. `destinationAccount`: The account to which the funds are to be transferred.
3. `sourceTransactionAmount`: The amount to be transferred from the source account.
4. `destinationTransactionAmount`: The amount to be credited to the destination account.
5. `exchangeRate`: The rate used to convert the `sourceTransactionAmount` to `destinationTransactionAmount`. This is optional and is only necessary if the source and destination accounts have different currencies.
6. `transferDescription`: The description of the transfer (duh).

## Implementation `local/dao` method
For a transfer transaction, two transactions are created: a debit transaction in the `sourceAccount` and a credit transaction in the `destinationAccount`.

The `sourceTransactionAmount` is debited from the `sourceAccount` and the `destinationTransactionAmount` is credited to the `destinationAccount`.

### Same-Currency Transfer
Is quite simple, `exchangeRate` **must** be `null`. A `debit` and `credit` transaction will be made to their respective accounts.

### Multi-Currency Transfer
In the case of multi-currency transactions, an `exchangeRate` is applied to the `sourceTransactionAmount` to calculate the `destinationTransactionAmount`. It's important to note that there would be two `exchangeRate` fields, one for each transaction of the transfer, assuming the accounts are in different currencies. The `exchangeRate` for the source account's debit transaction would be the direct exchange rate, while for the destination account's credit transaction, it would be the reciprocal of that exchange rate.

## Assumptions
1. `TransactionDescription` of both transactions will and should be ignored. For a transfer transaction, only the `TransferDescription` from the `TransferDetail` should be used.

## Assertions
1. If `exchangeRate` is provided, then the multiplication of `sourceTransactionAmount` and `exchangeRate` must equal to `destinationTransactionAmount` (considering rounding and precision policies).
2. If `exchangeRate` is not provided, `sourceAccount` and `destinationAccount`'s  currencies must be equal 
3. There will be two `exchangeRates` one for their respective `debit`/`credit` transactions. Both `exchangeRate`s are calculated using the set `baseAmount` and `targetAmount` (of which is swapped depending on if its a `debit` or `credit` transaction), and the assertion would be to ensure the `credit` `exchangeRate` is a reciprocal of the `debit` `exchangeRate`.

## Transaction Types
The transactionType for the `sourceAccount` will be `debit` and for `destinationAccount`, it will be `credit`.

## Currency Handling
The `baseCurrency` for the source account transaction will be the currency of the source account and `targetCurrency` (if applicable) will be the currency of the destination account. Similarly, for the destination account transaction, the `baseCurrency` will be the currency of the source account and the `targetCurrency` will be the currency of the destination account.