Ixian uses HTTP GET requests for communication with the API and always responds with a JSON response in the body of the HTTP response.

The response looks generally like this:
```
{
    "id": [currently unused],
    "result": [object],
    "error": {
        "code": [integer],
        "message": [string]
    }
}
```
All three fields are optional, but either `"result"` or `"error"` will always be present.
The structure of the `"result"` field is dependent on the type of query - please see specific API commands for details.

## Error codes
| Error | Code | Description |
| --- | --- | --- |
| RPC_INVALID_REQUEST | -32600 | An empty command was sent. |
| RPC_METHOD_NOT_FOUND | -32601 | An unknown command was sent. |
| RPC_INVALID_PARAMS | -32602 | Some required parameters were missing or invalid. |
| RPC_INTERNAL_ERROR | -32603 | An unexpected error occurred within Ixian. Please see the node log for details. |
| RPC_PARSE_ERROR | -32700 | There was an error parsing the request (currently unused) |
| RPC_MISC_ERROR | -1 | Unspecified error - an exception was thrown, but there is no additional information. Please see the node log for details. (currently unused) |
| RPC_FORBIDDEN_BY_SAFE_MODE | -2 | This command is not allowed while the server is operating in `Safe Mode`. (currently unused) |
| RPC_TYPE_ERROR | -3 | One of the parameters was an incorrect type. (currently unused) |
| RPC_WALLET_ERROR | -4 | An unknown error occurred during a wallet operation. Please see the node log for details. |
| RPC_INVALID_ADDRESS_OR_KEY | -5 | A transaction was attempted from/to an invalid address, nonce or public key. |
| RPC_WALLET_INSUFFICIENT_FUNDS | -6 | There were not enough funds in the wallet to fulfill the request. |
| RPC_OUT_OF_MEMORY | -7 | There was an out of memory exception while processing the request. (currently unused) |
| RPC_INVALID_PARAMETER | -8 | Some of the parameters are invalid, missing or duplicate. |
| RPC_CLIENT_NOT_CONNECTED | -9 | The node is not connected to the network. (currently unused) |
| RPC_CLIENT_IN_INITIAL_DOWNLOAD | -10 | The node is synchronizing with the network. (currently unused) |
| RPC_WALLET_INVALID_ACCOUNT_NAME | -11 | Currently unused. |
| RPC_WALLET_KEYPOOL_RAN_OUT | -12 | Currently unused. |
| RPC_WALLET_UNLOCK_NEEDED | -13 | The wallet file is locked and has to be unlocked before using. (currently unused) |
| RPC_WALLET_PASSPHRASE_INCORRECT | -14 | Incorrect wallet passphrase. (currently unused) |
| RPC_WALLET_WRONG_ENC_STATE | -15 | An encrypt/decrypt operation was attempted, but the wallet is in an incorrect encryption state. (currently unused) |
| RPC_WALLET_ENCRYPTION_FAILED | -16 | There was an error while encrypting the wallet. (currently unused) |
| RPC_WALLET_ALREADY_UNLOCKED | -17 | Attempting to unlock the wallet, but it is already unlocked. (currently unused) |
| RPC_DATABASE_ERROR | -20 | There was an error accessing the database. (currently unused) |
| RPC_DESERIALIZATION_ERROR | -22 | There was an error parsing the request body. (currently unused) |
| RPC_VERIFY_ERROR | -25 | The requested operation would result in an invalid block. |
| RPC_VERIFY_REJECTED | -26 | The requested operation was rejected by the network. (currently unused) |
| RPC_VERIFY_ALREADY_IN_CHAIN | -27 | The transaction already exists and will not be added twice. |
| RPC_IN_WARMUP | -28 | The API server hasn't finished startup yet. (currently unused) |


