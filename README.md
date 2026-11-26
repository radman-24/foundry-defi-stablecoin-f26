# Decentralized Stable Coin (DSC)

A minimal, overcollateralized, algorithmic stablecoin built with [Foundry](https://book.getfoundry.sh/). DSC is pegged to **1 USD**, backed by exogenous collateral (**wETH** and **wBTC**), and governed entirely by code: no governance, no fees, no admin keys after deployment.

The design is loosely based on MakerDAO's DSS (DAI), stripped down to its essentials.

> ⚠️ **Disclaimer:** This project is for educational purposes only. It has **not** been audited. Do not use it in production or with real funds.

---

## Table of Contents

- [Decentralized Stable Coin (DSC)](#decentralized-stable-coin-dsc)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [How It Works](#how-it-works)
    - [Example](#example)
  - [Architecture](#architecture)
    - [`DecentralizedStableCoin.sol`](#decentralizedstablecoinsol)
    - [`DSCEngine.sol`](#dscenginesol)
    - [`libraries/OracleLib.sol`](#librariesoraclelibsol)
  - [Project Structure](#project-structure)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Environment Variables](#environment-variables)
  - [Usage](#usage)
    - [Run a local chain](#run-a-local-chain)
    - [Deploy locally](#deploy-locally)
    - [Interact with the protocol](#interact-with-the-protocol)
  - [Testing](#testing)
    - [Test suites](#test-suites)
  - [Deployment](#deployment)
    - [Sepolia testnet](#sepolia-testnet)
  - [Known Limitations](#known-limitations)
  - [Security Considerations](#security-considerations)
  - [License](#license)
  - [Author](#author)

---

## Overview

| Property            | Value                                   |
| ------------------- | --------------------------------------- |
| Collateral          | Exogenous: wETH, wBTC                   |
| Stability mechanism | Algorithmic (minting rules in code)     |
| Peg                 | 1 DSC = 1 USD                           |
| Minimum collateral  | 200% (liquidation threshold = 50%)      |
| Liquidation bonus   | 10%                                     |
| Price oracle        | Chainlink Data Feeds (with stale check) |
| Solidity            | `^0.8.19`                               |

The core invariant of the system:

> The total USD value of all collateral held by the protocol must always be greater than the total supply of DSC.

---

## How It Works

1. **Deposit collateral.** Users deposit wETH or wBTC into `DSCEngine`.
2. **Mint DSC.** Users can mint DSC up to 50% of their collateral's USD value (i.e. they must stay 200% overcollateralized).
3. **Maintain a healthy position.** Every account has a *health factor*:

   ```
   healthFactor = (collateralValueInUsd * LIQUIDATION_THRESHOLD / 100) * 1e18 / totalDscMinted
   ```

   A health factor **below 1e18 (1.0)** means the position can be liquidated. Accounts with no debt have an infinite (`type(uint256).max`) health factor.
4. **Burn & redeem.** Users repay their debt by burning DSC and can then redeem their collateral, as long as the health factor remains ≥ 1 afterwards.
5. **Liquidate.** If a user's health factor drops below 1, anyone can repay part (or all) of that user's DSC debt and receive the equivalent collateral **plus a 10% bonus**.

### Example

- Alice deposits **10 ETH** at $2,000/ETH → **$20,000** of collateral.
- She can mint at most **$10,000 DSC**.
- If ETH falls and her health factor drops below 1, Bob can burn, e.g., 100 DSC of her debt and receive **$110 worth of ETH** from her collateral.

---

## Architecture

### `DecentralizedStableCoin.sol`
An ERC20 token (`DSC`) built on OpenZeppelin's `ERC20Burnable` and `Ownable`. Ownership is transferred to `DSCEngine` on deployment, so **only the engine can mint and burn DSC**.

### `DSCEngine.sol`
The core of the protocol. It handles collateral deposits/withdrawals, minting/burning of DSC, health factor calculations and liquidations. Protected with `ReentrancyGuard` and follows the Checks-Effects-Interactions pattern.

| Function                                                           | Description                                                |
| ------------------------------------------------------------------ | ---------------------------------------------------------- |
| `depositCollateral(token, amount)`                                 | Deposit an allowed collateral token                        |
| `mintDsc(amount)`                                                  | Mint DSC against deposited collateral                      |
| `depositCollateralAndMintDsc(token, collateral, dsc)`              | Deposit and mint in a single transaction                   |
| `burnDsc(amount)`                                                  | Burn DSC to reduce your debt                               |
| `redeemCollateral(token, amount)`                                  | Withdraw collateral (health factor must stay ≥ 1)          |
| `redeemCollateralForDsc(token, collateral, dsc)`                   | Burn DSC and redeem collateral in one transaction          |
| `liquidate(collateral, user, debtToCover)`                         | Liquidate an undercollateralized user and earn a 10% bonus |
| `getHealthFactor(user)`                                            | View a user's current health factor                        |
| `getAccountInformation(user)`                                      | Returns total DSC minted and collateral value in USD       |
| `getUsdValue(token, amount)` / `getTokenAmountFromUsd(token, usd)` | Price conversion helpers                                   |

### `libraries/OracleLib.sol`
A wrapper around Chainlink's `latestRoundData()` that **reverts if the price is stale** (no update in more than **3 hours**, or a bad round). If the oracle stops updating, `DSCEngine` intentionally freezes rather than operate on bad data.

---

## Project Structure

```
.
├── src/
│   ├── DecentralizedStableCoin.sol   # ERC20 stablecoin (owned by the engine)
│   ├── DSCEngine.sol                 # Core protocol logic
│   └── libraries/
│       └── OracleLib.sol             # Chainlink stale-price checks
├── script/
│   ├── DeployDSC.s.sol               # Deployment script
│   └── HelperConfig.s.sol            # Per-network config (Sepolia / local Anvil mocks)
└── test/
    ├── mocks/
    │   ├── ERC20Mock.sol
    │   └── MockV3Aggregator.sol
    ├── unit/
    │   ├── DSCEngineTest.t.sol
    │   ├── DecentralizedStablecoinTest.t.sol
    │   └── OracleLibTest.t.sol
    └── fuzz/
        ├── Handler.t.sol             # Constrains fuzzer calls
        └── OpenInvariantTest.t.sol   # Invariant tests
```

---

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Foundry](https://book.getfoundry.sh/getting-started/installation) (`forge`, `cast`, `anvil`)

Verify your installation:

```bash
forge --version
```

### Installation

```bash
git clone <your-repo-url>
cd <your-repo-folder>
forge install
forge build
```

If dependencies are not installed automatically, install them manually:

```bash
forge install foundry-rs/forge-std
forge install OpenZeppelin/openzeppelin-contracts
forge install smartcontractkit/chainlink-brownie-contracts
```

Make sure your `foundry.toml` has matching remappings, for example:

```toml
remappings = [
    "@openzeppelin/contracts=lib/openzeppelin-contracts/contracts",
    "@chainlink/contracts=lib/chainlink-brownie-contracts/contracts",
]
```

### Environment Variables

Create a `.env` file (never commit it):

```bash
PRIVATE_KEY=<your_deployer_private_key>            # used on Sepolia
DEFAULT_ANVIL_KEY=<anvil_default_private_key>      # used on local Anvil (any Anvil test key)
SEPOLIA_RPC_URL=<your_sepolia_rpc_url>
ETHERSCAN_API_KEY=<your_etherscan_api_key>
```

> `DEFAULT_ANVIL_KEY` is read by `HelperConfig` via `vm.envUint`, so it must be defined in your `.env` for local deployments and tests. Anvil prints its pre-funded test keys when it starts. Never use these keys on a real network.

---

## Usage

### Run a local chain

```bash
anvil
```

### Deploy locally

When deployed on a local chain, `HelperConfig` automatically deploys mock WETH/WBTC tokens and mock Chainlink price feeds (ETH = $2,000, BTC = $1,000).

```bash
forge script script/DeployDSC.s.sol:DeployDSC --rpc-url http://127.0.0.1:8545 --broadcast
```

### Interact with the protocol

Using `cast` (replace addresses with your deployed ones):

```bash
# Approve the engine to spend your WETH
cast send <WETH> "approve(address,uint256)" <DSC_ENGINE> 10ether --rpc-url <RPC_URL> --private-key <KEY>

# Deposit 10 WETH and mint 100 DSC
cast send <DSC_ENGINE> "depositCollateralAndMintDsc(address,uint256,uint256)" <WETH> 10ether 100ether --rpc-url <RPC_URL> --private-key <KEY>

# Check your health factor
cast call <DSC_ENGINE> "getHealthFactor(address)(uint256)" <YOUR_ADDRESS> --rpc-url <RPC_URL>
```

---

## Testing

Run the whole test suite:

```bash
forge test
```

Useful variations:

```bash
forge test -vvv                      # verbose output with traces
forge test --match-test testGetUsdValue
forge coverage                       # coverage report
forge snapshot                       # gas snapshot
```

### Test suites

- **Unit tests** (`test/unit`): cover deposits, minting, burning, redemption, liquidation (including the "health factor not improved" case), price conversions and getters, plus `DecentralizedStableCoin` and `OracleLib` behavior.
- **Invariant / fuzz tests** (`test/fuzz`): a `Handler` contract guides the fuzzer through valid sequences of `depositCollateral`, `mintDsc` and `redeemCollateral`, while the invariant test asserts that:
  1. The total value of collateral in the protocol is **always ≥ total DSC supply**.

  Run only the invariants with:

  ```bash
  forge test --match-contract OpenInvariantTest -vvv
  ```

> Note: price-change fuzzing in the handler is intentionally disabled, because a sudden collateral price crash can legitimately break the "overcollateralized" invariant.

---

## Deployment

### Sepolia testnet

`HelperConfig` uses the following Sepolia configuration when `block.chainid == 11155111`:

| Asset                  | Address                                      |
| ---------------------- | -------------------------------------------- |
| ETH/USD Chainlink feed | `0x694AA1769357215DE4FAC081bf1f309aDC325306` |
| BTC/USD Chainlink feed | `0x1b44F3514812d835EB1BDB0acB33d3fA3351Ee43` |
| WETH                   | `0xdd13E55209Fd76AfE204dBda4007C227904f0a81` |
| WBTC                   | `0x8f3Cf7ad23Cd3CaDbD9735AFf958023239c6A063` |

```bash
source .env
forge script script/DeployDSC.s.sol:DeployDSC \
  --rpc-url $SEPOLIA_RPC_URL \
  --broadcast \
  --verify \
  --etherscan-api-key $ETHERSCAN_API_KEY
```

The deploy script:

1. Deploys `DecentralizedStableCoin` (owned by the deployer).
2. Deploys `DSCEngine` with the collateral tokens and price feeds.
3. Transfers DSC ownership to `DSCEngine`.

---

## Known Limitations

- **Requires overcollateralization.** If collateral value falls to ≤ 100% of the DSC debt before liquidators can act, there is no incentive to liquidate and the system becomes insolvent. There is currently no mechanism to handle protocol insolvency (e.g. a treasury / surplus buffer).
- **Oracle dependency.** If a Chainlink feed becomes stale (> 3 hours), all price-dependent functions revert and the protocol freezes **by design**. Funds can remain locked until the feed recovers.
- **Price feed decimals.** The engine assumes Chainlink feeds return 8 decimals.
- **Only two collateral types** (wETH, wBTC) are supported, and they are fixed at deploy time.
- **Liquidation requires DSC approval.** Liquidators must `approve` the engine to spend the DSC they use to cover debt.
- **No stability fee or governance.** The protocol has no fees and no parameter updates after deployment.

---

## Security Considerations

- `nonReentrant` is applied to state-changing functions that interact with external tokens.
- The Checks-Effects-Interactions pattern is followed where possible.
- Health factor is checked after every action that could reduce a user's collateralization.
- Only `DSCEngine` (the owner) can mint or burn DSC.

Before any real-world use, the contracts should undergo a professional security audit.

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).

---

## Author

**Radman**
