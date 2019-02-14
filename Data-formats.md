`Under construction`

# Notes
## Used conventions
The vertical line symbol `|` indicates concatenation, either string or byte array.  
E.g.: "abcd"|"efgh" = "abcdefgh", and  
```
{ 0x01, 0x02, 0x03 } | { 0x04, 0x05, 0x06} = { 0x01, 0x02, 0x03, 0x04, 0x05, 0x06 }
```

## Relevant functions
- **sha512(data)** represents calculating a SHA-512 hash on the input `data`.
- **sha512sq(data)** represents calculating a SHA-512 hash twice on the input `data` - equivalent to sha512(sha512(data)).
- **sha512qu(data)** represents calculating a SHA-512 hash four times on the input `data` - equivalent to sha512(sha512(sha512(sha512(data)))).
- **truncate(value, n)** returns the first `n` elements of `value`. If the `value` is an ASCII string, it returns the first `n` ASCII characters. If `value` is a byte array, it returns the first `n` bytes.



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