## Add Transaction
Generates a new IXI transaction to transfer funds between wallets. Multiple 'from' wallets with different amounts may be specified, as well as multiple target wallets and amounts.
### Method: `addtransaction`
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| to | String | Yes | List of Base58 encoded recipient addresses with their amounts. Amounts are separated by '_' character. Addresses are separated by '-' character (i.e. address1_amount1-address2_amount2) |
| from | String | No | List of Base58 encoded sending addresses with their amounts. Amounts are separated by '_' character. Addresses are separated by '-' character (i.e. address1_amount1-address2_amount2). All addresses must belong to the same private key. If no from parameter is specified, it will be automatically generated, where the addresses with least IxiCash will be spent first. |
| fee | Number | No | Transaction fee, specified in IxiCash per kB. If no fee parameter is specified, the default (which is also the minimum) 0.00005 IxiCash per kB will be used. |

### Output:
- success: transaction details are returned as a JSON object and the error field is set to null:
- fail JSON encoded details with a non-null error and a null result:

### Errors:
| Error | Description |
| --- | --- |
| RPC_INVALID_ADDRESS_OR_KEY | Addresses specified in the `"from"` parameter does not belong to this node. | 
| RPC_INVALID_PARAMS | Invalid `"from"` amounts, or invalid `"to"` addresses or amounts were specified. |
| RPC_VERIFY_ERROR | The transaction does not pass verification - this usually means that no usable `"from"` addresses were present, or there was something wrong with the signing key. |
| RPC_WALLET_INSUFFICIENT_FUNDS | Address or addresses specified have insufficient balance to be used for the transaction. |
| RPC_TRANSACTION_ERROR | An error occured while adding the transaction, check log file for details |
| RPC_INTERNAL_ERROR | An unexpected error occured within the node. Please see the node log for details. |

### Example:
GET http://localhost:8081/addtransaction?from=1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq_10000-1PC5kubyLvTmsf16CugqHpBG8B8PK4YjcfSjjLMqbUi8YvkQ_5000to=153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix_15000

```
{
	"result": {
		"id": "15-CoxywacZbqiK1sf84R6nuYyW32u5sDbTqD4VZgpeGChw",
		"version": 2,
		"blockHeight": "15",
		"nonce": "47961",
		"signature": "537b159c193f97acb4927e6946a0da8f2af4cf919c18f1fd7e2c4676e8a4e05cc4105a778b6cac2c729b2a60516c16f52a1e4723444cdf899dd0d72ff439b06d817b356871f380f5e2b45ad53651d368a643a5427ae206c21bd3462d9116f00656eb185f3d28fba47fb0aea2c72554497f4d5a62b19240617ba1a591180c43e966026117cfb69a39c9aa50e33605b277ea91ab0483896264b54e9ac52982ec87f60131762843d0f516f4706490ac6e52f5b9bd08a19c8a15b5a8bf14571bdf6ad8bd813404a7a37bc8b04bf2cbab3bd8d8b1599932241c797f6411757f12de73546f9f227c84008951ce3b685b0fd7e8ec59d81971a24d545be517282928e6ef7dc3adb03960eb4da5452b1997aa3a8452a6844cc4e6c6c061a351937e4e082f6017cd535695a1ae2aa44ea250fc4668048efbebc3d3dcdee09149fffa8129aca7fc5b4885482576853834b99593f38147a5487efe09645547855ef8ac14ea38ae6b3f8d449cafda2b563954293c764074a3ee7a57837d3e654fad1b47f02c7d407e87b91c6118cce12b7f7bc21f930606a2235ab41d159eb34ed868214cd4f2670acb1d6642e8b55a39b56207e8a6b1ffbd4ca273625a4d430b02edf4bf0d258381accdb1a65e70074f08b8c2af75637d1624a31933edbc2845c8047e2968d0676a60510c92565d92310d3217f63355169617a99af82efd8c43e70c2ce2d7c2",
		"pubKey": "1FUryQwQL5bs83yxnf5ywkkBDZjV6XezBz5BmMX5ioCRsRVmj",
		"timeStamp": "1547587273",
		"type": "0",
		"amount": "1000.00000000",
		"applied": "0",
		"checksum": "0765a87d5393ad8742de1f8a9ce39f2ae1f1a5a6e7bafc066e454c1856661326",
		"from": {
			"1":"10000.00005000",
			"2":"5000.00000000"
		},
		"to": {
			"153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix": "15000.00000000"
		},
		"fee": "0.00005000"
	},
	"error": null,
	"id": null
}
```

