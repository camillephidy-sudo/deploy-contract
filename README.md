# Faucet Contract - Hardhat Project

A simple Ethereum Faucet contract deployed using Hardhat. This project demonstrates contract deployment, local testing, and interaction with smart contracts.

## Project Overview

The **Faucet** contract allows users to:
- Withdraw up to 0.1 ETH at a time
- Send ETH to the faucet via the receive function
- Anyone can interact with it (no authentication required)

This is a learning project for the Alchemy University Bootcamp.

## Prerequisites

- Node.js (v14 or higher recommended)
- npm (comes with Node.js)
- A wallet with a private key (for Sepolia deployment)

## Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd au-deployContract
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create a `.env` file** with your credentials:
   ```bash
   PRIVATE_KEY=0x[your-64-character-private-key]
   SEPOLIA_URL=https://eth-sepolia.g.alchemy.com/v2/[your-api-key]
   ```

   > **Important:** Never commit your `.env` file to version control!

## Project Structure

```
au-deployContract/
├── contracts/
│   └── Faucet.sol          # Smart contract
├── scripts/
│   ├── deploy.js           # Deployment script
│   └── interact.js         # Local interaction & testing script
├── artifacts/              # Compiled contract artifacts
├── cache/                  # Compiler cache
├── hardhat.config.js       # Hardhat configuration
├── package.json            # Dependencies
├── .env                    # Environment variables (not in repo)
└── README.md               # This file
```

## Usage

### 1. Compile the Contract

```bash
npx hardhat compile
```

This generates the contract ABI and bytecode in the `artifacts/` folder.

### 2. Deploy Locally (Recommended First)

**Option A: Quick deployment**
```bash
npx hardhat run scripts/deploy.js
```

**Option B: Persistent local node**

Terminal 1 - Start the Hardhat node:
```bash
npx hardhat node
```

Terminal 2 - Deploy to the running node:
```bash
npx hardhat run scripts/deploy.js --network localhost
```

### 3. Interact with the Contract Locally

Deploy and interact with the contract in one script:

```bash
npx hardhat run scripts/interact.js
```

This script will:
- Deploy the Faucet contract
- Fund it with 1 ETH
- Withdraw 0.05 ETH from it
- Display balances at each step

### 4. Deploy to Sepolia Testnet

> **Prerequisites:** Your wallet must have at least 0.001 ETH on Ethereum Mainnet to use most Sepolia faucets (anti-bot measure).

1. Get Sepolia ETH from a faucet:
   - https://cloud.google.com/application/web3/faucet/ethereum/sepolia (Google)
   - https://sepoliafaucet.com/

2. Deploy to Sepolia:
   ```bash
   npx hardhat run scripts/deploy.js --network sepolia
   ```

3. Note the contract address from the output

4. Verify on Sepolia Etherscan:
   - Visit https://sepolia.etherscan.io/
   - Paste your contract address to view it on the blockchain

## Contract Details

### Faucet.sol

```solidity
pragma solidity ^0.8.0;

contract Faucet {
  function withdraw(uint _amount) public {
    require(_amount <= 100000000000000000);  // 0.1 ETH max
    payable(msg.sender).transfer(_amount);
  }

  receive() external payable {}
}
```

**Key Functions:**
- `withdraw(uint _amount)`: Withdraw ETH from the faucet (max 0.1 ETH per call)
- `receive()`: Fallback function to receive ETH

## Scripts

### deploy.js
Deploys a fresh Faucet contract and logs the contract address.

```bash
npx hardhat run scripts/deploy.js [--network sepolia|localhost]
```

### interact.js
Full demonstration:
1. Deploys the Faucet
2. Funds it with 1 ETH
3. Withdraws 0.05 ETH
4. Displays balances

```bash
npx hardhat run scripts/interact.js [--network sepolia|localhost]
```

## Common Commands

| Command | Purpose |
|---------|---------|
| `npx hardhat compile` | Compile the contract |
| `npx hardhat node` | Start a persistent local node |
| `npx hardhat run scripts/deploy.js` | Deploy to default network (localhost) |
| `npx hardhat run scripts/deploy.js --network sepolia` | Deploy to Sepolia |
| `npx hardhat run scripts/interact.js` | Run interaction script |
| `npx hardhat accounts` | List available accounts |
| `npx hardhat clean` | Clear cache and artifacts |

## Troubleshooting

### Issue: "Cannot find module '@nomiclabs/hardhat-waffle'"
**Solution:** Reinstall dependencies:
```bash
npm install
```

### Issue: "Private key too short"
**Solution:** Ensure your private key is the full 64 hex characters (without `0x`) or include the `0x` prefix.

### Issue: "Insufficient funds for gas"
**Solution:** Your wallet needs Sepolia ETH. Use the faucet links above to get testnet ETH.

### Issue: "Invalid network 'sepolia'"
**Solution:** Check that your `SEPOLIA_URL` in `.env` is correct and matches the format in `hardhat.config.js`.

## Next Steps

**To enhance the Faucet contract, consider:**
- Adding a mapping to track user withdrawal history
- Implementing a cooldown timer between withdrawals
- Setting withdrawal limits per user per day
- Adding an owner who can withdraw all funds
- Implementing access control with roles

## Resources

- [Hardhat Documentation](https://hardhat.org/)
- [Ethers.js Documentation](https://docs.ethers.org/v5/)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [Alchemy University](https://www.alchemy.com/university)
- [Sepolia Faucets](https://sepoliafaucet.com/)

## License

This project is for educational purposes as part of the Alchemy University Bootcamp.
