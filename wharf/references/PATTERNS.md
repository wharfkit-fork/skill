# WharfKit Patterns & Best Practices

## State Management (Svelte)

### WharfState Class Pattern

```typescript
import { SessionKit, Session, ABICache } from '@wharfkit/session'
import ContractKit from '@wharfkit/contract'
import WebRenderer from '@wharfkit/web-renderer'

export class WharfState {
  public session?: Session = $state<Session>()
  public sessions: SerializedSession[] = $state([])
  public sessionKit?: SessionKit
  public contractKit?: ContractKit
  public abiCache?: ABICache

  init(network: NetworkState) {
    this.abiCache = new ABICache(network.client)
    this.contractKit = new ContractKit({ client: network.client })
    
    this.sessionKit = new SessionKit({
      appName: 'myapp',
      chains: this.chains,
      ui: new WebRenderer({ minimal: true }),
      walletPlugins
    }, {
      transactPlugins
    })
  }

  async login(options?: LoginOptions) {
    const result = await this.sessionKit!.login(options)
    this.session = result.session
    return result
  }

  async logout(session?: Session) {
    await this.sessionKit!.logout(session ?? this.session)
    this.session = undefined
  }

  async restore() {
    this.session = await this.sessionKit!.restore()
    return this.session
  }

  async transact(args: TransactArgs) {
    if (!this.session) throw new Error('No session')
    return this.session.transact(args)
  }
}
```

### NetworkState Pattern

```typescript
import { APIClient, FetchProvider } from '@wharfkit/antelope'
import { ChainDefinition } from '@wharfkit/common'
import { Resources, RAMState, REXState } from '@wharfkit/resources'

export class NetworkState {
  public client: APIClient
  public chain: ChainDefinition
  public contracts: DefaultContracts
  public resources: Resources

  constructor(config: ChainConfig) {
    this.chain = ChainDefinition.from(config)
    this.client = new APIClient({
      provider: new FetchProvider(config.endpoint, { fetch })
    })
    this.contracts = new DefaultContracts(this.client)
    this.resources = new Resources({
      api: this.client,
      sampleAccount: 'eosio.reserv',
      symbol: config.systemToken.symbol
    })
  }
}
```

## Contract Organization

### DefaultContracts Pattern

Pre-instantiate commonly used contracts:

```typescript
import { Contract as SystemContract } from './contracts/system'
import { Contract as TokenContract } from './contracts/token'
import { Contract as MsigContract } from './contracts/msig'

export class DefaultContracts {
  public system: SystemContract
  public token: TokenContract
  public msig: MsigContract

  constructor(client: APIClient) {
    this.system = new SystemContract({ client })
    this.token = new TokenContract({ client })
    this.msig = new MsigContract({ client })
  }
}
```

### Export Pattern

```typescript
// src/lib/contracts/index.ts
import { Contract as TokenContract } from './token'
import { Contract as SystemContract } from './system'
import { APIClient } from '@wharfkit/antelope'

const client = new APIClient({ url: process.env.API_URL! })

export const tokenContract = new TokenContract({ client })
export const systemContract = new SystemContract({ client })
```

## Transaction Patterns

### Single Action Transaction

```typescript
const action = contract.action('transfer', {
  from: session.actor,
  to: recipient,
  quantity: Asset.from('10.0000 EOS'),
  memo: 'payment'
})

const result = await session.transact({ action })
const txId = result.response?.transaction_id
```

### Multi-Action Transaction

```typescript
const actions = [
  contracts.system.action('newaccount', { creator, name, owner, active }),
  contracts.system.action('buyrambytes', { payer, receiver, bytes }),
  contracts.system.action('delegatebw', { from, receiver, stake_net, stake_cpu, transfer })
]

const result = await session.transact({ actions })
```

### Typed Action Builder

```typescript
class TransferBuilder {
  constructor(private contract: TokenContract) {}
  
  transfer(from: NameType, to: NameType, quantity: AssetType, memo: string) {
    return this.contract.action('transfer', { from, to, quantity, memo })
  }
  
  issue(to: NameType, quantity: AssetType, memo: string) {
    return this.contract.action('issue', { to, quantity, memo })
  }
}
```

## Table Query Patterns

### Efficient Batch Processing

```typescript
async function* processInBatches<T>(
  table: Table<T>,
  batchSize = 100
): AsyncGenerator<T[]> {
  const cursor = table.query({ rowsPerAPIRequest: batchSize })
  let batch = await cursor.next()
  while (batch.length > 0) {
    yield batch
    batch = await cursor.next()
  }
}

// Usage
for await (const batch of processInBatches(contract.table('accounts', scope))) {
  await Promise.all(batch.map(processRow))
}
```

### Scope Iteration

```typescript
async function queryAllScopes<T>(table: Table<T>) {
  const results: Map<string, T[]> = new Map()
  
  for await (const scope of table.scopes()) {
    const rows = await table.query({ scope: String(scope.scope) }).all()
    results.set(String(scope.scope), rows)
  }
  
  return results
}
```