***

## Get Balance
Returns balance of the specified address.
### Method: `getbalance`
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| address | String | Yes | Base58 encoded wallet address |

### Output:
- success: address balance in the result field and the error field set to null
- fail: JSON encoded details with a non-null error and a null result:

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unexpected error occured within the node. Please see the node log for details. |

Note: No error is returned if attempting to read the balance for a nonexistant wallet. In this case, a balance of "0.00000000" is returned.

### Example:
GET http://localhost:8081/getbalance?address=153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix

```
{
	"result": "0.00102720",
	"error": null,
	"id":null
}
```

***

## Get Block
Returns specified block data.
### Method: `getblock`
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| num | Number | Yes | Block number to retrieve. |

### Errors:
| Error | Description |
| --- | --- |
| RPC_INVALID_PARAMETER | The specified block number was invalid. |
| RPC_INTERNAL_ERROR | An unexpected error occured within the node. Please see the node log for details. |

### Output:
- success: block details are returned as a JSON object and the error field is set to null
- fail: JSON encoded details with a non-null error and a null result:

### Example:
GET http://localhost:8081/getblock?num=50

```
{
	"result": {
		"Block Number": "50",
		"Version": "2",
		"Block Checksum": "92efa8dc14175cddfbd31f41fad14a3e73cdc78298f74c322df1725a6aa189c1",
		"Last Block Checksum": "453848a354570441ceded657f229a9df07f653120636e80f5b18dba1fb288c6b",
		"Wallet State Checksum": "8906b11174faacc776930de40b41f230ad702212d900a04448702cdf10c5b2d0",
		"Sig freeze Checksum": "464c6a6e88db2aac2eb534312213adb528334a0e8eb98db8ab92196d0ec86811",
		"PoW field": "null",
		"Timestamp": "1548940147",
		"Difficulty": "11730489520294945089",
		"Signature count": "3",
		"Transaction count": "1",
		"Transaction amount": "0.20002000",
		"Signatures": "[
			[\"H7tj...4kvmX9QqHUy2qMriDVOlUQcttNPmRBLRw=\",\"AC9ELmKQl8QNkA0XjWUiqPU7MjbKxfcQi3MxGpuJKgwIPoaD\"],
			[\"tME0...aiWgNf2Jcu+8chlE0tUodf0x+j/NiCsWg=\",\"AFUKPO4W+0rVPp8LJcHdL+HaY8N8IoPgv7jaAO3UeAdPqDAc\"],
			[\"zT8h...PJmQwJ8JXESIFWJhbiDSuQfv6xZm/XQHQ=\",\"AK2U1C1+vRWrFdIzeFixcGl29ytd/QH142eb9s8pkzx3AMmA\"]
		]",
		"TX IDs": "[
			\"stk-44-49-4Eywy3ngSxpvVbXTKopcuXe1xetoR4ALAsmfCBFiMtvd\"
		]"
	},
	"error": null,
	"id": null
}
```

***

## Get Last Blocks
Returns the last 10 blocks.
### Method: `getlastblocks`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured while fetching one or more of the blocks. |

### Output:
- success: list of blocks in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result:

### Example:
GET http://localhost:8081/getlastblocks
```
{
	"result": [
		{
			"Block Number": "71",
			"Version": "2",
			"Block Checksum": "90330a25935159c8048aad049578216379e6bfaa7c85a0e29799c648fc673653",
			"Last Block Checksum": "999ae1525a69e1e076b21c411aae20e1d2ffaae4660abfa9321b488010ae4250",
			"Wallet State Checksum": "2c50b13f2d34fe6bb88cf4401ccbf11381823b78a330a1bd32ed00142297394a",
			"Sig freeze Checksum": "5e16b955a50957271f36af1cab5dffde430559580f10e458366812b99d47a8df",
			"PoW field": "null",
			"Timestamp": "1548940839",
			"Difficulty": "11730489520294945089",
			"Signature count": "3",
			"Transaction count": "1",
			"Transaction amount": "0.20002001",
			"Signatures":"...",
			"TX IDs":"..."
		},
		...
	],
	"error": null,
	"id": null
}
```

