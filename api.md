```
order api example (for option 2, selected)
1. get balance with given address (for example 0x931D387731bBbC988B312206c74F77D004D6B84b)
GET /getBalance/0x931D387731bBbC988B312206c74F77D004D6B84b 
response:
   {  
      "result":"ok" 
      "address":"0x931D387731bBbC988B312206c74F77D004D6B84b",
      "balance":"123400"
   }
   or result with error string, such as, "result":"invalid address"
2. for testing only, transfer balance
PUT /order/
request:
    {
      "command":"transfer"
      "sender":"address"
      "receiver":"address"
      "balance":"{number}"
      "password":"wallet password"
    }
response
   "ok"
```