`Under construction`

# Notes
## Used conventions
The vertical line symbol `|` indicates concatenation, either string or byte array.  
E.g.: "abcd"|"efgh" = "abcdefgh", and  
{ 0x01, 0x02, 0x03 } | { 0x04, 0x05, 0x06} = { 0x01, 0x02, 0x03, 0x04, 0x05, 0x06 }  

## Relevant functions
**- sha512(data)** represents calculating a SHA-512 hash on the input `data`.
**- sha512sq(data)** represents calculating a SHA-512 hash twice on the input `data` - equivalent to sha512(sha512(data)).
**- sha512qu(data)** represents calculating a SHA-512 hash four times on the input `data` - equivalent to sha512(sha512(sha512(sha512(data)))).
**- truncate(value, n)** returns the first `n` elements of `value`. If the `value` is an ASCII string, it returns the first `n` ASCII characters. If `value` is a byte array, it returns the first `n` bytes.



# Address Format
## Relevant C# objects:
`DLT.Address`

## v0 Addresses:
### Specification
Length = 36 bytes  
Format = version | raw_address | checksum  
  
version = 1 byte, always 0x0 for addresses v0  
raw_address = 32 bytes, `truncate(sha512qu(pubkey) , 32)`  
checksum = 3 bytes, `truncate(sha512sq(version|raw_address), 3)`  

For the primary address (the first address generated from a specific public key):  
pubkey_or_address = 44 bytes, `truncate(sha512qu(public_key), 44)`  
  
For subsequent addresses:  
pubkey_or_address = 44 bytes, `truncate(sha512qu(primay_address|nonce), 44)`  

### Description
A v0 address always start with the byte 0. The address itself is represented by a truncated sha512qu hash of the wallet's public key (pubkey length may vary). The hash is truncated to 32 bytes. Finally, another sha512sq hash is calculated from the 33-byte array (version|address) and truncated to 3 bytes, which are appended to the address, thus yielding 36 total bytes for a complete address.


## v1 Addresses:
### Specification
Length = 48 bytes  
Format = version | raw_address | checksum  
  
version = 1 byte, always 0x1 for addresses v1  
raw_address = 44 bytes, `truncate(sha512sq(pubkey_or_address), 44)`  
checksum = 3 bytes, `truncate(sha512sq(version|raw_address), 3)`  

For the primary address (the first address generated from a specific public key):  
pubkey_or_address = 44 bytes, `truncate(sha512sq(public_key), 44)`  
  
For subsequent addresses:  
pubkey_or_address = 44 bytes, `truncate(sha512sq(primay_address|nonce), 44)`  

### Description
The wallet's public key is used to generate a 44-byte truncated sha512 hash, which is designated the `primary address`. This address is implied to have a `nonce` value of 0.  
When a subsequent address is required for the same public key, the `nonce` value is incremented and a new address is generated from the `primary address` and the new `nonce` value. Implementations might decide to use random `nonce` values, rather than sequential, but make sure that `nonce` values do not repeat - same `nonce` value will produce the same address.

This enables Ixian to rapidly generate as many new addresses as required with a low computational impact. Verification of the new addresses requires the original public key, but since that may be cached, transactions need only include the `primary address` and the `nonce` value, reducing network requirements.


# Key format
## Relevant C# objects:
`DLT.IxianKeyPair`  
`DLT.CyrptoLib`  

## v0 Public key
### Specification
Length = 523 bytes  
Format = raw_pubkey (see v1 raw_pubkey)  

### Description
The v0 public key does not have any headers and is always 523 bytes long (4096-bit keys)

## v1 Public key (and v0 Public key with header)
### Specification
Length = variable  
Format = address_version | pubkey_version | raw_pubkey  
  
address_version = 1 byte, always 0x1 (future use)  
pubkey_version = 4 bytes, always 0x0 (future use)  
raw_pubkey =   mod_len | modulus  
             | pub_exp_len | pub_exponent  
             | p_len | p_prime  
             | q_len | q_prime  
             | dp_len | dp_exponent1  
             | dq_len | dq_exponent2  
             | iq_len | inverse_q  
             | d_len | d_private_exponent  
### Description
v1 Pubkey includes the minimum version of address it is able to generate, as well as the version of the pubkey record.  
Note: v0 and v1 pubkeys have exactly the same raw layout, the only difference is the prepended header for v1.