Note: the resulting block object is exactly the same as for the `getblock` method.

***

## Get Full Block
Returns specified block data with full transactions included.
### Method: `getfullblock`
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| num | Number | Yes | Block number to retrieve. |

### Errors:
| Error | Description |
| --- | --- |
| RPC_INVALID_PARAMETER | The specified block number was invalid. |
| RPC_INTERNAL_ERROR | An unknown error occured while fetching the block. |


### Output:
- success: block details are returned as a JSON object and the error field is set to null
- fail: JSON encoded details with a non-null error and a null result:

### Example:
GET http://localhost:8081/getfullblock?num=50

```
{
	"result": {
		"Block Number": "50",
		"Version": "2",
		"Block Checksum": "92efa8dc14175cddfbd31f41fad14a3e73cdc78298f74c322df1725a6aa189c1",
		"Last Block Checksum": "453848a354570441ceded657f229a9df07f653120636e80f5b18dba1fb288c6b",
		"Wallet State Checksum": "8906b11174faacc776930de40b41f230ad702212d900a04448702cdf10c5b2d0",
		"Sig freeze Checksum": "464c6a6e88db2aac2eb534312213adb528334a0e8eb98db8ab92196d0ec86811",
		"PoW field": "null",
		"Timestamp": "1548940147",
		"Difficulty": "11730489520294945089",
		"Signature count": "3",
		"Transaction count": "1",
		"Transaction amount": "0.20002000",
		"Signatures": "[
			[\"H7tj...4kvmX9QqHUy2qMriDVOlUQcttNPmRBLRw=\",\"AC9ELmKQl8QNkA0XjWUiqPU7MjbKxfcQi3MxGpuJKgwIPoaD\"],
			[\"tME0...aiWgNf2Jcu+8chlE0tUodf0x+j/NiCsWg=\",\"AFUKPO4W+0rVPp8LJcHdL+HaY8N8IoPgv7jaAO3UeAdPqDAc\"],
			[\"zT8h...PJmQwJ8JXESIFWJhbiDSuQfv6xZm/XQHQ=\",\"AK2U1C1+vRWrFdIzeFixcGl29ytd/QH142eb9s8pkzx3AMmA\"]
		]",
		"TX IDs": "[
			\"stk-44-49-4Eywy3ngSxpvVbXTKopcuXe1xetoR4ALAsmfCBFiMtvd\"
		]",
		"Transactions": "[
			{
				\"id\": \"stk-44-49-4Eywy3ngSxpvVbXTKopcuXe1xetoR4ALAsmfCBFiMtvd\",
				\"version\": 1,
				\"blockHeight\": \"49\",
				\"nonce\": \"0\",
				\"signature\": \"5374616b65\",
				\"pubKey\": \"1ixianinfinimine234234234234234234234234234242HP\",
				\"data\": \"2c00000000000000\",
				\"timeStamp\": \"1548940147\",
				\"type\": \"2\",
				\"amount\": \"0.20002000\",
				\"applied\": \"0\",
				\"checksum\": \"36781655c23b509f85e46513608ba359b849795580344c5340c778c51e466fd1\",
				\"from\": {
					\"1\": \"0.20002000\"
				},
				\"to\": {
					\"15iYQBgVhq4JeY3TUfNaMBNFkz27UCQWFjjay14C4b3EuHofG\": \"0.10003000\",
					\"19V9VYuGfqoGjRbGZgcF8XNrAeb5REF8gCZKhp7ZsNX3rG8VZ\":\"0.00010001\",
					\"1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq\":\"0.09988999\"},
					\"fee\":\"0.00000000\"
			}
		]
	},
	"error": null,
	"id": null
}
```

