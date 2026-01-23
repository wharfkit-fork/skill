# Signing Request (ESR) Reference

EOSIO Signing Request protocol for creating transportable transaction requests.

**Package**: `@wharfkit/signing-request`
**Spec**: [EEP-7](https://github.com/eosio-eps/EEPs/blob/master/EEPS/eep-7.md)

## Overview

ESR allows applications to create signing requests (transactions) that can be passed to wallets via URI links, QR codes, or other transports. The protocol supports:

- Single or multiple actions
- Full transactions
- Placeholder authorization (resolved by signer)
- Callbacks for response handling
- Chain specification

## Setup

```typescript
import { SigningRequest } from "@wharfkit/signing-request";
import { ABICache } from "@wharfkit/abicache";
import { APIClient } from "@wharfkit/antelope";

const client = new APIClient({ url: "https://eos.greymass.com" });
const abiCache = new ABICache(client);

const opts = {
  zlib: {
    deflateRaw: (data: Uint8Array) => new Uint8Array(pako.deflateRaw(data)),
    inflateRaw: (data: Uint8Array) => new Uint8Array(pako.inflateRaw(data)),
  },
  abiProvider: abiCache,
};
```

### Bun Runtime Setup

```typescript
const opts = {
  zlib: {
    deflateRaw: (data: Uint8Array) => Bun.deflateSync(Buffer.from(data)),
    inflateRaw: (data: Uint8Array) => Bun.inflateSync(Buffer.from(data)),
  },
  abiProvider: new ABICache(client),
};
```

### Node.js Setup

```typescript
import zlib from "zlib";

const opts = {
  zlib: {
    deflateRaw: (data: Uint8Array) =>
      new Uint8Array(zlib.deflateRawSync(Buffer.from(data))),
    inflateRaw: (data: Uint8Array) =>
      new Uint8Array(zlib.inflateRawSync(Buffer.from(data))),
  },
  abiProvider: abiCache,
};
```

## Creating Signing Requests

### From Actions

```typescript
import {
  SigningRequest,
  PlaceholderName,
  PlaceholderPermission,
} from "@wharfkit/signing-request";

const actions = [
  {
    account: "eosio.token",
    name: "transfer",
    authorization: [
      {
        actor: PlaceholderName, // '............1' - resolved by signer
        permission: PlaceholderPermission, // '............2' - resolved by signer
      },
    ],
    data: {
      from: PlaceholderName,
      to: "recipient",
      quantity: "1.0000 EOS",
      memo: "payment",
    },
  },
];

const request = await SigningRequest.create({ actions }, opts);
```

### From Transaction

```typescript
import { Transaction, Name } from "@wharfkit/antelope";

const transaction = Transaction.from({
  actions,
  expiration: "2024-12-31T23:59:59",
  ref_block_num: 1234,
  ref_block_prefix: 5678,
});

const request = await SigningRequest.create({ transaction }, opts);
```

### With Chain Specification

```typescript
const request = await SigningRequest.create(
  {
    actions,
    chainId: "73e4385a2708e6d7048834fbc1079f2fabb17b3c125b146af438971e90716c4d", // Jungle testnet
  },
  opts,
);

// Or use chain alias
const request = await SigningRequest.create(
  {
    actions,
    chainId: 1, // EOS mainnet alias
  },
  opts,
);
```

### With Callback

```typescript
const request = await SigningRequest.create(
  {
    actions,
    callback: {
      url: "https://myapp.com/callback",
      background: true, // Don't redirect user
    },
  },
  opts,
);
```

## Encoding & Decoding

### Encode to URI String

```typescript
const encoded = request.encode();
// Returns: 'esr://gmNgZGRkAIFXBqEFopc6760yugsVYWBggtKCMIEFRnclpF9eTWUACgAA'

// For QR codes or links
const uri = `esr://${encoded}`;
// Or with scheme: 'esr://gmNgZGRkAIFX...'
```

### Decode from String

```typescript
// Accepts with or without 'esr://' prefix
const request = SigningRequest.from("esr://gmNgZGRkAIFX...", opts);
// Or just the payload
const request = SigningRequest.from("gmNgZGRkAIFX...", opts);
```

### Handling Prefix Variations

```typescript
function parseSigningRequest(
  input: string,
  opts: SigningRequestOptions,
): SigningRequest {
  let payload = input;
  if (!input.startsWith("esr:")) {
    payload = "esr://" + input;
  }
  return SigningRequest.from(payload, opts);
}
```

## Resolving Requests

Resolving templates placeholders and adds TAPOS values.

```typescript
// Get chain info for TAPOS
const info = await client.v1.chain.get_info();
const block = await client.v1.chain.get_block(info.head_block_num);

// Fetch required ABIs
const abis = await request.fetchAbis(abiProvider);

// Resolve for specific signer
const resolved = request.resolve(
  abis,
  {
    actor: "myaccount",
    permission: "active",
  },
  block,
);

// Access resolved data
resolved.transaction; // Full transaction object
resolved.serializedTransaction; // Uint8Array ready for signing
resolved.signer; // PermissionLevel used
```

### ResolvedSigningRequest Properties

```typescript
interface ResolvedSigningRequest {
  request: SigningRequest; // Original request
  signer: PermissionLevel; // Account that will sign
  transaction: Transaction; // Templated transaction
  serializedTransaction: Uint8Array; // Ready for signature
}
```

## From Packed/Serialized Transactions

For EEP-8 resource provider implementations:

```typescript
import { PackedTransaction, Transaction } from "@wharfkit/antelope";

// From packed transaction (common in resource provider requests)
async function fromPackedTransaction(packed: {
  signatures: string[];
  compression: number;
  packed_context_free_data: string;
  packed_trx: string;
}): Promise<SigningRequest> {
  const decoded = PackedTransaction.from(packed);
  return SigningRequest.create(
    {
      transaction: decoded.getTransaction(),
    },
    opts,
  );
}

// From deserialized transaction object
async function fromTransaction(transaction: {
  expiration: string;
  ref_block_num: number;
  ref_block_prefix: number;
  actions: Action[];
}): Promise<SigningRequest> {
  const contracts = transaction.actions.map((a) => Name.from(a.account));
  const abis = await Promise.all(
    contracts.map(async (account) => ({
      contract: account,
      abi: await abiCache.getAbi(account),
    })),
  );
  return SigningRequest.create(
    {
      transaction: Transaction.from(transaction, abis),
    },
    opts,
  );
}
```

## Placeholders

Use placeholders when the signer isn't known at request creation time:

```typescript
import {
  PlaceholderName,       // '............1' - signer's account name
  PlaceholderPermission  // '............2' - signer's permission
} from '@wharfkit/signing-request'

// In authorization
authorization: [{
  actor: PlaceholderName,
  permission: PlaceholderPermission
}]

// In action data
data: {
  from: PlaceholderName,  // Will be replaced with signer's account
  to: 'fixedrecipient',
  quantity: '1.0000 EOS',
  memo: ''
}
```

## Request Inspection

```typescript
const request = SigningRequest.from(encoded, opts);

// Get chain ID
const chainId = request.getChainId();

// Check if request has specific action
const hasTransfer = request.data.req[1].some(
  (action) => action.name === "transfer",
);

// Get all actions
const actions = request.getRawActions();

// Get info fields (metadata)
const info = request.getInfos();
```

## Callbacks

```typescript
// Create with callback
const request = await SigningRequest.create(
  {
    actions,
    callback: {
      url: "https://app.com/callback/{{tx}}",
      background: true,
    },
  },
  opts,
);

// Callback URL supports placeholders:
// {{tx}} - transaction ID
// {{sig}} - first signature
// {{bn}} - block number
// {{sa}} - signer account
// {{sp}} - signer permission
```

## Error Handling

```typescript
try {
  const request = SigningRequest.from(input, opts);
} catch (error) {
  if (error.message.includes("Invalid signing request")) {
    // Malformed or corrupted request
  } else if (error.message.includes("zlib")) {
    // Compression/decompression error
  } else if (error.message.includes("ABI")) {
    // Missing ABI for contract
  }
}
```

## Common Patterns

### Resource Provider (EEP-8)

```typescript
async function processResourceProviderRequest(body: {
  request?: string;
  transaction?: TransactionJSON;
  packedTransaction?: PackedTransactionJSON;
}): Promise<SigningRequest> {
  if (body.request) {
    return SigningRequest.from(body.request, opts);
  }
  if (body.transaction) {
    return fromTransaction(body.transaction);
  }
  if (body.packedTransaction) {
    return fromPackedTransaction(body.packedTransaction);
  }
  throw new Error("No valid request payload");
}
```

### QR Code Generation

```typescript
import QRCode from "qrcode";

const request = await SigningRequest.create({ actions }, opts);
const uri = request.encode();

// Generate QR code
const qrDataUrl = await QRCode.toDataURL(uri);
```

### Deep Link

```typescript
const request = await SigningRequest.create({ actions }, opts);
const encoded = request.encode();

// Anchor wallet deep link
const anchorLink = `anchor://signing-request/${encoded}`;

// Generic ESR link
const esrLink = `esr:${encoded}`;
```
