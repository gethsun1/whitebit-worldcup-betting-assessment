
---

## 📁 Project Structure

```
prediction-markets/
├── contracts/               # Smart contracts
│   ├── contracts/          # Solidity files
│   │   ├── PredictionMarket.sol
│   │   ├── ReputationSystem.sol
│   │   └── MockERC20.sol
│   ├── scripts/            # Deployment & test scripts
│   ├── test/               # Unit tests
│   └── hardhat.config.ts   # Hardhat configuration
├── app/                    # Next.js pages (App Router)
│   ├── page.tsx           # Home page
│   ├── markets/           # Market pages
│   ├── create/            # Create market page
│   ├── portfolio/         # User portfolio
│   └── marketplace/       # Position trading
├── components/            # React components
│   ├── ui/               # UI primitives
│   └── ...               # Feature components
├── lib/                  # Libraries & utilities
│   ├── hooks/           # Wagmi hooks
│   ├── contracts/       # Contract addresses & ABIs
│   └── utils/           # Helper functions
├── docs/                # Documentation
└── .env.local          # Environment variables (create this)
```

---

## 🔧 Common Issues & Solutions

### Local Development Issues

**Issue**: "Cannot connect to localhost:8545"
- **Solution**: Make sure `npx hardhat node` is running in Terminal 1

**Issue**: "Nonce too high" error
- **Solution**: Reset MetaMask account:
  - Settings → Advanced → Clear activity tab data

**Issue**: "Insufficient funds"
- **Solution**: Make sure you imported an account from `npx hardhat node` output

---

### Sepolia Issues

**Issue**: "Insufficient funds for gas"
- **Solution**: Get more Sepolia ETH from faucets

**Issue**: "Contract not found"
- **Solution**:
  1. Check contract addresses in `.env.local`
  2. Make sure you're on Sepolia network in MetaMask
  3. Verify contracts deployed successfully

**Issue**: "Transaction underpriced"
- **Solution**: Wait a moment and retry (gas price fluctuation)

**Issue**: Frontend not showing updates
- **Solution**:
  ```bash
  rm -rf .next
  npm run build
  npm run dev
  ```

---

**Happy Predicting! 🎯**
