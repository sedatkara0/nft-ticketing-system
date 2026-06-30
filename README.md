# Secure Event Ticketing System (Anti-Scalping dApp)

Bachelor's Thesis Project - Computer Science  
**University:** WSB Merito University, Wrocław  
**Student:** Sedat Kara  

---

## 📌 Project Overview
This project is a decentralized application (dApp) designed to mitigate ticket scalping, bot manipulation, and counterfeit ticket fraud in the event industry. By leveraging public blockchain networks and the **ERC-721 (NFT)** standard, every ticket is uniquely minted with smart contract rules that enforce maximum resale prices (Price Caps) and automate secondary market royalties back to creators.

## 🛠️ Tech Stack & Architecture (Proposed)
- **Smart Contracts:** Solidity, Hardhat, OpenZeppelin
- **Blockchain Network:** Polygon / Base Testnet (EVM Compatible)
- **Backend API:** Python, Flask, Web3.py
- **Database:** AWS DynamoDB / SQLite (Off-chain metadata)
- **Frontend:** HTML5, CSS3, JavaScript (Ethers.js / Viem & Metamask Integration)

---

## 🚀 Current Project Status (Rough Draft)
This repository represents the initial setup and research phase for the Bachelor's Thesis. 

### Completed Milestones:
- [x] Thesis Proposal & Problem Definition.
- [x] Technical Stack Architecture Selection.
- [x] Local Repository Initialization.

### Next Implementation Steps:
- [ ] Set up the Hardhat development environment.
- [ ] Draft the initial `TicketNFT.sol` smart contract structure.
- [ ] Configure the Flask backend directory structure and install `web3.py`.
- [ ] Implement Metamask wallet connection on the frontend draft.

---

## 📂 Repository Structure (Planned)
```text
├── contracts/          # Solidity Smart Contracts (Hardhat)
├── backend/            # Flask Web Server & Web3.py Integration
├── frontend/           # Web Interface & Wallet Connection
├── README.md           # Project Documentation
└── requirements.txt    # Python dependencies