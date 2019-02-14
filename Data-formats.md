`Under construction`

# Notes
## Used conventions
The vertical line symbol `|` indicates concatenation, either string or byte array.  
E.g.: "abcd"|"efgh" = "abcdefgh", and  
{ 0x01, 0x02, 0x03 } | { 0x04, 0x05, 0x06} = { 0x01, 0x02, 0x03, 0x04, 0x05, 0x06 }


## Relevant functions
- **sha512(data)** represents calculating a SHA-512 hash on the input `data`.
- **sha512sq(data)** represents calculating a SHA-512 hash twice on the input `data` - equivalent to sha512(sha512(data)).
- **sha512qu(data)** represents calculating a SHA-512 hash four times on the input `data` - equivalent to sha512(sha512(sha512(sha512(data)))).
- **truncate(value, n)** returns the first `n` elements of `value`. If the `value` is an ASCII string, it returns the first `n` ASCII characters. If `value` is a byte array, it returns the first `n` bytes.

***

# Address Format
## Relevant C# objects:
`DLT.Address`

## v0 Addresses:
### Specification
```
Length = 36 bytes  
Format = version | raw_address | checksum  
  
version = 1 byte, always 0x0 for addresses v0  
raw_address = 32 bytes, `truncate(sha512qu(pubkey) , 32)`  
checksum = 3 bytes, `truncate(sha512sq(version|raw_address), 3)`  

For the primary address (the first address generated from a specific public key):  
raw_address = 32 bytes, `truncate(sha512qu(public_key), 32)`  
  
For subsequent addresses:  
raw_address = 32 bytes, `truncate(sha512qu(primay_address|nonce), 32)`
```

### Description
A v0 address always start with the byte 0. The address itself is represented by a truncated sha512qu hash of the wallet's public key (pubkey length may vary). The hash is truncated to 32 bytes. Finally, another sha512sq hash is calculated from the 33-byte array (version|address) and truncated to 3 bytes, which are appended to the address, thus yielding 36 total bytes for a complete address.


## v1 Addresses:
### Specification
```
Length = 48 bytes  
Format = version | raw_address | checksum  
  
version = 1 byte, always 0x1 for addresses v1  
raw_address = 44 bytes, `truncate(sha512sq(pubkey_or_address), 44)`  
checksum = 3 bytes, `truncate(sha512sq(version|raw_address), 3)`  

For the primary address (the first address generated from a specific public key):  
raw_address = 44 bytes, `truncate(sha512sq(public_key), 44)`  
  
For subsequent addresses:  
raw_address = 44 bytes, `truncate(sha512sq(primay_address|nonce), 44)`  
```

### Description
The wallet's public key is used to generate a 44-byte truncated sha512sq hash, which is designated the `primary address`. This address is implied to have a `nonce` value of 0.  
When a subsequent address is required for the same public key, the `nonce` value is incremented and a new address is generated from the `primary address` and the new `nonce` value. Implementations might decide to use random `nonce` values, rather than sequential, but make sure that `nonce` values do not repeat - same `nonce` value will produce the same address.

This enables Ixian to rapidly generate as many new addresses as required with a low computational impact. Verification of the new addresses requires the original public key, but since that may be cached, transactions need only include the `primary address` and the `nonce` value, reducing network requirements.

***

# Key format
## Relevant C# objects:
`DLT.IxianKeyPair`  
`DLT.CyrptoLib`  

## v0 Public key
### Specification
```
Length = 523 bytes  
Format = raw_pubkey (see v1 raw_pubkey)  
```

### Description
The v0 public key does not have any headers and is always 523 bytes long (4096-bit keys)

## v1 Public key (and v0 Public key with header)
### Specification
```
Length = variable  
Format = address_version | pubkey_version | raw_pubkey  
  
address_version = 1 byte, always 0x1 (future use)  
pubkey_version = 4 bytes, always 0x0 (future use)  
raw_pubkey =   mod_len | modulus  
             | pub_exp_len | pub_exponent  
```

### Description
v1 Pubkey includes the minimum version of address it is able to generate, as well as the version of the pubkey record.  
Note: v0 and v1 pubkeys have exactly the same raw layout, the only difference is the prepended header for v1.

## v0 Private key
### Specification
```
Length = 523 bytes  
Format = raw_privkey (see v1 raw_privkey)  
```

### Description
The v0 private key does not have any headers. The length varies and is represented by an `int` field before each data element.

## v1 Private key (and v0 Private key with header)
### Specification
```
Length = variable  
Format = address_version | privkey_version | raw_privkey
  
address_version = 1 byte, always 0x1 (future use)  
privkey_version = 4 bytes, always 0x0 (future use)  
raw_privkey =  mod_len | modulus  
             | pub_exp_len | pub_exponent  
             | p_len | p_prime  
             | q_len | q_prime  
             | dp_len | dp_exponent1  
             | dq_len | dq_exponent2  
             | iq_len | inverse_q  
             | d_len | d_private_exponent  
```

