# Contract Kit Reference

## ContractKit Factory

```typescript
import { ContractKit } from '@wharfkit/contract'
import { APIClient } from '@wharfkit/antelope'

const client = new APIClient({ url: 'https://eos.greymass.com' })
const contractKit = new ContractKit({ client })

// Load contract (fetches ABI automatically, cached)
const contract = await contractKit.load('eosio.token')

// Access contract info
contract.account       // Name
contract.abi           // ABI
contract.actionNames   // string[]
contract.tableNames    // string[]
```

## CLI Code Generation (Recommended)

Generate type-safe contract classes:

```bash
# Generate from deployed contract
bunx @wharfkit/cli generate -u https://eos.greymass.com eosio.token -f src/contracts/token.ts

# From local ABI
bunx @wharfkit/cli generate -j abi.json mycontract -f src/contracts/mycontract.ts
```

Using generated code:

```typescript
import { Contract as TokenContract, Types, ActionParams } from './contracts/token'

const client = new APIClient({ url: 'https://eos.greymass.com' })
const token = new TokenContract({ client })

// Type-safe action creation (full autocomplete)
const action = token.action('transfer', {
  from: 'alice',      // Validated field
  to: 'bob',
  quantity: '10.0000 EOS',
  memo: 'payment'
})

// Type-safe table queries (properly typed rows)
const table = token.table('accounts', 'alice')
const rows = await table.all()  // Returns Types.account[]
console.log(rows[0].balance)    // Full autocomplete

// Access generated types
const transfer = Types.transfer.from({ from: 'alice', to: 'bob', quantity: '5.0000 EOS', memo: '' })
```

## Table Queries

### Basic Access

```typescript
// Get table (no scope)
const table = contract.table('global')

// Get table with scope
const table = contract.table('accounts', 'alice')
const table = contract.table('delband', accountName)
```

### Single Row

```typescript
// By primary key
const row = await table.get('EOS')
const row = await table.get(primaryKeyValue)

// First row
const row = await table.first()

// By secondary index
const row = await table.get(12345, { index: 'byscore' })
```

### All Rows

```typescript
// Fetch all (paginated internally)
const rows = await table.all()
```

### Query Cursor

For large datasets or controlled pagination:

```typescript
const cursor = table.query({
  scope: 'alice',              // Table scope
  from: 'TOKEN.A',             // Lower bound
  to: 'TOKEN.Z',               // Upper bound
  index: 'bysymbol',           // Secondary index name
  index_position: 'secondary', // Or use position
  key_type: 'i64',            // Key type
  maxRows: 1000,              // Max total rows
  rowsPerAPIRequest: 100,     // Batch size
  reverse: false              // Query direction
})

// Fetch batches
const batch1 = await cursor.next()
const batch2 = await cursor.next(50)

// Fetch remaining
const remaining = await cursor.all()

// Async iteration
for await (const row of cursor) {
  process(row)
}

// Reset cursor
cursor.reset()
```

### Secondary Index Queries

```typescript
// By index name (from ABI)
const cursor = table.query({ index: 'byscore', from: 1000, to: 5000 })

// By index position (when ABI lacks names)
const cursor = table.query({ index_position: 'secondary', from: 1000, to: 5000 })

// Reverse order
const cursor = table.query({ index: 'byscore', reverse: true })
```

### Table Scopes

Query which scopes exist:

```typescript
const scopeCursor = table.scopes()

for await (const scope of scopeCursor) {
  console.log(scope.scope, scope.count)
  
  // Query rows in this scope
  const rows = await table.query({ scope: String(scope.scope) }).all()
}
```

## Action Creation

```typescript
// Single action
const action = contract.action('transfer', {
  from: 'alice',
  to: 'bob',
  quantity: '10.0000 EOS',
  memo: 'Payment'
}, {
  authorization: [{ actor: 'alice', permission: 'active' }]
})

// Multiple actions
const actions = contract.actions([
  { name: 'transfer', data: { from: 'alice', to: 'bob', quantity: '5.0000 EOS', memo: '' } },
  { name: 'transfer', data: { from: 'alice', to: 'carol', quantity: '3.0000 EOS', memo: '' } }
], {
  authorization: [{ actor: 'alice', permission: 'active' }]
})
```

## Read-Only Actions

Execute without signing (contract must support):

```typescript
// Will automatically type if using a generated contract
const result = await contract.readonly('getbalance', { account: 'alice' })

// If using a dynamic contract and needs typed
interface BalanceResult { balance: Asset }
const result = await contract.readonly<BalanceResult>('getbalance', { account: 'alice' })
```

## Contract Validation

```typescript
if (contract.hasAction('transfer')) {
  const action = contract.action('transfer', data)
}

if (contract.hasTable('accounts')) {
  const table = contract.table('accounts')
}

console.log('Actions:', contract.actionNames)
console.log('Tables:', contract.tableNames)
```

## Pre-loading ABIs

```typescript
// ContractKit with pre-loaded ABIs
const kit = new ContractKit(
  { client },
  {
    abis: [
      { name: 'eosio.token', abi: tokenAbiJson },
      { name: 'eosio', abi: systemAbiJson }
    ]
  }
)

// Manual cache management
kit.abiCache.setAbi(Name.from('mycontract'), ABI.from(myAbi))
```

## Development Workflow

```json
// package.json
{
  "scripts": {
    "generate:contracts": "bun run generate:token && bun run generate:system",
    "generate:token": "bunx @wharfkit/cli generate -u https://eos.greymass.com eosio.token -f src/contracts/token.ts",
    "generate:system": "bunx @wharfkit/cli generate -u https://eos.greymass.com eosio -f src/contracts/system.ts"
  }
}
```

Regenerate when contract ABIs change, commit generated files.
