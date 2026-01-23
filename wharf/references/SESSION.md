# Session Kit Reference

## SessionKit Factory

Creates and manages sessions for web applications.

```typescript
import { SessionKit, Session } from '@wharfkit/session'
import WebRenderer from '@wharfkit/web-renderer'
import { WalletPluginAnchor } from '@wharfkit/wallet-plugin-anchor'
import { TransactPluginResourceProvider } from '@wharfkit/transact-plugin-resource-provider'

const sessionKit = new SessionKit(
  {
    appName: 'myapp',
    chains: [Chains.EOS, Chains.WAX, Chains.Telos],
    ui: new WebRenderer({ minimal: true }),
    walletPlugins: [
      new WalletPluginAnchor(),
      new WalletPluginCloudWallet(),
      new WalletPluginScatter()
    ]
  },
  {
    transactPlugins: [new TransactPluginResourceProvider()],
    accountCreationPlugins: [],
    allowModify: true,
    expireSeconds: 120
  }
)
```

## Login

```typescript
// Interactive login (shows wallet selector UI)
const { session } = await sessionKit.login()

// Login with specific wallet
const { session } = await sessionKit.login({ walletPlugin: 'wallet-plugin-anchor' })

// Login with specific chain
const { session } = await sessionKit.login({ chain: Chains.EOS.id })

// Login returns LoginResult
interface LoginResult {
  session: Session
  response: WalletPluginLoginResponse
}
```

## Session Restoration

```typescript
// Restore previous session (returns null if none)
const session = await sessionKit.restore()

// Restore specific session
const session = await sessionKit.restore(serializedSession)

// Check for existing session before login
let session = await sessionKit.restore()
if (!session) {
  const result = await sessionKit.login()
  session = result.session
}
```

## Logout

```typescript
// Logout current session
await sessionKit.logout()

// Logout specific session
await sessionKit.logout(session)
```

## Session Object

```typescript
interface Session {
  // Properties
  chain: ChainDefinition
  actor: Name
  permission: Name
  permissionLevel: PermissionLevel
  client: APIClient
  walletPlugin: WalletPlugin
  
  // Methods
  transact(args: TransactArgs, options?: TransactOptions): Promise<TransactResult>
  serialize(): SerializedSession
}
```

## Transact

```typescript
// Single action
const result = await session.transact({
  action: contract.action('transfer', data)
})

// Multiple actions
const result = await session.transact({
  actions: [action1, action2, action3]
})

// Full transaction
const result = await session.transact({
  transaction: Transaction.from(txData)
})

// ESR signing request
const result = await session.transact({
  request: 'esr://...'
})

// Options
const result = await session.transact({ action }, {
  broadcast: true,           // Default: true
  expireSeconds: 120,        // Default: 120
  allowModify: true,         // Allow plugins to modify tx
  transactPlugins: [],       // Override plugins for this call
})
```

## TransactResult

```typescript
interface TransactResult {
  chain: ChainDefinition
  request: SigningRequest
  resolved: ResolvedSigningRequest
  response?: TransactResponse       // If broadcast: true
  revisions: TransactRevisions
  signatures: Signature[]
  signer: PermissionLevel
  transaction: ResolvedTransaction
}

// After broadcast
const txId = result.response?.transaction_id
```

## Wallet Plugins

Common wallet plugins:

```typescript
import { WalletPluginAnchor } from '@wharfkit/wallet-plugin-anchor'
import { WalletPluginCloudWallet } from '@wharfkit/wallet-plugin-cloudwallet'
import { WalletPluginScatter } from '@wharfkit/wallet-plugin-scatter'
import { WalletPluginTokenPocket } from '@wharfkit/wallet-plugin-tokenpocket'
import { WalletPluginLedger } from '@wharfkit/wallet-plugin-ledger'
import { WalletPluginPrivateKey } from '@wharfkit/wallet-plugin-privatekey'
import { WalletPluginMetaMask } from '@wharfkit/wallet-plugin-metamask'

// PrivateKey plugin (for scripts/testing)
const walletPlugin = new WalletPluginPrivateKey('5K...')

// Creating session without SessionKit (scripts)
const session = new Session({
  chain: Chains.EOS,
  actor: 'myaccount',
  permission: 'active',
  walletPlugin: new WalletPluginPrivateKey(privateKey)
})
```

## Transact Plugins

```typescript
import { TransactPluginResourceProvider } from '@wharfkit/transact-plugin-resource-provider'
import { TransactPluginAutocorrect } from '@wharfkit/transact-plugin-autocorrect'

// Resource provider - covers CPU/NET costs
new TransactPluginResourceProvider({
  endpoints: ['https://eos.greymass.com']
})
```

## ABICache

```typescript
import { ABICache } from '@wharfkit/session'

const abiCache = new ABICache(client)

// Pre-load ABIs
abiCache.setAbi(Name.from('eosio.token'), tokenAbi)

// Pass to session
const session = new Session({ ...args }, { abiCache })

// Or to SessionKit
const sessionKit = new SessionKit({ ...config }, { abiCache })
```

## Session Serialization

```typescript
// Serialize for storage
const serialized: SerializedSession = session.serialize()
// { chain, actor, permission, walletPlugin: { id, data } }

// Store in localStorage
localStorage.setItem('session', JSON.stringify(serialized))

// Restore
const stored = JSON.parse(localStorage.getItem('session'))
const session = await sessionKit.restore(stored)
```

## PlaceholderAuth

Use when authorization will be filled by session:

```typescript
import { PlaceholderAuth } from '@wharfkit/session'

const action = Action.from({
  account: 'eosio.token',
  name: 'transfer',
  authorization: [PlaceholderAuth],  // Replaced with session.permissionLevel
  data: { from: '............1', to: 'bob', quantity: '1.0000 EOS', memo: '' }
})
```

## Multi-Chain Sessions

```typescript
// SessionKit manages multiple sessions
const sessionKit = new SessionKit({
  appName: 'myapp',
  chains: [Chains.EOS, Chains.WAX, Chains.Telos],
  ...
})

// Get all sessions
const sessions = sessionKit.getSessions()

// Switch between sessions
await sessionKit.setCurrentSession(session)
```
