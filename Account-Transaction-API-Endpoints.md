# Current Account API Endpoints

## Route: API/Transactions/GetTransactionHistory

### POST:

### HTTP REQUIREMENTS:
* int INPUT_AuthToken
[FromBody]
* int INPUT_AccountNumber

### RETURN DATA:

DataTransferObject:  

* int: NumberOfTransactions

* IEnumerable<DMODEL_Transaction>:
   * public int transaction_id { get; set; }
   * public int account_id { get; set; }
   * public DateTime time { get; set; }
   * public double amount { get; set; }
   * public bool type { get; set; }
   * public bool completion_status { get; set; }