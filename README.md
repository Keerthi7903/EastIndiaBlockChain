
# VeriFlow: Decentralized Invoice Financing for MSMEs

**Demo:** [Optional Video Link]
**Hackathon:** East India Blockchain Summit 2.0 (IIT Kharagpur)

---

## **Project Overview**

VeriFlow is a **Web3 platform for MSME invoice financing**. It allows MSMEs to tokenize unpaid invoices as NFTs and get **instant liquidity** from institutional investors through smart contracts. By combining a **Triple-Lock verification system**, automated **escrow settlements**, and a small **insurance pool**, VeriFlow ensures **trustless, secure, and auditable invoice financing** without relying on traditional banks.

**Key Features:**

* **InvoiceNFT:** Represents each invoice as a unique NFT.
* **Triple-Lock Verification:** Ensures invoice authenticity via seller signature, buyer acceptance, and Oracle verification (mocked in the demo).
* **Escrow Waterfall:** Automatically distributes funds to investors, MSMEs, and insurance pool.
* **Insurance Pool:** Covers partial defaults, providing investor safety.
* **Invisible Web3:** MSMEs can use Google/Mobile login without managing crypto wallets.

---

## **Folder Structure**

```
VeriFlow/
├─ contracts/             # Solidity smart contracts
│  ├─ InvoiceNFT.sol
│  ├─ Escrow.sol
│  ├─ InsurancePool.sol
│  └─ RiskEngine.sol
│
├─ scripts/               # Deployment & interaction scripts
│  ├─ deploy.js           # Deploy contracts on testnet
│  ├─ mintInvoice.js      # Mint an invoice NFT
│  ├─ fundInvoice.js      # Fund invoice via Escrow
│  └─ mockPayment.js      # Trigger mock Oracle payment
│
├─ frontend/              # Minimal React/Next.js DApp
│  ├─ pages/
│  │  ├─ index.js         # Landing / Dashboard
│  │  ├─ upload.js        # MSME invoice upload
│  │  └─ investor.js      # Investor dashboard & funding
│  └─ components/         # UI components
│
├─ tests/                 # Smart contract tests
│  └─ InvoiceNFT.test.js
│
├─ README.md
└─ package.json
```

---

## **Setup Instructions**

### **1. Clone the Repo**

```bash
git clone https://github.com/<your-username>/VeriFlow.git
cd VeriFlow
```

### **2. Install Dependencies**

```bash
npm install
```

*(Frontend and Hardhat dependencies included.)*

### **3. Configure Environment Variables**

Create a `.env` file using `.env.example` as a template:

```
PRIVATE_KEY=<your_test_wallet_private_key>
RPC_URL=<testnet_rpc_url>
PINATA_API_KEY=<your_pinata_key>
PINATA_SECRET=<your_pinata_secret>
```

### **4. Deploy Smart Contracts**

```bash
npx hardhat run scripts/deploy.js --network mumbai
```

This will deploy all contracts: `InvoiceNFT`, `Escrow`, `InsurancePool`, and `RiskEngine`.

### **5. Interact with Contracts**

* Mint an invoice: `scripts/mintInvoice.js`
* Investor funds invoice: `scripts/fundInvoice.js`
* Trigger payment settlement (mock Oracle): `scripts/mockPayment.js`

---

## **Tech Stack**

| Layer              | Tech/Tool Used                            |
| ------------------ | ----------------------------------------- |
| Smart Contracts    | Solidity (Hardhat)                        |
| Blockchain Network | Polygon Mumbai (Testnet)                  |
| Frontend DApp      | React / Next.js                           |
| Storage            | IPFS / Pinata                             |
| Oracle Simulation  | Node.js / Hardhat Script                  |
| Wallet Abstraction | Account Abstraction (Google/Mobile Login) |
| Testing            | Mocha / Chai                              |

---

## **How VeriFlow Works (Simplified)**

1. **MSME Uploads Invoice:** The seller uploads an invoice PDF, which is encrypted and stored on IPFS.
2. **InvoiceNFT Minting:** A unique NFT is minted representing this invoice.
3. **Buyer Accepts Invoice:** Buyer digitally approves the invoice.
4. **Oracle Verification:** A mock Oracle confirms invoice delivery / authenticity.
5. **Funding:** Verified invoices can be funded by investors via escrow.
6. **Auto-Settlement:** Once payment is confirmed, funds are distributed automatically:

   * Investors receive principal + ROI
   * MSME gets residual
   * 0.5% fee goes to the insurance pool
7. **Audit Trail:** Full history stored on-chain for transparency.

---

## **Future Enhancements**

* Real Oracle integration for live payment verification.
* Fractional funding for retail investors.
* Mobile-friendly frontend with walletless login.
* Advanced Risk Scoring for dynamic interest rates.

---

## **References & Regulatory Alignment**

* **[RBI TReDS](https://www.rxil.in/treds/)** – Inspired by India’s Trade Receivables Discounting System.
* **Factoring Regulation Act, 2021** – All transactions structured as True Sale of receivables.
* **Chainlink CCIP** – Secure bridging of Fiat and Blockchain payments.



