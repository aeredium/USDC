# Bridged USDC Standard

[Bridged USDC Standard](https://circle.com/blog/bridged-usdc-standard) is a
specification and process for deploying a bridged form of USDC on EVM
blockchains with optionality for Circle to seamlessly upgrade to native issuance
in the future.

The result is a secure and standardized way for any EVM blockchain and rollup
team to transfer ownership of a bridged USDC token contract to Circle to
facilitate an upgrade to native USDC, if and when both parties deem appropriate.

This document provides a high-level overview of the process. Note that this also
applies to implementations of bridged EURC (Circle's euro-backed stablecoin).

## How it works

1. Third-party team follows the standard to deploy their bridge contracts, or
   retains the ability to upgrade their bridge contracts in the future to
   incorporate the required functionality. (See [Bridge Contracts](#bridge-contracts))
2. Third-party team follows the standard to deploy their bridged USDC token
   contract. (See [Token Deployment](#token-deployment))
3. If and when a joint decision is made by the third-party team and Circle to
   securely transfer ownership of the bridged USDC token contract to Circle and
   perform an upgrade to native USDC, the following will take place:
   * Third-party team will pause bridging activity and reconcile in-flight
     bridging activity to finalize the total supply of bridged USDC on the
     destination chain.
   * Third-party team will securely re-assign the contract roles of the bridged
     USDC token contract to Circle.
   * Circle and the third-party team will jointly coordinate to burn an amount
     of native USDC locked in the bridge contract on the origin chain that
     equals the supply of bridged USDC on the destination chain and upgrade the
     bridged USDC token contract on the destination chain to native USDC.
4. The native USDC token contract seamlessly retains the existing supply,
   holders, and app integrations of the original bridged USDC token contract.

## Bridge Contracts

The third-party team's bridge contracts play an integral role in the process,
and must be upgradable in order to add the following functionality, which is
required to support the upgrade process.

1. *(Source and destination blockchains)* Ability to pause USDC bridging to
   create a lock on the supply.
2. *(Source blockchain)* Ability to burn locked USDC.

Circle recommends deferring adding this functionality to a later time through a
contract upgrade after Circle and the third-party team have jointly agreed to
proceed with an upgrade.

### 1) Ability to pause USDC bridging

The bridge contracts must be able to pause bridging, enabling a finalization of
the supply of the bridged token with that supply being fully backed by an amount
of native USDC on the source chain.

### 2) Ability to burn locked USDC

A final step during the upgrade is to burn locked USDC in the source blockchain
bridge contract. Circle will temporarily assign the bridge contract holding the
USDC balance the role of a zero-allowance USDC minter so it may burn its own
held balance but not mint new supply.

The bridge contract must expose a single function, only callable by a
Circle-controlled account:

```solidity
function burnLockedUSDC() external;
```

The function must:
1. Be only callable by a Circle-specified address.
2. Burn an amount of USDC held by the bridge that equals the total supply of
   bridged USDC finalized by the supply lock.

## Token Deployment

The third-party team's bridged USDC token contract is expected to be identical
to native USDC token contracts on other EVM blockchains. USDC uses a proxy
pattern, so the standard applies to both the implementation contract code and
the token proxy.

### Token Contract Code

To facilitate trustless contract verification by Circle:

1. Build the FiatToken contracts from source using:
   * Solidity version: `0.6.12`
   * Optimizer runs: `10000000`
   * Refer to `foundry.toml` for the full compiler configuration.
2. Deploy the locally compiled FiatToken contracts. See `doc/deployment.md`.
3. Extract the compiler metadata JSON and make it available to Circle for
   contract verification. See `doc/metadata_extraction.md`.

### Token Naming

Circle's recommended naming for a bridged USDC contract:

| Attribute    | Value                              |
|--------------|------------------------------------|
| Token Name   | `Bridged USDC (AEREDIUM)`          |
| Token Symbol | `USDC.e`                           |

### IMPORTANT NOTES

* Once deployed, the bridged token contract must not be upgraded to a new or
  different implementation at any time, outside of subsequent FiatToken versions
  authored by Circle.
* Once Circle decides to proceed with a bridge-to-native upgrade, the underlying
  bridge must not be modified or upgraded in any way.
* To be eligible for a bridge-to-native upgrade, the USDC and bridge contracts
  deployed on testnet must mirror the configuration used on mainnet.
* FiatToken has one-time use initialization functions that are not permissioned
  and **must** be called during contract deployment:
  - `initialize`
  - `initializeV2`
  - `initializeV2_1`
  - `initializeV2_2`

### Token Roles

FiatToken uses a minter pattern. For a bridged deployment, configure the
destination bridge as the solo minter. The individual FiatToken roles (Owner,
Pauser, Blacklister, MasterMinter) should be assigned to the bridge or a
separate upgradeable contract.

#### Transferring roles to Circle at upgrade time

The bridge contract must expose:

```solidity
function transferUSDCRoles(address owner) external;
```

This function must:
1. Be only callable by a Circle-specified address.
2. Transfer the Implementation Owner role to the `owner` parameter address.
3. Transfer the ProxyAdmin role to the function caller (if assigned to the bridge).

Additionally, all configured minters must be removed prior to or concurrently
with the role transfer.

## For more information

Reach out on [Circle's Discord](https://discord.com/invite/buildoncircle) for
questions not addressed here. The canonical source for this document is:
https://github.com/circlefin/stablecoin-evm/blob/master/doc/bridged_USDC_standard.md
