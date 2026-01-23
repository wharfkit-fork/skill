---
name: wharf
description: WharfKit SDK for Antelope blockchain applications (EOS, WAX, Telos, Vaulta). Use when building web apps that interact with Antelope blockchains, implementing wallet authentication, creating/signing transactions, querying smart contract tables, managing sessions, or working with @wharfkit/* packages. Covers Session Kit (login/transact), Contract Kit (tables/actions), Account Kit, and the plugin ecosystem.
---

# WharfKit SDK

TypeScript SDK for building applications on Antelope blockchains (EOS, WAX, Telos, Vaulta).

## Package Hierarchy

```
@wharfkit/antelope        - Core types, serialization, APIClient
@wharfkit/common          - ChainDefinition, Chains namespace
@wharfkit/session         - SessionKit, Session, login/transact
@wharfkit/contract        - ContractKit, Contract, table queries
@wharfkit/account         - AccountKit for account operations
@wharfkit/resources       - RAM/REX/PowerUp calculations
@wharfkit/abicache        - ABI caching for services
@wharfkit/signing-request - ESR protocol, signing requests
@wharfkit/roborovski      - Roborovski history API client
@wharfkit/cli             - Code generation from deployed contracts
```

## Quick Reference

### APIClient Setup

```typescript
import { APIClient, FetchProvider } from "@wharfkit/antelope";

const client = new APIClient({ url: "https://eos.greymass.com" });
// Or with custom fetch:
const client = new APIClient({
  provider: new FetchProvider(url, { fetch }),
});
```

### ABICache

General-purpose ABI cache for services and backend applications:

```typescript
import { ABICache } from "@wharfkit/abicache";
import { APIClient, Name, ABI } from "@wharfkit/antelope";

const client = new APIClient({ url: "https://eos.greymass.com" });
const abiCache = new ABICache(client);

// Fetch ABI (cached after first request)
const abi = await abiCache.getAbi(Name.from("eosio.token"));

// Pre-load known ABIs
abiCache.setAbi(Name.from("mycontract"), ABI.from(myAbiJson));

// Used by SigningRequest, ContractKit, and other services
```

### Core Types

```typescript
import {
  Name,
  Asset,
  PublicKey,
  PrivateKey,
  Checksum256,
  PermissionLevel,
} from "@wharfkit/antelope";

const name = Name.from("alice");
const asset = Asset.from("10.0000 EOS");
const perm = PermissionLevel.from({ actor: "alice", permission: "active" });
```

### Chain Definitions

```typescript
import { Chains, ChainDefinition, TokenIdentifier } from "@wharfkit/common";

// Pre-configured chains
const eos = Chains.EOS;
const wax = Chains.WAX;

// Custom chain
const chain = ChainDefinition.from({
  id: config.id,
  url: config.endpoint,
  systemToken: TokenIdentifier.from({
    chain: config.id,
    contract: "eosio.token",
    symbol: "4,EOS",
  }),
});
```

### SessionKit Setup (Web Apps)

```typescript
import { SessionKit, Session } from "@wharfkit/session";
import WebRenderer from "@wharfkit/web-renderer";
import { WalletPluginAnchor } from "@wharfkit/wallet-plugin-anchor";

const sessionKit = new SessionKit(
  {
    appName: "myapp",
    chains: [Chains.EOS, Chains.WAX],
    ui: new WebRenderer(),
    walletPlugins: [new WalletPluginAnchor()],
  },
  {
    transactPlugins: [new TransactPluginResourceProvider()],
  },
);

// Login
const { session } = await sessionKit.login();

// Restore previous session
const session = await sessionKit.restore();

// Transact
const result = await session.transact({ action });
```

### Contract Interaction

**Method 1: Generated Code (Recommended)**

```bash
bunx @wharfkit/cli generate -u https://eos.greymass.com eosio.token -f src/contracts/token.ts
```

```typescript
import { Contract as TokenContract } from "./contracts/token";

const token = new TokenContract({ client });
const action = token.action("transfer", {
  from: "alice",
  to: "bob",
  quantity: "1.0000 EOS",
  memo: "",
});
const rows = await token.table("accounts", "alice").all();
```

**Method 2: ContractKit (Dynamic)**

```typescript
import { ContractKit } from "@wharfkit/contract";

const kit = new ContractKit({ client });
const contract = await kit.load("eosio.token");
const action = contract.action("transfer", data);
```

### Table Queries

```typescript
const table = contract.table("accounts", scopeName);

// Single row
const row = await table.get(primaryKey);
const first = await table.first();

// All rows (paginated internally)
const rows = await table.all();

// Cursor for large datasets
const cursor = table.query({ rowsPerAPIRequest: 100, maxRows: 1000 });
for await (const row of cursor) {
}

// Secondary index
const rows = await table
  .query({ index: "byscore", from: 1000, to: 5000 })
  .all();
```

### Action Creation

```typescript
import { PlaceholderAuth } from "@wharfkit/session";

// With typed contract
const action = contract.action("transfer", {
  from: "alice",
  to: "bob",
  quantity: "10.0000 EOS",
  memo: "",
});

// Manual action
import { Action } from "@wharfkit/antelope";
const action = Action.from({
  account: "eosio.token",
  name: "transfer",
  authorization: [PlaceholderAuth],
  data: { from, to, quantity, memo },
});

// Multiple actions
await session.transact({ actions: [action1, action2] });
```

## Reference Files

Load these based on task requirements:

- **Session Kit details**: See [SESSION.md](references/SESSION.md) - Login/logout, session management, wallet plugins
- **Contract Kit details**: See [CONTRACT.md](references/CONTRACT.md) - Table queries, cursors, actions, CLI code generation
- **Core types reference**: See [ANTELOPE.md](references/ANTELOPE.md) - Name, Asset, Struct, serialization
- **Patterns & best practices**: See [PATTERNS.md](references/PATTERNS.md) - Common implementations, state management
- **Signing Request (ESR)**: See [SIGNING-REQUEST.md](references/SIGNING-REQUEST.md) - ESR protocol, request creation/parsing
- **Network Resources**: See [RESOURCES.md](references/RESOURCES.md) - PowerUp, RAM, REX, resource management

## Type System Best Practices

### Use Actual Types for Storage, "Type" Variants for Input

```typescript
// Storage/interfaces - use actual types
interface Config {
  account: Name; // Not NameType
  amount: Asset; // Not AssetType
}

// Function parameters - accept "Type" variants
function transfer(from: NameType, to: NameType, quantity: AssetType);
```

### Trust the Types

```typescript
// Authorization is always PermissionLevel[] (required, always array)
action.authorization.some(auth => ...)  // No defensive checks needed
```

### Use .equals() and .from() Directly

```typescript
// .equals() accepts "Type" variants
permissionLevel.equals(auth); // auth can be PermissionLevel or object
name.equals("alice"); // accepts string

// .from() is idempotent
Name.from(value); // Works whether value is Name or string
```
