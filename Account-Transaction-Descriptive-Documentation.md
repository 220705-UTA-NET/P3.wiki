For documentation on the end-point route and HTTP request requirements please see [[Account Transaction Endpoint Documentation|Account Transaction API Endpoints]]

For Deposit/Withdraw requests the Returned integer links to the following errors:


* 201: Success
* 500: Catastrophic Failure: no transaction made
* 404: Sender Account Not Found 
* 404: Reciever account not found
* 402: sender balance too low/ Insufficient funds