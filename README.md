# Soroban + Next.js Project

A full-stack Stellar Soroban smart contract dApp with a Next.js frontend.

## Project Structure

```
├── contract/                          # Rust workspace (Soroban smart contract)
│   ├── Cargo.toml                     # Workspace root (soroban-sdk v25)
│   ├── contracts/contract/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs                 # Contract implementation
│   │       └── test.rs                # Contract tests
│   └── Makefile
├── client/                            # Next.js frontend
│   ├── src/
│   │   └── app/
│   │       ├── layout.tsx
│   │       └── page.tsx
│   ├── package.json
│   └── next.config.ts
└── README.md
```

## Contract Development

### Prerequisites

- [Rust](https://rustup.rs/) with `wasm32v1-none` target
- [Stellar CLI](https://developers.stellar.org/docs/build/cli)

### Build

```bash
cd contract
stellar contract build
```

### Test

```bash
cd contract
cargo test
```

### Deploy

```bash
stellar keys generate dev --network testnet --fund
stellar contract deploy \
  --wasm target/wasm32v1-none/release/contract.wasm \
  --source-account dev --network testnet
```

## Client Development

### Prerequisites

- [Bun](https://bun.sh/) (or Node.js)

### Setup

```bash
cd client
bun install
```

### Development

```bash
cd client
bun dev
```

### Build

```bash
cd client
bun run build
```

## Integration

After deploying the contract, generate TypeScript bindings:

```bash
stellar contract bindings typescript \
  --network testnet \
  --contract-id <CONTRACT_ADDRESS> \
  --output-dir client/packages/contract
```

Then add the package dependency and use the typed client in the frontend.

## Tech Stack

- **Smart Contract**: Rust, Soroban SDK v25
- **Frontend**: Next.js, React, TypeScript, Tailwind CSS
- **Blockchain**: Stellar (Testnet)
- **Wallet**: Freighter

## Resources

- [Soroban Documentation](https://developers.stellar.org/docs/build/smart-contracts/overview)
- [Soroban Examples](https://github.com/stellar/soroban-examples)
- [Stellar SDK](https://developers.stellar.org/docs/tools/sdks)
- [Freighter Wallet](https://www.freighter.app/)
