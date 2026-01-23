# Network Resources Reference

Antelope blockchain resource management: PowerUp, RAM, REX calculations.

**Package**: `@wharfkit/resources`

## Overview

Antelope blockchains use three primary resources:

- **CPU** - Computation time (microseconds, replenishes over 24h)
- **NET** - Network bandwidth (bytes, replenishes over 24h)
- **RAM** - Persistent storage (bytes, purchased/sold)

Resources can be acquired via:

- **PowerUp** - Rent CPU/NET for 24 hours (modern method)
- **Staking** - Stake tokens for CPU/NET (legacy, deprecated on EOS)
- **REX** - Resource Exchange (legacy rental system)
- **RAM** - Buy/sell directly from system contract

## Setup

```typescript
import {
  Resources,
  PowerUpState,
  RAMState,
  REXState,
  SampleUsage,
} from "@wharfkit/resources";
import { APIClient } from "@wharfkit/antelope";

const client = new APIClient({ url: "https://eos.greymass.com" });

const resources = new Resources({
  api: client,
  sampleAccount: "eosio.reserv", // Account to sample for usage calculations
  symbol: "EOS", // Optional, defaults to chain's system token
});
```

## PowerUp (CPU/NET Rental)

Modern resource rental system - rent CPU/NET for 24 hours.

### Get PowerUp State

```typescript
const powerupState = await resources.v1.powerup.get_state();
const powerup = PowerUpState.from(powerupState);
```

### Calculate Costs

```typescript
// Get sampled network usage (needed for accurate pricing)
const sample = await resources.getSampledUsage();

// CPU: Price per millisecond
const cpuPricePerMs = powerup.cpu.price_per_ms(sample, 10); // Cost for 10ms CPU
const cpuPricePer100ms = powerup.cpu.price_per_ms(sample, 100);

// NET: Price per kilobyte
const netPricePerKb = powerup.net.price_per_kb(sample, 10); // Cost for 10KB NET

// Get frac (fractional amount for powerup action)
const cpuFrac = powerup.cpu.frac_by_ms(sample, 10); // Frac for 10ms
const netFrac = powerup.net.frac_by_kb(sample, 10); // Frac for 10KB
```

### PowerUp Action

```typescript
import { Asset, Int64 } from "@wharfkit/antelope";

function createPowerupAction(
  payer: string,
  receiver: string,
  cpuMs: number,
  netKb: number,
  powerup: PowerUpState,
  sample: SampleUsage,
  maxPayment: Asset,
) {
  const cpuFrac = Int64.from(powerup.cpu.frac_by_ms(sample, cpuMs));
  const netFrac = Int64.from(powerup.net.frac_by_kb(sample, netKb));

  return {
    account: "eosio",
    name: "powerup",
    authorization: [{ actor: payer, permission: "active" }],
    data: {
      payer,
      receiver,
      days: 1, // Always 1 for PowerUp
      net_frac: netFrac,
      cpu_frac: cpuFrac,
      max_payment: maxPayment,
    },
  };
}
```

### Check Account Resource Needs

```typescript
import { API, Int64 } from "@wharfkit/antelope";

interface AccountResources {
  cpu: Int64; // Available CPU in microseconds
  net: Int64; // Available NET in bytes
  ram: Int64; // Available RAM in bytes
}

function getAccountResources(account: API.v1.AccountObject): AccountResources {
  return {
    cpu: account.cpu_limit.max.subtracting(account.cpu_limit.current_used),
    net: account.net_limit.max.subtracting(account.net_limit.current_used),
    ram: account.ram_quota.subtracting(account.ram_usage),
  };
}

function needsCPU(resources: AccountResources, minMs: number): boolean {
  const minMicroseconds = Int64.from(minMs * 1000);
  return resources.cpu.lt(minMicroseconds);
}

function needsNET(resources: AccountResources, minKb: number): boolean {
  const minBytes = Int64.from(minKb * 1000);
  return resources.net.lt(minBytes);
}
```

**Important**: Use `max - current_used` to calculate available resources, NOT the `available` field. The `available` field only updates after transactions and goes stale, while `current_used` reflects real-time usage within the current billing window.

## RAM Management

### Get RAM State

```typescript
const ramState = await resources.v1.ram.get_state();
const ram = RAMState.from(ramState);
```

### Calculate RAM Prices

```typescript
// Price per kilobyte
const pricePerKB = ram.price_per_kb(1); // Cost for 1 KB
const priceFor10KB = ram.price_per_kb(10); // Cost for 10 KB

// Price per byte
const pricePerByte = ram.price_per(1);
```

### Buy RAM Actions

```typescript
// Buy RAM by bytes
function buyRAMBytes(payer: string, receiver: string, bytes: number) {
  return {
    account: "eosio",
    name: "buyrambytes",
    authorization: [{ actor: payer, permission: "active" }],
    data: { payer, receiver, bytes },
  };
}

// Buy RAM by token amount
function buyRAM(payer: string, receiver: string, quantity: Asset) {
  return {
    account: "eosio",
    name: "buyram",
    authorization: [{ actor: payer, permission: "active" }],
    data: { payer, receiver, quant: quantity },
  };
}

// Sell RAM
function sellRAM(account: string, bytes: number) {
  return {
    account: "eosio",
    name: "sellram",
    authorization: [{ actor: account, permission: "active" }],
    data: { account, bytes },
  };
}
```

## REX (Resource Exchange)

Legacy rental system, still available on some chains.

