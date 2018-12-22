!!! UNDER CONSTRUCTION !!!

Ixian uses HTTP GET requests for communication with the API

## Add Transaction
Sends transaction to a specified recipient address and amount.
### Input parameters:
| Parameter | Type | Description |
| --- | --- | --- |
| to | String | List of Base58 encoded recipient addresses with their amounts, separated by '-' character (i.e. address1_amount1-address2_amount2) |

### Output:
- success JSON encoded transaction details with error field 0
- fail JSON encoded details with error field non 0 and errorMsg field explaining the error

### Example:
GET http://localhost:8081/addtransaction?to=153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix_100

```{"version":1,"id":"77073-6D2UbkkKqzd5yHU8rfMEQamDV8pZqNEJuaEFRnsizXcd","type":0,"amount":"100","fee":"0.00050000","toList":{"153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix":100},"from":"ANq1ql9zbdOFkjlSSa/EFVHCw/wKFLDX12Vnlji7xBLOMjvA","data":null,"blockHeight":77073,"nonce":12521,"timeStamp":1543960096,"checksum":"P9vpptnJjgZtADGoJmJX5KZF9/0S4y9xDu9uvmisoT0=","signature":"dkHsVdPcsRrxiG16a1K7XLC7TnRwdWkthqb4gi0pvSr0s0p2ajx3zH5ZNbA3M+VLOwHkE6ZQFtnXAAZV2K0LjDtjtkykoTUlE9cDERp9aDFs7H7mCqw25rNk5PFeEU6BaTEtLGkMHbj6x3M6PgytKHo4a775gxW00gG6be/QdjioukjvXt/5yxgWvShWlf1kdH6/5NJX3s1/nK1X124wbpenj8nXAzZBPvZwavE8CMXo0xy6bz8Ub3W/x58gNGicfEhGNHz4u6bXy9bJA2jyCPmqT4BlWlAje8UEMii6RF95+PH4LqFPyZo+qIADvLTo6sQo3+R0AUvKvg3qCL90f6N5OWwLFZ+BkqwLi3Wt1nNKYKvn5JW1EAK2liW/7uHpyqy/ZBxZeI0BWXrzdn0FZ0kbxj+yxGJnhGS+x0MWd8GanMA6ehX/27dyof2reDr4QOoWhiMRC5rmIWuPQFI3jGC0rEwtNSXqHF17OD5ptZF6Eq1ZHslsLDFl1M8YyjvTrwZ+OmYaSO+sYT5R6GB3aWhwmLin+Q8TvY6J+u8G5EHjtYzEALJOpI/1Mnop2uMTXfcbr2+NgPsOgQS+p5hqn4ZMoQhYNRt/jZoMf0YOTEN0VcP+ErWagdMjl5vokgWy6EKhyJfNrOc9XwOuC81jVBaS8r486wc2wg6h5wyelT0=","pubKey":null,"applied":0}```

***

## Add MultiSig Transaction
## Add MultiSig Key
## Delete MultiSig Key
## Change MultiSig
## Get Balance
Returns balance of the specified address.
### Input parameters:
| Parameter | Type | Description |
| --- | --- | --- |
| address | String | Base58 encoded recipient address |

### Output:
- success - returns address balance

### Example:
GET http://localhost:8081/getbalance?address=153xXfVi1sznPcRqJur8tutgrZecNVYGSzetp47bQvRfNuDix

```"2.00053865"```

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
