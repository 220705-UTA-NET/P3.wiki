# Route: API/Transactions/GetTransactionHistory

## GET:

### HTTP REQUIREMENTS:
* int: INPUT_AuthToken
[FromBody]
* int: INPUT_AccountNumber

### RETURN DATA:

DataTransferObject:  

* int: NumberOfTransactions

* IEnumerable<DMODEL_Transaction>:
   * int: transaction_id 
   * int: account_id 
   * DateTime: time 
   * double: amount 
   * bool: type 
   * bool: completion_status 

***


# Route: API/Transactions/Deposit

## POST:

### HTTP Requirements:
* int: INPUT_AuthToken 
[FromBody] 
*DTO_TRANSACTION_DepositWithdraw: INPUT_DTO_Deposit
   * int: AccountID
   * double: ChangeAmount

### RETURN DATA

* int: STATUS_Deposit


***


# Route: API/Transactions/Withdraw

## POST:

### HTTP Requirements:
* int: INPUT_AuthToken 
[FromBody] 
*DTO_TRANSACTION_DepositWithdraw: INPUT_DTO_Withdraw
   * int: AccountID
   * double: ChangeAmount

### RETURN DATA

* int: STATUS_Deposit