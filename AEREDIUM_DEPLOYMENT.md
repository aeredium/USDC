# AEREDIUM — Bridged USDC Deployment Guide

This document records AEREDIUM-specific decisions and steps for deploying
bridged USDC on the AEREDIUM testnet (chain ID 1237) and mainnet, following
Circle's Bridged USDC Standard so the contract address is preserved on any
future upgrade to native issuance.

---

## Overview

| Item                  | Value                                          |
|-----------------------|------------------------------------------------|
| Origin chain          | Ethereum (mainnet / Sepolia testnet)           |
| Destination chain     | AEREDIUM (chain ID 1237)                       |
| Token name            | Bridged USDC (AEREDIUM)                        |
| Token symbol          | USDC.e                                         |
| Implementation        | FiatTokenV2_2.sol (circlefin/stablecoin-evm)  |
| Bridge layer          | Hyperlane (permissionless, no onboarding wait) |
| Upgrade path          | Bridged USDC Standard → native USDC via Circle |

---

## Prerequisites

1. Node.js ≥ 18, Yarn 1.22.19, Foundry (`forge`, `cast`, `anvil`)
2. A deployer EOA with AERX for gas on AEREDIUM testnet
3. AEREDIUM testnet RPC endpoint
4. Circle repo cloned: `git clone https://github.com/aeredium/USDC.git`

---

## Step 1 — Build the FiatToken contracts

```bash
cd USDC
nvm use          # uses .nvmrc
yarn install
forge build      # compiles with settings in foundry.toml
```

Verify Solidity version is `0.6.12` and optimizer runs is `10000000` in
`foundry.toml` before building. This bytecode parity is required by Circle.

---

## Step 2 — Configure environment

Copy `.env.example` to `.env` and populate:

```
DEPLOYER_PRIVATE_KEY=<your key>
RPC_URL=<AEREDIUM testnet RPC>
ETHERSCAN_KEY=<block explorer API key if available>
TOKEN_NAME="Bridged USDC (AEREDIUM)"
TOKEN_SYMBOL="USDC.e"
TOKEN_CURRENCY="USD"
TOKEN_DECIMALS=6
```

---

## Step 3 — Deploy FiatToken proxy and implementation

```bash
forge script scripts/deploy/deploy-fiat-token.s.sol \
  --rpc-url $RPC_URL \
  --broadcast \
  --private-key $DEPLOYER_PRIVATE_KEY
```

Record the deployed addresses:

| Contract              | Address |
|-----------------------|---------|
| FiatTokenProxy        | TBD     |
| FiatTokenV2_2 (impl) | TBD     |
| MasterMinter          | TBD     |

---

## Step 4 — Call all initialization functions

**Critical:** these are not permissioned and must be called at deploy time.

```bash
cast send <PROXY_ADDR> "initialize(string,string,string,uint8,address,address,address,address)" \
  "Bridged USDC (AEREDIUM)" "USDC.e" "USD" 6 \
  <masterMinter> <pauser> <blacklister> <owner> \
  --rpc-url $RPC_URL --private-key $DEPLOYER_PRIVATE_KEY

cast send <PROXY_ADDR> "initializeV2(string)" "Bridged USDC (AEREDIUM)" \
  --rpc-url $RPC_URL --private-key $DEPLOYER_PRIVATE_KEY

cast send <PROXY_ADDR> "initializeV2_1(address)" <lostAndFound> \
  --rpc-url $RPC_URL --private-key $DEPLOYER_PRIVATE_KEY

cast send <PROXY_ADDR> "initializeV2_2()" \
  --rpc-url $RPC_URL --private-key $DEPLOYER_PRIVATE_KEY
```

Also call each `initializeX` directly on the **implementation** contract to
lock them there as well.

---

## Step 5 — Configure bridge as minter

```bash
cast send <MASTER_MINTER_ADDR> "configureController(address,address)" \
  <controller> <bridge_minter> \
  --rpc-url $RPC_URL --private-key $DEPLOYER_PRIVATE_KEY
```

Set the bridge contract as the solo minter with appropriate mint allowance.

---

## Step 6 — Extract compiler metadata

After deployment, locate the compiler metadata JSON (typically in
`out/<ContractName>.sol/<ContractName>.metadata.json`) and preserve it.
Circle requires this for trustless bytecode verification at upgrade time.

See `doc/metadata_extraction.md` for the full extraction procedure.

---

## Step 7 — Deploy Hyperlane bridge (testnet)

Hyperlane is permissionless — no onboarding coordination required.

```bash
# Install Hyperlane CLI
npm install -g @hyperlane-xyz/cli

# Deploy core Hyperlane contracts to AEREDIUM testnet
hyperlane core deploy

# Deploy a Warp Route for USDC.e (lock on Ethereum Sepolia, mint on AEREDIUM)
hyperlane warp deploy
```

Configure the Warp Route so the AEREDIUM-side minter is the FiatTokenProxy
MasterMinter, with the bridge as the configured minter. See Hyperlane docs at
https://docs.hyperlane.xyz/docs/guides/deploy-warp-route.

---

## Upgrade path to native USDC

When AEREDIUM's bridged USDC supply, holder count, and app integrations are
sufficient, Circle will initiate the native upgrade process. The key
prerequisites are:

1. Bridge contracts are upgradeable and expose `burnLockedUSDC()`.
2. FiatTokenProxy exposes `transferUSDCRoles(address owner)`.
3. Testnet deployment mirrors mainnet configuration exactly.
4. Compiler metadata JSON is available for Circle's verification.

Contact Circle ecosystem partnerships at https://developers.circle.com to
initiate the upgrade discussion.

---

## Key references

| Resource                          | URL                                                                                   |
|-----------------------------------|---------------------------------------------------------------------------------------|
| Circle stablecoin-evm repo        | https://github.com/circlefin/stablecoin-evm                                          |
| Bridged USDC Standard (canonical) | https://github.com/circlefin/stablecoin-evm/blob/master/doc/bridged_USDC_standard.md |
| Circle Bridged USDC page          | https://www.circle.com/bridged-usdc                                                   |
| Deployment doc                    | doc/deployment.md                                                                     |
| Bytecode verification             | doc/bytecode_verification.md                                                          |
| Metadata extraction               | doc/metadata_extraction.md                                                            |
| Hyperlane Warp Route guide        | https://docs.hyperlane.xyz/docs/guides/deploy-warp-route                              |
| Circle Discord                    | https://discord.com/invite/buildoncircle                                              |
| Circle ecosystem partnerships     | https://developers.circle.com                                                         |