Note: The block format is essentially the same as for the method `getlastblock` and the transaction details are the same as for the method `gettransaction`.

***

## Get Transaction
Returns the information about a specified transaction.
### Method: `gettransaction`
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| id | String | Yes | Transaction id of the transaction to retrieve |

### Errors:
| Error | Description |
| --- | --- |
| RPC_INVALID_PARAMETER | The specified transaction id was invalid. |
| RPC_INTERNAL_ERROR | An unknown error occured while fetching the transaction details. |

### Output:
- success: transaction information JSON encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/gettransaction?id=1-7on93B4WDRguRpaB22osfJV9EPs24pyJWgTkKpNrLV5p
```
{
	"result": { 
		"id": "stk-44-49-4Eywy3ngSxpvVbXTKopcuXe1xetoR4ALAsmfCBFiMtvd",
		"version": 1,
		"blockHeight": "49",
		"nonce": "0",
		"signature": "5374616b65",
		"pubKey": "1ixianinfinimine234234234234234234234234234242HP",
		"data": "2c00000000000000",
		"timeStamp": "1548940147",
		"type": "2",
		"amount": "0.20002000",
		"applied": "0",
		"checksum": "36781655c23b509f85e46513608ba359b849795580344c5340c778c51e466fd1",
		"from": {
			"1": "0.20002000"
		},
		"to": {
			"15iYQBgVhq4JeY3TUfNaMBNFkz27UCQWFjjay14C4b3EuHofG": "0.10003000",
			"19V9VYuGfqoGjRbGZgcF8XNrAeb5REF8gCZKhp7ZsNX3rG8VZ": "0.00010001",
			"1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq": "0.09988999"
		},
		"fee": "0.00000000"
	},
	"error": null,
	"id": null
}
```

***

## My Wallet
Returns all the wallets in the node's wallet file and their balances.
### Method: `mywallet`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: result field contains JSON-encoded list of wallets and balances and the with error field is set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/mywallet
```
{
	"result": {
		"1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq": "99880008.39139947",
		"1PC5kubyLvTmsf16CugqHpBG8B8PK4YjcfSjjLMqbUi8YvkQ5": "11240.00000000"
	},
	"error": null,
	"id": null
}
```

***

## My Public Key
Returns the primary public key of this node.
### Method: `mypubkey`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: public key in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/mypubkey
```
{
	"result": "00020000...5d1e69cb503000000010001",
	"error": null,
	"id": null
}
```

***


## Get Wallet
Returns the information about a specified address/wallet.
### Method: `getwallet`
### Input parameters:
| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| id | String | Yes | Wallet address to retrieve |

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

Note: Attempting to get the details of an invalid value will return empty data (no public key, balance = 0)

### Output:
- success: wallet information JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/getwallet?id=1HT1RvL3bujSsy3q4FR86Kfe8ixwdQVcGf27qcSryUFmV15d3
```
{
	"result": {
		"id": "1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq",
		"balance": "99880008.79095943",
		"type": "Normal",
		"requiredSigs": "1",
		"allowedSigners": "null",
		"extraData": "null",
		"publicKey": "00020000...3000000010001"
	},
	"error": null,
	"id": null
}
```

***

## Presence List
Returns the presence list information.
### Method: `pl`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: presence list JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/pl
```
{
	"result":[
		{
			"version": 0,
			"wallet": "AK2U1C1+vRWrFdIzeFixcGl29ytd/QH142eb9s8pkzx3AMmA",
			"pubkey": "AAIAANl...zOr6aTXAs71VAwAAAAEAAQ==",
			"metadata": null,
			"addresses": [
				{
					"version": 0,
					"device": "57e6814f-fc0f-4b12-ba28-674c18304f5d",
					"address":"172.20.207.81:10000",
					"type": "M",
					"nodeVersion": "xdc-0.6.1a-dev",
					"lastSeenTime": 1548942000,
					"signature": "lQQe7...D85YgNao="
				}
			],
			"owner": " "
		},
		...
	],
	"error": null,
	"id": null
}
```

