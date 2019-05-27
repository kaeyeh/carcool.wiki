Welcome to the carcool wiki!
[ui design](https://dqicgk.axshare.com)
[design doc](https://github.com/kaeyeh/carcool/wiki/design) 

# implementation 1, ether scan api instead of our own
https://etherscan.io/apis#tokens
example,  
curl 'https://ropsten.etherscan.io/api?module=account&action=tokenbalance&contractaddress=0xccc0e3b869d2105a1960bba94f144910041fe2f4&address=0x1E4B96345Eb7C6392e3923E29095083f5ED863B7&tag=latest'

result,
{"status":"1","message":"OK","result":"135499"}


# implementation 2, 
using web3 access with rest api
[ref](https://github.com/ar-to/ethereum-api)