### Cached Table Queries

```typescript
class CachedQuery<T> {
  private cache: T[] | null = null
  private lastFetch = 0
  private ttl = 60000 // 1 minute
  
  constructor(private table: Table<T>) {}
  
  async get(): Promise<T[]> {
    if (this.cache && Date.now() - this.lastFetch < this.ttl) {
      return this.cache
    }
    this.cache = await this.table.all()
    this.lastFetch = Date.now()
    return this.cache
  }
  
  invalidate() {
    this.cache = null
  }
}
```

## Resource Calculations

```typescript
import { RAMState, REXState, PowerUpState, Resources } from '@wharfkit/resources'

const resources = new Resources({
  api: client,
  sampleAccount: 'eosio.reserv',
  symbol: 'EOS'
})

// RAM pricing
const ramState = await resources.v1.ram.get_state()
const pricePerKB = RAMState.from(ramState).price_per_kb(1)

// REX conversions  
const rexState = await resources.v1.rex.get_state()
const rex = REXState.from(rexState)
const tokensFromRex = rex.value_of_rex(rexAmount)
const rexFromTokens = rex.rex_value_of(tokenAmount)
```

## Plugin Configuration

### Wallet Plugins Setup

```typescript
import { WalletPluginAnchor } from '@wharfkit/wallet-plugin-anchor'
import { WalletPluginCloudWallet } from '@wharfkit/wallet-plugin-cloudwallet'
import { WalletPluginScatter } from '@wharfkit/wallet-plugin-scatter'
import { WalletPluginPrivateKey } from '@wharfkit/wallet-plugin-privatekey'

// Production plugins
export const walletPlugins = [
  new WalletPluginAnchor(),
  new WalletPluginCloudWallet(),
  new WalletPluginScatter()
]

// Development - add private key
if (process.env.DEV_PRIVATE_KEY) {
  walletPlugins.push(new WalletPluginPrivateKey(process.env.DEV_PRIVATE_KEY))
}
```

### Transact Plugins Setup

```typescript
import { TransactPluginResourceProvider } from '@wharfkit/transact-plugin-resource-provider'

export const transactPlugins = [
  new TransactPluginResourceProvider({
    endpoints: ['https://eos.greymass.com']
  })
]
```

## Error Handling

### Transaction Error Handler

```typescript
async function safeTransact(session: Session, args: TransactArgs) {
  try {
    return await session.transact(args)
  } catch (error) {
    if (error.message.includes('CPU')) {
      console.error('Insufficient CPU - need to stake or use resource provider')
    } else if (error.message.includes('NET')) {
      console.error('Insufficient NET bandwidth')
    } else if (error.message.includes('RAM')) {
      console.error('Insufficient RAM - need to buy more')
    } else if (error.message.includes('expired')) {
      console.error('Transaction expired - try again')
    } else if (error.message.includes('duplicate')) {
      console.error('Duplicate transaction')
    }
    throw error
  }
}
```

### Query Retry Pattern

```typescript
async function queryWithRetry<T>(
  fn: () => Promise<T>,
  retries = 3,
  delay = 1000
): Promise<T> {
  for (let i = 0; i < retries; i++) {
    try {
      return await fn()
    } catch (error) {
      if (i === retries - 1) throw error
      await new Promise(r => setTimeout(r, delay * (i + 1)))
    }
  }
  throw new Error('Max retries exceeded')
}
```

## SSR Considerations

### Server-Side Client

```typescript
// No session/wallet on server - only read operations
export function createSSRClient(endpoint: string) {
  return new APIClient({
    provider: new FetchProvider(endpoint, { fetch })
  })
}

// Server-side contract queries
export async function getTokenBalance(account: string) {
  const client = createSSRClient(process.env.API_URL!)
  const token = new TokenContract({ client })
  const rows = await token.table('accounts', account).all()
  return rows[0]?.balance
}
```

### Hydration Pattern

```typescript
// Server loads data, client hydrates with session
export async function load({ fetch }) {
  const client = createSSRClient(endpoint)
  const contract = new TokenContract({ client })
  const balances = await contract.table('accounts', 'eosio').all()
  
  return { balances }  // Serializable data only
}
```

## Best Practices Summary

1. **Use generated contracts** - Always prefer `@wharfkit/cli` generated code for type safety
2. **Export contract instances** - Create once, import everywhere
3. **Paginate large queries** - Use cursors with `rowsPerAPIRequest`
4. **Specify scopes** - Always provide scope for scoped tables
5. **Trust types** - Don't add defensive checks for typed properties
6. **Use Type variants for input** - Accept `NameType`, `AssetType` in functions
7. **Store actual types** - Use `Name`, `Asset` in interfaces/state
8. **Handle errors gracefully** - Catch specific blockchain error types
9. **Cache ABIs** - Use `ABICache` to avoid repeated fetches
10. **Pre-load known ABIs** - For generated contracts, ABIs are embedded
