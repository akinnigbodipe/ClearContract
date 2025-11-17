

# ClearContract – Freelancer Payment Protection Protocol**

### **Milestone-Based Escrow • Dispute Resolution • Reputation-Driven Instant Payments**

This smart contract is implementing a fully on-chain escrow system designed for freelancers, gig platforms, and clients. It provides secure payment flows, milestone-based releases, arbitrator-led dispute resolution, tax withholding logic, and a built-in reputation engine that unlocks instant pay features for proven workers.

---

## **✨ Features**

### **🔐 Escrow-Based Job Management**

* Create jobs with multi-milestone structures
* Hold funds in secure escrow until work is approved
* Track released vs. unreleased escrow per job
* Supports multi-currency pricing (via rate mapping)

### **📦 Milestones With Proof of Work**

* Freelancers submit cryptographic proof (`buff 32`)
* Clients approve submitted milestones
* Automatic escrow deduction and reputation updates
* Enforces deadlines & proper workflow states

### **⚖️ On-Chain Dispute Resolution**

* Either party can initiate disputes
* Arbitrators stake to register and earn reputation + rewards
* Arbitrators resolve disputes with rulings:

  * `"plaintiff-wins"`
  * `"defendant-wins"`
  * `"split"`
* Rewards handled in basis points
* Disputes automatically update job state

### **⭐ Reputation Protocol**

* Tracks:

  * Score
  * Completed jobs
  * Disputes won/lost
  * Total volume
  * Last activity timestamp
* Reputation increases automatically from successful milestones
* **High-score freelancers can unlock instant payouts**

### **💸 Instant Payment System**

Freelancers with reputation ≥ `MIN-REPUTATION-FOR-INSTANT-PAYMENT` can bypass client approval and claim early payouts directly from escrow.

### **🧾 Tax Withholding Support**

* Basic withholding tracking per freelancer
* Tracks reporting year and 1099 eligibility
* Withholds 10% on withdrawals (configurable)

### **🛡️ GUARD-POINTS Token**

* Fungible token used to reward arbitrators
* Minted when arbitrators stake to join the protocol

---

## **📂 Contract Architecture Overview**

### **Data Variables**

* Global counters for jobs, disputes, arbitrators
* Total escrow + platform fee tracking
* Configurable arbitration fee percent

### **Maps**

* `jobs` – Core job metadata
* `milestones` – Milestone definitions
* `disputes` – Dispute case data
* `arbitrators` – Arbitrator staking + record
* `reputation` – User performance and scoring
* `escrow-balances` – Funds locked per job
* `tax-withholding` – Per-freelancer tax record
* `currency-rates` – Simple conversion layer

### **Public Functions**

* `create-job` – Initialize job
* `deposit-escrow`
* `submit-milestone-proof`
* `approve-milestone`
* `register-arbitrator`
* `create-dispute`
* `resolve-dispute`
* `withdraw-funds`
* `claim-instant-payment`

### **Read-Only Functions**

Retrieve jobs, milestones, disputes, arbitrator info, reputation, escrow balances, and more.

### **Private Logic**

* Reputation updater
* Tax updater

---

## **🚀 Getting Started**

### **Requirements**

* Clarity compiler / Clarinet environment
* Stacks blockchain or local devnet

### **Steps**

1. Clone repository
2. Open in Clarinet
3. Deploy contract locally
4. Use Clarinet console or scripts to create jobs, deposit escrow, and test workflows

```sh
clarinet integrate
clarinet console
```

---

## **🧪 Recommended Tests**

* Milestone submission/approval
* Unauthorized access rejection
* Dispute creation + arbitration flow
* Reputation score growth
* Instant payment eligibility
* Escrow balance edge cases
* Tax withholding accumulation

---

## **🔮 Future Improvements**

* DAO-based arbitrator selection
* Off-chain proof hosting standardization (IPFS, Web3 storage)
* Dynamic arbitration fee model
* NFT job certificates
* Automated currency oracle integration

---

## **📝 License**

MIT or any permissive license you prefer.

---

