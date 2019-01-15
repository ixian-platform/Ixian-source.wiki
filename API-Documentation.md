!!! UNDER CONSTRUCTION !!!

Ixian uses HTTP GET requests for communication with the API and always responds with a JSON response in the body of the HTTP response.

## Add Transaction
Sends transaction to a specified recipient address and amount.
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| to | String | Yes | List of Base58 encoded recipient addresses with their amounts. Amounts are separated by '_' character. Addresses are separated by '-' character (i.e. address1_amount1-address2_amount2) |
| from | String | No | List of Base58 encoded sending addresses with their amounts. Amounts are separated by '_' character. Addresses are separated by '-' character (i.e. address1_amount1-address2_amount2). All addresses must belong to the same private key. If no from parameter is specified, it will be automatically generated, where the addresses with least IxiCash will be spent first. |
| fee | Number | No | Transaction fee, specified in IxiCash per kB. If no fee parameter is specified, the default (which is also the minimum) 0.00005 IxiCash per kB will be used. |

### Output:
- success JSON encoded transaction details in result field with error field 0
- fail JSON encoded details with error field non 0 and errorMsg field explaining the error

### Errors:
| Error code | Description |
| --- | --- |
| RPC_TRANSACTION_ERROR | |
| RPC_WALLET_INSUFFICIENT_FUNDS | |


### Example:
GET http://localhost:8081/addtransaction?to=153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix_1000

```{"result":{"id":"15-CoxywacZbqiK1sf84R6nuYyW32u5sDbTqD4VZgpeGChw","version":2,"blockHeight":"15","nonce":"47961","signature":"537b159c193f97acb4927e6946a0da8f2af4cf919c18f1fd7e2c4676e8a4e05cc4105a778b6cac2c729b2a60516c16f52a1e4723444cdf899dd0d72ff439b06d817b356871f380f5e2b45ad53651d368a643a5427ae206c21bd3462d9116f00656eb185f3d28fba47fb0aea2c72554497f4d5a62b19240617ba1a591180c43e966026117cfb69a39c9aa50e33605b277ea91ab0483896264b54e9ac52982ec87f60131762843d0f516f4706490ac6e52f5b9bd08a19c8a15b5a8bf14571bdf6ad8bd813404a7a37bc8b04bf2cbab3bd8d8b1599932241c797f6411757f12de73546f9f227c84008951ce3b685b0fd7e8ec59d81971a24d545be517282928e6ef7dc3adb03960eb4da5452b1997aa3a8452a6844cc4e6c6c061a351937e4e082f6017cd535695a1ae2aa44ea250fc4668048efbebc3d3dcdee09149fffa8129aca7fc5b4885482576853834b99593f38147a5487efe09645547855ef8ac14ea38ae6b3f8d449cafda2b563954293c764074a3ee7a57837d3e654fad1b47f02c7d407e87b91c6118cce12b7f7bc21f930606a2235ab41d159eb34ed868214cd4f2670acb1d6642e8b55a39b56207e8a6b1ffbd4ca273625a4d430b02edf4bf0d258381accdb1a65e70074f08b8c2af75637d1624a31933edbc2845c8047e2968d0676a60510c92565d92310d3217f63355169617a99af82efd8c43e70c2ce2d7c2","pubKey":"1FUryQwQL5bs83yxnf5ywkkBDZjV6XezBz5BmMX5ioCRsRVmj","timeStamp":"1547587273","type":"0","amount":"1000.00000000","applied":"0","checksum":"0765a87d5393ad8742de1f8a9ce39f2ae1f1a5a6e7bafc066e454c1856661326","from":{"1":"1000.00005000"},"to":{"153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix":"1000.00000000"},"fee":"0.00005000"},"error":null,"id":null}```

***

## Add MultiSig Transaction
## Add MultiSig Key
## Delete MultiSig Key
## Change MultiSig
## Get Balance
Returns balance of the specified address.
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| address | String | Yes | Base58 encoded recipient address |

### Output:
- success address balance in result field with error field 0
- fail JSON encoded details with error field non 0 and errorMsg field explaining the error

### Example:
GET http://localhost:8081/getbalance?address=153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix

```
{"result":"0.00102720","error":null,"id":null}
```

***

## Get Block
## Get Last Blocks
## Get Full Block
## My Wallet
## My Public Key
## Get Wallet
## Wallet List
## Presence List
## Client list
## Server list
## Transaction list
## Unapplied transaction list
## Status
## Miner stats
## Block Height
## Supply