### Description
v1 Privkey includes the minimum version of address it is able to generate, as well as the version of the privkey record.  
Note: v0 and v1 privkeys have exactly the same raw layout, the only difference is the prepended header for v1.  
Note: The beginning of the private and public key structures is exactly the same. Therefore, a public key can be quickly extracted from the private key.

***

# Presence
## Relevant C# objects:
`DLT.PresenceAddress`
`DLT.PresenceList`

## Presence
### Internal representation
A single presence object contains information about a live node or client on the DLT/S2 network. The structure contains all the required data to locate the node or client.

| Field | Type | Description |
| --- | --- | --- |
| version | int | Presence entry vesion. Currenty fixed at 0x0. |
| wallet | byte[] | Node or Client's wallet address. |
| pubkey | byte[] | The public key associated with the presence. This field may be null if the public key has not been encountered yet in a transaction. |
| metadata | byte[] | Additional information about the node or client. Mainly indended for use with S2 clients. |
| addresses | List<[PresenceAddress](#presenceaddress)> | List of contact points where this node or client may be reached. |
| owner | string | The authoritative master or relay node which may make changes to this presence address. |


### Specification
```
Length = varies, depending on contents
Format = version
         | wallet_len | wallet
         | pubkey_len | pubkey
         | meta_len | metadata
         | num_addresses | address_record
         | owner
```
Note: For a description of the `address_record` format, see [PresenceAddress](#presenceaddress) in the next section.

## PresenceAddress
### Internal representation
Presence address contains enough information to allow contacting the owner of the presence (DLT node, S2 node or a client). It includes information on which relay node this specific address is registered.
| Field | Type | Description |
| --- | --- | --- |
| version | int | Presence address vesion. Currenty fixed at 0x0. |
| device | string | ID of the device - for use when a single wallet is used by multiple devices belonging to the same user. |
| address | string | The address where this device is reachable - usually "IP:port". |
| type | char | Type of the node represented by this presence. See the table 'Presence Types' below. |
| nodeVersion | string | Version of the software running on this device. |
| lastSeenTime | long | Timestamp of the moment when this device was last seen, represented by the unix epoch. |
| signature | byte[] | Signature by the owner node to prevent tampering with the presence list. |


| Type code | Description |
| --- | --- |
| M | Master node - processess DLT transactions and participates in the Ixian Consensus algorithm. |
| R | Relay node - Transmits and receives messages for the S2 network. |
| D | Client (direct connection) - Client device which is able to be directly contactet - (public IP and no NAT/Firewall). |
| C | Client (via relay) - Client, which must be contacted via its relay node. |

Note: For the address type 'C', the `address` field will contain the relay node's address.

### Specification
```
Length = varies, depending on contents
Format = version
         | device
         | address
         | type 
         | nodeVersion
         | lastSeenTime
         | sig_len | signature
```

***

# Transaction
## Relevant C# objects:
`DLT.Transaction`
`DLT.Transction.Type`
`DLT.Transaction.MultisigWalletChangeType`
`DLT.Transaction.MultisigAddrAdd`
`DLT.Transaction.MultisigAddrDel`
`DLT.Transaction.MultisigChSig`
`DLT.Transaction.MultisigTxData`

### Description
The `Transction` object is the cornerstone of any DLT network. It represents a single, atomic operation in much the same way as a transactional database.  
In most cases, a `Transaction` represents the transfer of funds between two wallets, but it may also signify some other change in the network.

### Transaction Types
Transaction types currently include:

| Value | Type name | Description |
| --- | --- | --- |
| 0 | Normal | Normal transaction type - transfer of funds from one or more source wallets to one or more destination wallets. |
| 1 | PoWSolution | Special transaction used to indicate a PoW solution for a specific block. This transaction (if the solution is valid) awards the sender. |
| 2 | StakingReward | Special transaction, which is automatically generated by the network to reward contributing DLT Master nodes, which are actively participating in the consensus process. |
| 3 | Genesis | Unique transaction which is only permitted in the genesis block. The code remains for the purposes of chain validation. |
| 4 | MultisigTX | Transaction for 'Multi-Signature' wallets, which requires more than one different signatures in order to be valid. |
| 5 | ChangeMultisigWallet | Special transaction which allows modifying properties of 'Multi-Signature' wallets. |
| 6 | MultisigAddTxSignature | Special transaction which adds a signature to an existing `MultisigTX` transaction. |


### MultisigWalletchangeType
This enum represents types of changes to the 'Multi-Signature' wallets with the `ChangeMultisigWallet` transaction.

| Value | Type name | Description |
| --- | --- | --- |
| 1 | AddSigner | Adds additional address to the wallet. This type of transaction can be used on a non-multisig wallet in order to change it into a multisig wallet. |
| 2 | DelSigner | Removes a valid signer from a multisig wallet. |
| 3 | ChangeReqSigs | Change the minimum number of signatures requirement. At least this number of different signatures must be present on a `MultisigTX` before it is considered valid and processed. |

### Transaction internal representation
| Field | Type | Description |
| --- | --- | --- |
| version | int | Version of the transaction. Higher versions enable new features and support new address and key formats. It is recommended to always generate the highest possible version of transactions. |
| id | string | Unique transaction identifier. |
| type | int | Transaction type. See [Transaction Types](#transaction-types) |
| amount | IxiNumber | Total amount of funds being trasferred or deposited. |
| fee | IxiNumber | Total fee that must be paid in order that this transaction is processed. Fee has a specified minimum, depending on the transaction object length in bytes, but it may be increased by clients to priorizite transactions. |
| fromList | SortedDictionary<byte[], IxiNumber> | A list of originating wallets, where the amount and fee will be deducted. Please note that the sum of all `Value` fields in the dictionary must be equal to `amount + fee`. |
| toList | SortedDictionary<byte[], IxiNumber | A list of destination wallets, where the funds will be deposited. Please note that the sum of all `Value` fields in the dictionary must be equal to `amount`. |
| data | byte[] | Additional data associated with the transaction. Used for `MultisigTX` and variants. May be set by the user for normal transactions. |
| blockHeight | ulong | The highest currently accepted block when the transaction was generated. This helps protect against replay attacks. |
| nonce | int | Unique value tied to a particular DLT node which created the transaction. This helps protect against replay attacks. |
| timeStamp | long | Time when the transaction was generated, represented as the unix epoch value. |
| checksum | byte[] | Checksum of all transaction data to ensure integrity during network transfer. |
| signature | byte[] | Signature from the owner of the wallets in `fromList`. |
| pubKey | byte[] | Public key for the signature. If the public key is already in the Presence List (the wallets in `fromList` have already been a part of transactions), this field can be omitted. |
| applied | ulong | Block number in which this transaction has been applied. This field is not transmitted over the network. |
| fromLocalStorage | bool | Flag indicating if the transaction was loaded from a local file (i.e.: When the node was restarted). This field is not transmitted over the network. |


### Specification
```
Length = varies, depending on contents
Format = version
         | type
         | amount
         | fee
         | to_list_count | to_list_entry[]
         | from_list_count | from_list_entry[]
         | data_len | data
         | block_height
         | nonce
         | time_stamp
         | checksum_len | checksum
         | signature_len | signature
         | pubkey_len | pubkey

to_list_entry = address_len | address | amount
from_list_entry = address_len | address | amount
```
Note: The amounts are sent as strings with decimal representation of IxiNumber values.
Note: address in to_list_entry or from_list_entry is either a full address or a special address nounce value. Use the functions in the class `DLT.Address` to convert them into a proper format.  
See also: [Address Format](#address-format)

***

# Wallet
## Relevant C# objects:
`DLT.WalletType`
`DLT.Wallet`

### Description
The `Wallet` object contains primarily the amount of funds for a specific Ixian DLT wallet. This structure is held and synchronized by the DLT Master nodes and checked using the field `walletStateChecksum` in the `Block` object.

### Wallet Types
Wallet types currently include:

| Value | Type name | Description |
| --- | --- | --- |
| 0 | Normal | Normal wallet |
| 1 | Multisig | Wallet, which requires multiple signatures in order to withdraw funds. |

### Wallet internal representation
| Field | Type | Description |
| --- | --- | --- |
| id | byte[] | Unique wallet address. The address is generated from the user's public key and the 'wallet nonce'. |
| balance | IxiNumber | Amount of funds in the wallet. |
| type | [WalletType](#wallet-types)  | Type of the wallet. |
| requiredSigs | byte | Only for `type == Multisig` - the number of required signatures before a transaction to spend funds from this wallet is valid. |
| allowedSigners | byte[][] | Addresses of other wallets who are allowed as signers on this wallet. Only for `type == Multisig`. |
| data | byte[] | Additional wallet data. Mainly planned to be used with S2. |
| publicKey | byte[] | Public key which is used to sign transactions for this wallet. This field may be empty, if the public key for a particular address is not yet known. |

### Specification
```
Length = varies, depending on contents
Format = id_len | id
         | balance
         | data_len | data
         | type
         | required_sigs
         | num_allowed_signers | allowed_signer[]
         | pubkey_len | pubkey

allowed_signer = address_len | address
```
Note: balance is encoded as a string with the decimal representation of IxiNumber.
