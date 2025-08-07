# Voting DApp (Hardhat)

A simple DAO-style voting smart contract built using Solidity and deployed with Hardhat. This project allows users to vote for proposals, simulating basic DAO governance logic.

## 🧠 Features

- Proposal-based voting system
- `struct`, `mapping`, and dynamic array usage
- Deployed using Hardhat and Ethers.js
- Interacted via Hardhat console

## 🛠 Tech Stack

- Solidity ^0.8.18
- Hardhat
- Ethers.js
- Node.js

## 📦 How to Run

1. Clone the repo:
   ```bash
   git clone https://github.com/DavidNg-DAO/voting-dapp-hardhat.git
   cd voting-dapp-hardhat
npm install
npx hardhat compile
npx hardhat run scripts/deployVoting.js
npx hardhat console
const Voting = await ethers.getContractFactory("Voting");
const voting = await Voting.attach("YOUR_DEPLOYED_ADDRESS");

// View proposals
const p0 = await voting.proposals(0);
console.log(p0.name, p0.voteCount.toString());

// Vote for a proposal
await voting.vote(0);
Example Console Commands

const Voting = await ethers.getContractFactory("Voting");
const voting = await Voting.attach("YOUR_DEPLOYED_ADDRESS");

// View proposals
const p0 = await voting.proposals(0);
console.log(p0.name, p0.voteCount.toString());

// Vote for a proposal
await voting.vote(0);

Project Status
✔️ Part of my Solidity job-ready portfolio
🚀 More projects coming soon (Lottery, NFT, DAO, etc.)

