```
https://service.us.apiconnect.ibmcloud.com/fusion/devportal/portal?artifactId=95d0ce11-5302-47a3-9303-98d1f0b1a15b&clientId=CarCoolChina

order api example (for option 2, selected)
-----------------------------------------------
(base) a@xps:~$ curl -H 'Content-Type: application/json' -X PUT -d '{"sender":"a", "receiver":"b", "balance":123 }' http://167.99.226.115:5000/order
{"sender":"a","balance":123}
(base) a@xps:~$ curl http://167.99.226.115:5000/getBalance/b
{"address":"b","balance":123}
------------------------------------------------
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