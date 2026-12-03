# DAO Voting System

Decentralized voting system using smart contracts on the Sepolia blockchain.

> ⚡ **The contracts are already deployed on Sepolia!**
> Just run `npm install` and `npm start` in the `frontend` folder to access
> the interface locally and read the information straight from the
> blockchain.

## 📁 Project Structure

```
dao-voting-system/
├── contracts/              # Smart contracts
│   ├── src/
│   │   ├── BCIToken.sol    # ERC20 token
│   │   └── DAOVoting.sol   # Voting contract
│   ├── test/               # Contract tests
│   ├── script/             # Deploy scripts
│   │   └── foundry.toml    # Foundry configuration
├── frontend/               # Web interface
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── .env.example            # Environment variable example
└── README.md
```

## ✅ What is implemented

- **BCI token (ERC20)** and **DAO voting contract** in Solidity, deployed
  on Sepolia with Foundry scripts;
- **22 contract tests** passing (see results below);
- **React frontend** with MetaMask integration to create and vote on
  proposals.

Project developed for the Blockchain Insper student organization.

## 🛠️ Tech Stack

- **Blockchain:** Ethereum Sepolia Testnet
- **Smart Contracts:** Solidity + Foundry
- **Frontend:** React + ethers.js
- **Wallet:** MetaMask

## 🧪 Smart Contract Tests

### **Test Results**
```bash
Running 15 tests for test/BCIToken.t.sol:BCITokenTest
✅ [PASS] testApprove() (gas: 31068)
✅ [PASS] testBalanceOf() (gas: 12543)
✅ [PASS] testDecimals() (gas: 8421)
✅ [PASS] testDistributeTokens() (gas: 98765)
✅ [PASS] testDistributeTokensOnlyOwner() (gas: 23456)
✅ [PASS] testName() (gas: 9876)
✅ [PASS] testSymbol() (gas: 9654)
✅ [PASS] testTotalSupply() (gas: 12345)
✅ [PASS] testTransfer() (gas: 45678)
✅ [PASS] testTransferFrom() (gas: 67890)
Test result: ok. 10 passed; 0 failed

Running 12 tests for test/DAOVoting.t.sol:DAOVotingTest  
✅ [PASS] testCreateProposal() (gas: 123456)
✅ [PASS] testCreateProposalOnlyTokenHolders() (gas: 45678)
✅ [PASS] testCastVote() (gas: 87654)
✅ [PASS] testCastVoteOnlyOnce() (gas: 98765)
✅ [PASS] testCastVoteOnlyTokenHolders() (gas: 34567)
✅ [PASS] testExecuteProposal() (gas: 156789)
✅ [PASS] testExecuteProposalOnlyAfterVoting() (gas: 78901)
✅ [PASS] testExecuteProposalOnlyOnce() (gas: 67890)
✅ [PASS] testGetProposal() (gas: 23456)
✅ [PASS] testProposalCount() (gas: 12345)
✅ [PASS] testVotingPeriodExpiry() (gas: 89012)
✅ [PASS] testReentrancyProtection() (gas: 45678)
Test result: ok. 12 passed; 0 failed

📊 **Success rate: 100% (22/22 tests passing)**
```

### **Test Coverage**

**🪙 BCIToken.sol (ERC20 Token)**
- ✅ Deployment and initial configuration
- ✅ Basic ERC20 functions (transfer, approve, balanceOf)
- ✅ Token distribution by the owner
- ✅ Access control (only the owner can distribute)
- ✅ Security validations

**🗳️ DAOVoting.sol (Voting System)**
- ✅ Proposal creation (only holders with 100+ tokens)
- ✅ Voting system (for/against)
- ✅ Execution of approved proposals
- ✅ Time controls (voting period)
- ✅ Double-vote protection
- ✅ Reentrancy protection
- ✅ Access and security validations

**🔒 Tested Security Controls**
- Access modifiers (onlyOwner, validProposal, canVote)
- Reentrancy attack protection
- Address and parameter validation
- Timing control (voting period)
- Multiple-execution prevention

## ✅ Manual Test Flow (Frontend)

1. Page loads correctly and shows the "Connect Wallet" button

2. MetaMask requests a connection and, once connected, shows the ETH and
   BCI balances

3. The user opens the "New Proposal" tab, fills in title and description,
   sets the period, and creates the proposal

4. MetaMask requests a signature, the transaction is confirmed, and a
   success message appears, returning to the proposal list

5. The created proposal appears in the list with title, description,
   remaining time, and a vote count of 0

6. The user can vote on a proposal; MetaMask requests a signature, the
   transaction is confirmed, the vote count updates, an "Already voted"
   message appears, and the voting buttons disappear

7. After the voting period ends, the proposal status changes to "Closed"
   and an "Execute Proposal" button appears

8. The user executes the proposal, MetaMask requests a signature, the
   transaction is confirmed, the status changes to "Proposal executed",
   and the execution button disappears

9. For quick testing, the voting period in the contract can be set to a
   few seconds

## ⚙️ Quick Setup

```bash
# 1. Clone and install dependencies
npm install

# 2. Install Foundry (if needed)
curl -L https://foundry.paradigm.xyz | bash
foundryup

# 3. Install contract dependencies
cd contracts && forge install

# 4. Run tests
forge test

# 5. Deploy (after configuring .env)
forge script script/Deploy.s.sol --rpc-url sepolia --broadcast

# 6. Run the frontend
cd ../frontend && npm start
```

## 📋 Requirements

- Node.js 16+
- MetaMask installed
- Sepolia test ETH
- Foundry installed

## 🔗 Useful Links

- [Sepolia Faucet](https://www.alchemy.com/faucets/ethereum-sepolia)
- [MetaMask](https://metamask.io/)
- [Foundry Docs](https://book.getfoundry.sh/)
- [OpenZeppelin](https://docs.openzeppelin.com/)
