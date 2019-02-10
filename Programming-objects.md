`Under construction`

# Block
## C# Object
`DLT.Block`

## Description
Represents the fundamental structure of a DLT block, a basic object of the block chain.

## Fields
| Field | Type | Description |
| --- | --- | --- |
| blockNum | ulong | Sequential number of the block. |
| transactions | List<string> | List of all transaction IDs which were included in this block. |
| signatures | List<byte[][]> | List of all signatures on this block. |
| version | int | Block version. Current active version = 3. |
| blockChecksum | byte[] | SHA512 checksum of the block contents. Please note that the checksum does not include the signatures. (See: signatureFreezeChecksum) |
| lastBlockChecksum | byte[] | Checksum for the previous block in the chain. (blockNum - 1) |
| walletStateChecksum | byte[] | Checksum of the contents of the [Wallet State](#Wallet-State) |
| signatureFreezeChecksum | byte[] | Checksum for the fifth-previous block's signature fields. This 'locks' the signature field for the block `blockNum-5`. |
| timestamp | long | Unix epoch value, representing the moment this block was generated. (One second precision.) |
| difficulty | ulong | PoW Difficulty value, representing the hashing difficulty to calculate a `PoW Solution` for this block. (link wiki page on pow) |
| powField | byte[] | PoW solution for this block. Note: this field is not transmitted over the network, because it can easily be obtained from the [Transaction Pool](#Transaction-Pool)



# Block Chain
## C# Object
`DLT.BlockChain`

## Description
Represents the DLT blocks in the node's memory. If the node is a `full history node`, this is also the object which reads archived blocks from cold storage.

## Fields
| Field | Type | Description |
| --- | --- | --- |
| blocks | List<[Block](#Block)> | A sequential list of the Blocks in the current `redactedWindow`. |
| blocksDictionary | Dictionary<ulong, [Block](#Block)> | Secondary lookup method for blocks in memory for faster access. |
| Count | long | Number of blocks in memory. |



# Transaction
## C# Object
`DLT.Transaction`

## Description
Represents all possible transaction types that the network currently supports. In order to transfer funds or make a change to a wallet, you use the `Transaction` class to create a transaction object and send add it to the Node's [Transaction Pool](#Transaction-Pool). The node will then send it to the rest of the network, provided it passes validation.

## Enumerations
### Transaction Type
Represents the transaction type:

| Enum | Code | Description |
| --- | --- | --- |
| Normal | 0 | Generic transaction - transfer of funds from one set of wallets to another set of wallets. |
| PoWSolution | 1 | Special transaction for submitting a PoW solution for a specific block. The originator of this transaction is rewarded by the PoW solution reward, if the solution is valid. |
| StakingReward | 2 | Special transaction generated automatically by the network, which rewards participating nodes. (Based on the signature list for the blocks, which have had their signatures frozen - link to sigfreeze docs) |
| Genesis | 3 | Special transaction which is only valid in the very first block and creates the initial balance for some wallets, so that the network is able to start. |
| MultisigTX | 4 | Transaction which facilitates multiple-owner wallets and wallets which require majority approval before funds can be withdrawn. |
| ChangeMultisigWallet | 5 | Special transaction for changing the properties of a multisig wallet. |
| MultisigAddTxSignature | 6 | Special transaction, used only in combination with `MultisigTX`, which adds signatures for the originating `MultisigTX` transaction. |

### MultisigWalletChangeType
Type of change which is performed on a multisig wallet. Only valid for the Transaction type `ChangeMultisigWallet`.
| Enum | Code | Description |
| --- | --- | --- |
| AddSigner | 1 | Enables adding allowed signers for a multisig wallet. Note: This may also be used on a regular wallet, which is then converted to a multisig wallet. |
| DelSigner | 2 | Allows removing allowed signers from a multisig wallet. |
| ChangeReqSigs | 3 | Sets the number of required signatures before a `MultisigTX` is considered valid for a multisig wallet. |

## Fields
| Field | Type | Description |
| --- | --- | --- |
| version | int | Transaction version. |
| id | string | Unique name/identifier for the transaction. |
| type | int | [Transaction Type](#Transaction-Type) |
| amount | IxiNumber | Total amount of funds being transferred. For some wallet types this field is set to 0. |
| fee | IxiNumber | Total transaction fee. The fee is dependant on the Transaction object length in bytes and has a prescribed minimum. It may be increased by the user to prioritize certain transactions. |
| fromList | SortedDictionary<byte[], IxiNumber> | Addresses and amounts from which funds will be withdrawn. All addresses on the list must belong to the same wallet (same public + private key). |
| toList | SortedDictionary<byte[], IxiNumber> | Addresses and amounts where the funds will be deposited. |
| data | byte[] | Additional data. This field is used internally for some transaction types, but may also be set by the user in normal transactions. |
| blockHeight | ulong | Block number during which the transaction has been generated. This protects against replaying attacks. |
| nonce | int | A unique value per Node to guard against replaying attacks.|
| timeStamp | long | Unix epoch time stamp of the time when the transaction was generated. (One second precision.) |
| checksum | byte[] | SHA512 checksum of all the data in the Transaction object to prevent tampering. |
| signature | byte[] | Signature with the originating wallet's private key to confirm the Transaction's validity. |
| pubkey | byte[] | Public key of the signing wallet. If the public key is already stored in the [Wallet State](#Wallet-State), this may be empty to reduce size. |
| applied | ulong | Indicates whether this Transaction has already been applied to the Wallet State. The number indicates in which blockNum the transaction has been applied. |

# Transaction Pool
# Wallet
# Wallet State
# Address
# Presence List
