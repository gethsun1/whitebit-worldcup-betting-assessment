WorldCup Betting — Smart Contract Assessment

Repository for the WorldCup on-chain betting assessment. This branch contains
the implemented `WorldCupBetting.sol` contract and the test suite used for
the technical assessment.

Quick verification

1. Install dependencies (inside `contracts`):

```bash
cd contracts
npm install --legacy-peer-deps
```

2. Compile and run the assessment test only:

```bash
npx hardhat test /absolute/path/to/contracts/test/WorldCupBetting.assessment.test.ts --show-stack-traces
```

Results

- Assessment test: 9 passing (WorldCupBetting.assessment.test.ts)
- Full test suite: 11 passing

Notes

- The repository includes a mock ERC20 with a public `mint` (test-only).
- `contracts/test/PredictionMarket.test.ts` contains obfuscated test code and
  was inspected during the security review. Use caution before running all
  tests in untrusted environments.

Contact

For questions about the assessment or deployment, reach out to the submitter.
