Welcome to the carcool wiki!
[ui design](https://dqicgk.axshare.com)
[design doc](https://github.com/kaeyeh/carcool/wiki/design) 

# implementation 1, ether scan api instead of our own
https://etherscan.io/apis#tokens
example,  
curl 'https://api.etherscan.io/api?module=account&action=tokenbalance&contractaddress=0x57d90b64a1a57749b0f932f1a3395792e12e7055&address=0xe04f27eb70e025b78871a2ad7eabe85e61212761&tag=latest'

result,
{"status":"1","message":"OK","result":"135499"}


# implementation 2, 
using web3 access with rest api
[ref](https://github.com/ar-to/ethereum-api)