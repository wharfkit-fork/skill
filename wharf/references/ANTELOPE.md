# @wharfkit/antelope Reference

Core types, serialization, and API client for Antelope blockchains.

## Type Imports

```typescript
import {
  // Account/Permission
  Name, NameType,
  PermissionLevel, PermissionLevelType,
  
  // Assets/Tokens
  Asset, AssetType,
  Symbol, SymbolType,
  
  // Cryptography
  PublicKey, PublicKeyType,
  PrivateKey, PrivateKeyType,
  Signature, SignatureType,
  Checksum256, Checksum256Type,
  
  // Integers
  Int8, Int16, Int32, Int64, Int128,
  UInt8, UInt16, UInt32, UInt64, UInt128,
  Float32, Float64, Float128,
  
  // Binary
  Bytes, Blob,
  
  // Time
  TimePoint, TimePointSec, BlockTimestamp,
  
  // Blockchain
  Action, Transaction, ABI,
  Authority, KeyWeight, WaitWeight, PermissionLevelWeight,
  
  // API
  APIClient, FetchProvider,
  
  // Serialization
  Serializer, Struct
} from '@wharfkit/antelope'
```

## Name

12 characters max, lowercase a-z, 1-5, period.

```typescript
const name = Name.from('alice')
const name = Name.from('eosio.token')

// Validation
Name.from('INVALID')     // Throws (uppercase)
Name.from('toolongname1')// Throws (>12 chars)

// Methods
name.toString()          // 'alice'
String(name)             // 'alice'
name.equals('alice')     // true (accepts NameType)
name.equals(otherName)   // true

// Comparison
name.equals(Name.from('bob'))  // false
```

## Asset

Amount with precision and symbol.

```typescript
const asset = Asset.from('10.0000 EOS')
const asset = Asset.from('100.00 WAX')

// From units
const asset = Asset.from(100000, '4,EOS')  // 10.0000 EOS

// Properties
asset.value              // 10 (Float64)
asset.units              // 100000n (Int64)
asset.symbol.precision   // 4
asset.symbol.code        // Symbol.Code('EOS')

// Arithmetic
const sum = asset.adding(Asset.from('5.0000 EOS'))
const diff = asset.subtracting(other)

// Comparison
asset.equals('10.0000 EOS')     // true
asset.greaterThan(other)
asset.lessThan(other)

// String
asset.toString()         // '10.0000 EOS'
```

## PermissionLevel

Actor@permission pair for authorization.

```typescript
const perm = PermissionLevel.from({ actor: 'alice', permission: 'active' })
const perm = PermissionLevel.from('alice@active')

// Properties
perm.actor              // Name
perm.permission         // Name

// Methods
perm.toString()         // 'alice@active'
perm.equals({ actor: 'alice', permission: 'active' })  // accepts object
```

## PublicKey / PrivateKey

```typescript
// Generate
const privateKey = PrivateKey.generate('K1')
const publicKey = privateKey.toPublic()

// From string
const privateKey = PrivateKey.from('5K...')
const publicKey = PublicKey.from('EOS...')
const publicKey = PublicKey.from('PUB_K1_...')

// Properties
publicKey.type           // 'K1', 'R1', or 'WA'

// Methods
String(publicKey)        // 'PUB_K1_...'
publicKey.toLegacyString('EOS')  // 'EOS...'
```

## Checksum256

SHA-256 hash (commonly used for transaction IDs, chain IDs).

```typescript
const hash = Checksum256.from('abc123...')
const hash = Checksum256.hash(data)

hash.equals(otherHash)
hash.toString()          // hex string
```

## Struct (Custom Types)

Define typed data structures:

```typescript
import { Struct, Name, Asset } from '@wharfkit/antelope'

@Struct.type('transfer')
class Transfer extends Struct {
  @Struct.field(Name)
  declare from: Name
  
  @Struct.field(Name)
  declare to: Name
  
  @Struct.field(Asset)
  declare quantity: Asset
  
  @Struct.field('string')
  declare memo: string
}

// Create instance
const transfer = Transfer.from({
  from: 'alice',
  to: 'bob',
  quantity: '10.0000 EOS',
  memo: 'payment'
})

// Access typed fields
transfer.from              // Name instance
transfer.quantity          // Asset instance
transfer.quantity.value    // 10
```

## APIClient

```typescript
const client = new APIClient({ url: 'https://eos.greymass.com' })

// With custom fetch
const client = new APIClient({
  provider: new FetchProvider(url, { fetch: customFetch })
})

// Chain API
await client.v1.chain.get_info()
await client.v1.chain.get_block({ block_num_or_id: 12345 })
await client.v1.chain.get_account({ account_name: 'alice' })
await client.v1.chain.get_abi({ account_name: 'eosio.token' })

// Table rows (low-level, prefer Contract Kit)
await client.v1.chain.get_table_rows({
  code: 'eosio.token',
  table: 'accounts',
  scope: 'alice',
  limit: 100
})

// Push transaction
await client.v1.chain.push_transaction(signedTx)
await client.v1.chain.send_transaction(signedTx)
```

## Action

```typescript
import { Action, PermissionLevel } from '@wharfkit/antelope'

const action = Action.from({
  account: 'eosio.token',
  name: 'transfer',
  authorization: [
    PermissionLevel.from({ actor: 'alice', permission: 'active' })
  ],
  data: {
    from: 'alice',
    to: 'bob',
    quantity: '10.0000 EOS',
    memo: ''
  }
})

// Properties
action.account           // Name
action.name              // Name
action.authorization     // PermissionLevel[]
action.data             // Bytes (serialized)
```

## Transaction

```typescript
import { Transaction, Action, TimePointSec } from '@wharfkit/antelope'

const tx = Transaction.from({
  expiration: TimePointSec.fromMilliseconds(Date.now() + 120000),
  ref_block_num: 12345,
  ref_block_prefix: 67890,
  actions: [action1, action2]
})
```

## ABI

```typescript
const abi = ABI.from(abiJson)

abi.version              // 'eosio::abi/1.2'
abi.structs              // Struct definitions
abi.actions              // Action definitions
abi.tables               // Table definitions

// Find struct
const transferStruct = abi.structs.find(s => s.name === 'transfer')
```

## Serializer

```typescript
import { Serializer } from '@wharfkit/antelope'

// Encode
const bytes = Serializer.encode({
  object: { from: 'alice', to: 'bob', quantity: '1.0000 EOS', memo: '' },
  type: 'transfer',
  abi: contractAbi
})

// Decode
const data = Serializer.decode({
  data: bytes,
  type: 'transfer',
  abi: contractAbi
})

// Encode struct
const bytes = Serializer.encode({ object: myStruct })
```

## Type Variants

Each type has a "Type" variant for accepting input:

| Actual Type | Type Variant | Accepts |
|-------------|--------------|---------|
| Name | NameType | Name \| string |
| Asset | AssetType | Asset \| string |
| PermissionLevel | PermissionLevelType | PermissionLevel \| object |
| PublicKey | PublicKeyType | PublicKey \| string |
| Checksum256 | Checksum256Type | Checksum256 \| string |

Use actual types for storage, Type variants for function parameters.

## Integers

```typescript
// Create
const u64 = UInt64.from(12345)
const i128 = Int128.from('12345678901234567890')

// Arithmetic
u64.adding(other)
u64.subtracting(other)
u64.multiplying(other)
u64.dividing(other)

// Comparison
u64.equals(other)
u64.greaterThan(other)
u64.lessThan(other)

// Conversion
Number(u64)              // JS number (may lose precision)
u64.toString()           // string
```
