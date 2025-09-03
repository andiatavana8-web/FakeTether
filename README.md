# FakeTether
Flash USDT (FUSDT) - Educational TRC-20 Token with Flash Loans

⚠️ **EDUCATIONAL PURPOSE ONLY** - This is a fake Tether implementation for learning blockchain development. Do not use in production or with real funds.

## Overview

This project implements a TRC-20 token on the Tron network that mimics Tether USDT functionality with **flash loan capabilities**. Flash loans enable instant, uncollateralized borrowing that must be repaid within the same transaction.

## Features

### Core TRC-20 Features
- **Standard TRC-20 Functions**: `transfer`, `approve`, `transferFrom`
- **Administrative Controls**: Mint, burn, pause/unpause
- **Owner Management**: Transferable ownership
- **6 Decimal Places**: Matches real USDT precision
- **Initial Supply**: 1 billion tokens

### Flash Loan Features
- **Instant Loans**: Borrow any amount up to available liquidity
- **Zero Collateral**: No upfront collateral required
- **Same Transaction Repayment**: Must repay in same block
- **Configurable Fees**: Default 0.09% flash loan fee
- **Liquidity Management**: Add/remove liquidity for flash loans
- **Usage Analytics**: Track flash loan volume and activity

## Project Structure

```
fake-tether-tron/
├── contracts/
│   ├── FakeTether.sol              # Enhanced token with flash loans
│   ├── FlashLoanReceiverExample.sol # Example receiver contract
│   └── Migrations.sol              # Deployment helper
├── docs/
│   └── FLASH_USDT_TRON_GUIDE.md   # Comprehensive flash loan guide
├── migrations/
│   ├── 1_initial_migration.js
│   └── 2_deploy_contracts.js
├── scripts/
│   ├── deploy-flash-usdt.js        # Flash USDT deployment
│   ├── flash-loan-tron-demo.js     # Flash loan demonstration
│   ├── deploy.js                   # Standard deployment
│   └── interact.js                 # Contract interaction utilities
├── test/
│   └── FakeTether.test.js          # Test suite
├── package.json
├── tronbox.js                      # Tron configuration
└── .env.example                    # Environment variables template
```

## Setup

1. **Install Dependencies**
   ```bash
   npm install
   ```

2. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your private keys
   ```

3. **Get Test TRX**
   - Visit [Tron Shasta Faucet](https://www.trongrid.io/shasta)
   - Get test TRX for deployment fees

## Quick Start

### Deploy Flash USDT
```bash
# Deploy to Shasta testnet
npm run deploy:flash-usdt

# Run flash loan demo
npm run demo:flash-loan-tron
```

### Traditional Deployment
```bash
# Deploy via TronBox (Shasta)
npm run deploy:shasta

# Deploy to mainnet (NOT RECOMMENDED for fake tokens)
npm run deploy:mainnet
```

## Flash Loan Usage

### Basic Flash Loan
```javascript
// Calculate fee first
const amount = 1000000 * 1000000; // 1M FUSDT
const fee = await contract.calculateFlashLoanFee(amount).call();

// Execute flash loan
await contract.flashLoan(
    receiverContractAddress,
    amount,
    encodedParams
).send();
```

### Check Available Liquidity
```javascript
const liquidity = await contract.getFlashLoanLiquidity().call();
console.log(`Available: ${liquidity / 1000000} FUSDT`);
```

## Testing

Run the test suite:
```bash
npm test
```

## Contract Interaction

Use the interaction script to interact with your deployed contract:

```bash
node scripts/interact.js
```

### Manual Interaction Examples

```javascript
const interaction = new FakeTetherInteraction();

// Get token info
await interaction.getTokenInfo();

// Check balance
await interaction.getBalance('TAddress...');

// Transfer tokens
await interaction.transfer('TRecipientAddress...', 1000000); // 1 FUSDT

// Mint tokens (owner only)
await interaction.mint('TAddress...', 1000000);

// Pause contract (owner only)
await interaction.pause();
```

## Security Features

- **Pausable**: Owner can pause all transfers
- **Mintable**: Owner can create new tokens
- **Burnable**: Users can destroy their tokens
- **Ownership Transfer**: Owner role can be transferred

## Important Notes

1. **Educational Only**: This is for learning purposes
2. **Test Networks**: Use Shasta or Nile testnets for experimentation
3. **Private Keys**: Never commit real private keys to version control
4. **Gas Fees**: Ensure you have enough TRX for transaction fees

## Real USDT Contract Reference

- **Tron Mainnet**: `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`
- **Decimals**: 6
- **Features**: Pausable, mintable, blacklistable (not implemented here)

## Disclaimer

This project is for educational purposes only. The creators are not responsible for any misuse of this code. Always follow applicable laws and regulations when dealing with cryptocurrency and blockchain technology.

## License

MIT License - See LICENSE file for details.