***

## Clients
Returns a list of clients that are connected to this node.
### Method: `clients`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: list of clients JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/clients
```
{
	"result": [
		"172.20.207.81:55700",
		"172.20.207.81:55859",
		...
	],
	"error": null,
	"id": null
}
```

***

## Servers
Returns a list of servers that this node is connected to.
### Method: `servers`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: list of servers JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/servers
```
{
	"result": [
		"172.20.207.81:10000",
		"172.20.207.81:10002",
		...
	],
	"error": null,
	"id": null
}
```

***


## Transaction list
Returns the list of applied transactions in the redacted window.

### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: transaction list JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/tx
```
{
	"result": {
		"stk-91-96-GEBR49QVbNoc4q8HirWTa9oAixWiNQ9TNJnBnU49VsbU": {
			"id": "stk-91-96-GEBR49QVbNoc4q8HirWTa9oAixWiNQ9TNJnBnU49VsbU",
			"version": 1,
			"blockHeight": "96",
			"nonce": "0",
			"signature": "5374616b65",
			"pubKey": "1ixianinfinimine234234234234234234234234234242HP",
			"data": "5b00000000000000",
			"timeStamp": "1548941727",
			"type": "2",
			"amount": "0.20002001",
			"applied": "97",
			"checksum": "bee300c0b2596d66f82e15ac1e431cfce7391d1f0daec41a25326990817ff163",
			"from": {
				"1":"0.20002001"
			},
			"to": {
			"15iYQBgVhq4JeY3TUfNaMBNFkz27UCQWFjjay14C4b3EuHofG": "0.10003001",
			"19V9VYuGfqoGjRbGZgcF8XNrAeb5REF8gCZKhp7ZsNX3rG8VZ": "0.00010001",
			"1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq": "0.09988999"
		},
		"fee": "0.00000000"
		},
		...
	},
	"error": null,
	"id": null
}
```

***

## Unapplied transaction list
Returns the list of unapplied transactions in the memory pool.
### Method: `txu`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: unapplied transaction list JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/txu
```
{
	"result": {
		"125-Eau8yftyoMnt316Hb8YJvzc9jZvSLUwdq2UxhppWFpng": {
			"id": "125-Eau8yftyoMnt316Hb8YJvzc9jZvSLUwdq2UxhppWFpng",
			"version": 2,
			"blockHeight": "125",
			"nonce": "6178",
			"signature": "0b8afc5d9e1e4f93c23e3938649ab056de1437975d4eb34c915fcf2913aea9f2b230680283f3b24fafeb9aa0776cfecd06e11de54280b260a4019096a2473a834941372f749edf578574f77ccb582e44324b43c89477920de2addd215bcb20f0f738504b393580a3864a4585b065a6ff45d86ed76679b617843a7f17fce784e6b528820a50bebf48812f63e565071af2204f502cf90af799f5e5150261c7f0ff40d00a695fdb2fca210bf018d5165b4978da6edd175d2b18017e2876f6891bd42db4b60af4a63b3316abbeaa077db401b73c524098fe23c71052ee4f8b37f6c6d90d5d66e5b4059a32840ab22bb325bde174d4583bcf1d120b196a7c39f695ef9f6cc054725aa4bc2a47048dde0980936f6efece902a09451b6450ce3f68d544ccec3a7c743b8f863877a60e1015887471fe0482cc4aeafc82e5b90697263a6237299469f0211d50421ada4f4f2ad6701ea24fecd0d9067ce7dde758019b3856c844565fcf269bfbbafe27032389ebb5669b010932d368c3eec87c81673918d8fab83175276ec61c0fb3e16d6f866f64405535e2ff5ef19a1b7073ab3dfaebe4dc0d14f2dbb169bd36627a5a85089b5bb07ef5d0089ed25b7ba58e2f28a8a613ec163c203e916d74cb8f14cbcd9aa428b86696bb9f1bb8ac0a22e1374a3ff17b0aee3c3e63fcce90691fbf0fde34eb9e9126b612ee730cb686f657434bbc55cc",
			"pubKey": "1JKZFqQs4yiH6Dq4bfom7xcpL6zG53DrjcY6HD9QJ6cRWmXdq",
			"timeStamp": "1548942726",
			"type": "0",
			"amount": "20000.00000000",
			"applied":"0", 
			"checksum": "f1cf2631009697fd8724091391e5990a281724393fc37ab6d5091c49d63236fe",
			"from": {
				"1": "20000.00005000"
			},
			"to": {
				"15iYQBgVhq4JeY3TUfNaMBNFkz27UCQWFjjay14C4b3EuHofG": "20000.00000000"
			},
			"fee": "0.00005000"
		},
		...
	},
	"error": null,
	"id": null
}
```