### Get REX State

```typescript
const rexState = await resources.v1.rex.get_state();
const rex = REXState.from(rexState);
```

### REX Conversions

```typescript
// Convert REX tokens to system tokens
const tokensFromRex = rex.value_of_rex(rexAmount);

// Convert system tokens to REX
const rexFromTokens = rex.rex_value_of(tokenAmount);
```

## Sampled Usage

For accurate PowerUp pricing, sample the network's current usage:

```typescript
const sample = await resources.getSampledUsage();

// Sample contains current network utilization metrics
// Used internally by price_per_ms and price_per_kb calculations
```

## Complete Resource Provider Example

```typescript
import { Resources, PowerUpState, SampleUsage } from "@wharfkit/resources";
import { Asset, Int64, Name, API } from "@wharfkit/antelope";

interface ResourceRequirements {
  cpuRequired: boolean;
  netRequired: boolean;
}

class ResourceManager {
  private resources: Resources;
  private systemToken: Asset.Symbol;

  constructor(client: APIClient, sampleAccount: string, symbol: string) {
    this.resources = new Resources({ api: client, sampleAccount });
    this.systemToken = Asset.Symbol.from(symbol);
  }

  async checkAccountNeeds(
    account: API.v1.AccountObject,
    minCpuMs: number,
    minNetKb: number,
  ): ResourceRequirements {
    const current = {
      cpu: account.cpu_limit.max.subtracting(account.cpu_limit.current_used),
      net: account.net_limit.max.subtracting(account.net_limit.current_used),
    };

    return {
      cpuRequired: current.cpu.lt(Int64.from(minCpuMs * 1000)),
      netRequired: current.net.lt(Int64.from(minNetKb * 1000)),
    };
  }

  // Note: Always use max - current_used for available resources.
  // The `available` field goes stale between transactions.

  async calculatePowerupCost(
    cpuMs: number,
    netKb: number,
    requirements: ResourceRequirements,
  ): Promise<{
    cpuCost: Asset;
    netCost: Asset;
    cpuFrac: Int64;
    netFrac: Int64;
  }> {
    const powerupState = await this.resources.v1.powerup.get_state();
    const powerup = PowerUpState.from(powerupState);
    const sample = await this.resources.getSampledUsage();

    let cpuCost = Asset.from(0, this.systemToken);
    let netCost = Asset.from(0, this.systemToken);
    let cpuFrac = Int64.from(0);
    let netFrac = Int64.from(0);

    if (requirements.cpuRequired) {
      const cost = powerup.cpu.price_per_ms(sample, cpuMs);
      cpuFrac = Int64.from(powerup.cpu.frac_by_ms(sample, cpuMs));
      cpuCost = Asset.fromFloat(cost, this.systemToken);
    }

    if (requirements.netRequired) {
      const cost = powerup.net.price_per_kb(sample, netKb);
      netFrac = Int64.from(powerup.net.frac_by_kb(sample, netKb));
      netCost = Asset.fromFloat(cost, this.systemToken);
    }

    return { cpuCost, netCost, cpuFrac, netFrac };
  }

  createPowerupAction(
    payer: Name,
    receiver: Name,
    cpuFrac: Int64,
    netFrac: Int64,
    maxPayment: Asset,
  ) {
    return {
      account: "eosio",
      name: "powerup",
      authorization: [{ actor: payer, permission: "active" }],
      data: {
        payer,
        receiver,
        days: 1,
        net_frac: netFrac,
        cpu_frac: cpuFrac,
        max_payment: maxPayment,
      },
    };
  }
}
```

## Staking (Legacy)

For chains still using the staking model:

```typescript
// Delegate bandwidth (stake)
function delegateBW(
  from: string,
  receiver: string,
  stakeCpu: Asset,
  stakeNet: Asset,
  transfer: boolean = false,
) {
  return {
    account: "eosio",
    name: "delegatebw",
    authorization: [{ actor: from, permission: "active" }],
    data: {
      from,
      receiver,
      stake_net_quantity: stakeNet,
      stake_cpu_quantity: stakeCpu,
      transfer, // true = gift stake, false = can undelegate later
    },
  };
}

// Undelegate bandwidth (unstake)
function undelegateBW(
  from: string,
  receiver: string,
  unstakeCpu: Asset,
  unstakeNet: Asset,
) {
  return {
    account: "eosio",
    name: "undelegatebw",
    authorization: [{ actor: from, permission: "active" }],
    data: {
      from,
      receiver,
      unstake_net_quantity: unstakeNet,
      unstake_cpu_quantity: unstakeCpu,
    },
  };
}
```

## Resource Thresholds

Common thresholds for resource provider implementations:

```typescript
const RESOURCE_THRESHOLDS = {
  // Minimum resources to maintain
  MIN_CPU_MS: 5, // 5ms CPU
  MIN_NET_KB: 1, // 1KB NET

  // Default powerup amounts
  DEFAULT_CPU_MS: 10, // 10ms CPU per powerup
  DEFAULT_NET_KB: 5, // 5KB NET per powerup

  // RAM thresholds
  MIN_RAM_BYTES: 3000, // 3KB minimum RAM
};
```

## Error Handling

```typescript
try {
  const state = await resources.v1.powerup.get_state();
} catch (error) {
  if (error.message.includes("not found")) {
    // PowerUp not enabled on this chain - use staking
  } else if (error.message.includes("timeout")) {
    // API request timed out - retry
  }
}
```
