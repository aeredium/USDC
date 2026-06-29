# AEREDIUM — USDC Deployment

This repository contains everything needed to deploy **Bridged USDC** on the
AEREDIUM blockchain following Circle's official
[Bridged USDC Standard](https://www.circle.com/bridged-usdc), preserving the
contract address for a seamless future upgrade to native USDC issuance by Circle.

---

## What is in this repo

| Path                          | Contents                                                          |
|-------------------------------|-------------------------------------------------------------------|
| `contracts/`                  | Circle's audited FiatToken contracts (v1 through v2.2)           |
| `contracts/minting/`          | MasterMinter, Controller, MinterController                       |
| `scripts/deploy/`             | Foundry deployment scripts for FiatToken and MasterMinter        |
| `doc/bridged_USDC_standard.md`| Circle's full Bridged USDC Standard specification                |
| `doc/deployment.md`           | Step-by-step deployment procedure                                |
| `doc/bytecode_verification.md`| How to verify bytecode parity with Circle                        |
| `doc/metadata_extraction.md`  | How to extract compiler metadata for Circle verification          |
| `doc/tokendesign.md`          | FiatToken architecture and design decisions                      |
| `doc/upgrade.md`              | Upgrade procedure (bridged → native)                             |
| `doc/masterminter.md`         | MasterMinter role configuration                                  |
| `AEREDIUM_DEPLOYMENT.md`      | **AEREDIUM-specific deployment steps and decisions**             |
| `cached_artifacts/`           | Pre-built proxy bytecode from OP Mainnet for bytecode parity     |
| `.env.example`                | Environment variable template                                    |
| `foundry.toml`                | Compiler configuration (Solidity 0.6.12, 10M optimizer runs)     |

---

## Quick start

```bash
git clone https://github.com/aeredium/USDC.git
cd USDC
nvm use
npm i -g yarn@1.22.19
yarn install
forge build
```

See [AEREDIUM_DEPLOYMENT.md](./AEREDIUM_DEPLOYMENT.md) for the full
testnet deployment procedure.

---

## Compiler requirements (critical)

Circle requires bytecode parity for trustless verification. Use exactly:

| Setting          | Value      |
|------------------|------------|
| Solidity version | `0.6.12`   |
| Optimizer runs   | `10000000` |

These are already set in `foundry.toml`. Do not change them.

---

## Contracts

### Core

| Contract             | Path                                        |
|----------------------|---------------------------------------------|
| FiatTokenV2_2        | `contracts/v2/FiatTokenV2_2.sol`           |
| FiatTokenProxy       | `contracts/upgradeability/FiatTokenProxy.sol` |
| MasterMinter         | `contracts/minting/MasterMinter.sol`        |

### Roles

| Role               | Who holds it (AEREDIUM deployment) |
|--------------------|-------------------------------------|
| Owner              | AEREDIUM multisig (to be set)       |
| MasterMinter       | MasterMinter contract               |
| Minter             | Hyperlane bridge contract           |
| Pauser             | AEREDIUM multisig                   |
| Blacklister        | AEREDIUM multisig                   |
| ProxyAdmin         | AEREDIUM multisig                   |

All roles must be transferable to Circle at upgrade time via `transferUSDCRoles(address)`.

---

## Upstream source

All contract code is sourced verbatim from Circle's official repository:
https://github.com/circlefin/stablecoin-evm

Circle's LICENSE applies to all contract source files.

---

## Key links

- Circle Bridged USDC Standard: https://www.circle.com/bridged-usdc
- Circle stablecoin-evm: https://github.com/circlefin/stablecoin-evm
- Circle ecosystem partnerships: https://developers.circle.com
- Hyperlane (bridge): https://docs.hyperlane.xyz
- Circle Discord: https://discord.com/invite/buildoncircle