***

## Status
Returns the status of the node.
### Method: `status`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: status JSON-encoded in tje result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/status
```
{
	"result": {
		"Node Version": "xdc-0.6.1a-dev",
		"Network type": "testnet",
		"My time": 1548942886,
		"Network time difference": 0,
		"My External IP": "172.20.207.81",
		"Queues": "Rcv: 0, RcvTx: 0, SendClients: 0, SendServers: 0, Storage: 0, Logging: 0",
		"Node Deprecation Block Limit": 216000,
		"DLT Status": "Active",
		"Block Processor Status": "Running",
		"Block Height":130, "Block Version": 2,
		"Required Consensus": 3,
		"Wallets": 5,
		"Presences": 3,
		"Supply": "200020024.00235090",
		"Applied TX Count": 126,
		"Unapplied TX Count": 0,
		"WS Checksum": "6f9e68d6ea27ee59a6f40f6493502c78e639fde149e6a4a9220d197deb21b1cb",
		"WS Delta Checksum": "6f9e68d6ea27ee59a6f40f6493502c78e639fde149e6a4a9220d197deb21b1cb",
		"Network Clients": [
			"172.20.207.81:55700",
			"172.20.207.81:55859"
		],
		"Network Servers": [
		],
		"Masters": 3,
		"Relays": 0,
		"Clients": 0,
		"Workers": 0
	},
	"error": null,
	"id": null
}
```

***

## Miner stats
Returns miner stats of the node.
### Method: `minerstats`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: miner stats JSON-encoded in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/minerstats
```
{
	"result": {
		"Hashrate": 101,
		"Search Mode": "randomLowestDifficulty",
		"Current Block": 5,
		"Current Difficulty": 11730489520294945089,
		"Solved Blocks (Local)":0,
		"Solved Blocks (Network)":0,
		"Empty Blocks": 135,
		"Last Solved Block": 0,
		"Last Solved Block Time": "Never"
	},
	"error": null,
	"id": null
}
```

***


## Block Height
Returns current block height of the node.
### Method: `blockheight`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: block height as an ulong in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/blockheight
```
{
	"result": 140,
	"error": null,
	"id": null
}
```

***


## Supply
Returns current total IxiCash supply in the network.
### Method: `supply`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: IXI supply as a decimal number in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/supply
```
{
	"result": "200020026.20262112",
	"error": null,
	"id": null
}
```

## Generate New Address
Generates new address for receiving and spending IxiCash, using the node's public key.
### Method: `generatenewaddress`
### Input parameters:
None

### Errors:
| Error | Description |
| --- | --- |
| RPC_INTERNAL_ERROR | An unknown error occured in the node. Please check the node log for details. |

### Output:
- success: new address in the result field with the error field set to null
- fail: JSON encoded details with a non-null error and a null result

### Example:
GET http://localhost:8081/generatenewaddress
```
{
	"result": "1KXcNjfyChUPhMK5Wnkj8ZQ6GQCiYs65uBaWkK9jdCvrWuDgS",
	"error": null,
	"id": null
}
```

***

## The following API calls are not yet finalized and will be updated as they are implemented.

## Add MultiSig Transaction
## Add MultiSig Key
## Delete MultiSig Key
## Change MultiSig
