# 🔐 PrivateFund

### Privacy-Preserving Crowdfunding on Midnight Network

> **“Proved without revealing your input.”**

PrivateFund is a privacy-preserving crowdfunding dApp built on the **Midnight Network** for the **INTO the Midnight — SPPU Rise In Bootcamp**.

The platform allows users to contribute to crowdfunding campaigns while keeping their **individual contribution amounts private**. Using Midnight's zero-knowledge architecture, contributors can prove that their contribution satisfies campaign rules without publicly revealing the amount they contributed.

Only the campaign's **funding goal, aggregate amount raised, and funding status** are publicly visible.

---

## 🎯 Problem Statement

Traditional crowdfunding platforms often expose individual contribution amounts publicly.

This can create privacy concerns because:

- Donors may not want their financial contributions publicly visible.
- Contribution amounts can reveal sensitive financial information.
- Public donation histories can be scraped and used for profiling.
- Users lose control over the privacy of their financial activity.

## 💡 Solution

PrivateFund uses **Midnight Network's privacy-preserving smart contract architecture** to separate private contributor information from public campaign information.

The platform:

- Keeps individual contribution amounts private.
- Uses zero-knowledge proofs to verify contribution rules.
- Publishes only the aggregate campaign total.
- Tracks whether the campaign has reached its funding goal.
- Allows anyone to verify the public campaign state.

---

# 🛡️ Core Privacy Principle

## Proved Without Revealing Your Input

The contributor's exact contribution amount is treated as **private witness data**.

```text
Private Input
    │
    │ contribution.amount = 500
    ▼
┌──────────────────────────┐
│      ZK Circuit          │
│                          │
│ amount > 0               │
│ amount <= remaining goal │
│ newTotal = total + amount│
└────────────┬─────────────┘
             │
             │ Proof
             ▼
┌──────────────────────────┐
│      Public Blockchain   │
│                          │
│ Goal:         1,000,000  │
│ Total Raised:       500  │
│ Status:          Active  │
└──────────────────────────┘
```

The blockchain can verify that the contribution is valid without needing to expose the contributor's private input.

---

# 🔒 Public vs Private Data

| Public On-Chain Data | Private Witness Data |
|---|---|
| Campaign goal | Individual contribution amount |
| Aggregate `totalRaised` | Contributor's exact amount |
| Campaign state | Private contribution input |
| Active / Funded status | — |

Observers can see the campaign goal, aggregate amount raised, and campaign status, while the individual contribution amount remains private.

---

# ✨ Key Features

### 🔐 Private Contributions
Individual contribution amounts are handled as private witness data instead of being publicly stored.

### 🧮 Zero-Knowledge Verification
The contribution circuit verifies that the contribution is positive and does not exceed the remaining funding goal without requiring the individual amount to become public.

### 📊 Public Campaign Tracker
Anyone can view:

- Funding goal
- Total raised
- Remaining amount
- Progress
- Campaign status

### 🚦 Campaign Lifecycle

```text
ACTIVE
  │
  │ Goal reached
  ▼
FUNDED
```

### 👛 Midnight Wallet Integration
The frontend supports connection through a compatible Midnight wallet such as Lace using the Midnight DApp Connector.

### 🌐 Preview Network Support
The application is designed to interact with the Midnight Preview network.

### 🐳 Local Development
A Docker Compose development environment is included for local infrastructure.

### 🛡️ Privacy-First UI
Sensitive actions communicate the privacy principle:

> **Proved without revealing your input**

---

# 🏗️ Architecture

```text
                         ┌──────────────────┐
                         │     Frontend     │
                         │ React + Vite     │
                         └────────┬─────────┘
                                  │
                                  ▼
                         ┌──────────────────┐
                         │  Midnight Wallet │
                         │  Lace / DApp     │
                         │    Connector     │
                         └────────┬─────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
          ┌──────────────────┐        ┌──────────────────┐
          │   Proof Server   │        │ Midnight Node    │
          │    ZK Proofs     │        │   Blockchain     │
          └──────────────────┘        └────────┬─────────┘
                                               │
                                               ▼
                                      ┌──────────────────┐
                                      │ PrivateFund      │
                                      │ Compact Contract │
                                      └────────┬─────────┘
                                               │
                                               ▼
                                      ┌──────────────────┐
                                      │     Indexer      │
                                      │     GraphQL      │
                                      └──────────────────┘
```

---

# ⚙️ Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Blockchain | Midnight Network | — |
| Smart Contract | Compact | ≥ 0.23 |
| Runtime | Midnight.js | 4.1.1 |
| Wallet SDK | Midnight Wallet SDK | 1.2.0 |
| Frontend | React | 18.2.0 |
| Build Tool | Vite | 5.0.8 |
| Language | TypeScript | 5.2.2 |
| Proof System | Midnight Proof Server | 8.1.0 |
| Indexer | Indexer Standalone | 4.3.3 |
| Local Node | Midnight Node | 1.0.0 |
| Testing | Vitest | 4.1.10 |
| Containerization | Docker Compose | v2 |

---

# 📁 Project Structure

```text
PrivateFund/
│
├── contracts/
│   ├── private_fund.compact
│   ├── hello-world.compact
│   └── managed/
│       └── private_fund/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── WalletConnect.tsx
│   │   │   ├── CampaignView.tsx
│   │   │   └── ContributeForm.tsx
│   │   ├── hooks/
│   │   │   └── useMidnight.ts
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── public/
│   │   └── contracts/
│   ├── package.json
│   ├── vite.config.ts
│   └── .env.example
│
├── src/
│   ├── network.ts
│   ├── wallet.ts
│   ├── wallet-state.ts
│   ├── setup.ts
│   ├── deploy.ts
│   ├── cli.ts
│   └── check-balance.ts
│
├── tests/
│   └── private_fund.test.ts
│
├── scripts/
│   └── e2e-check.ts
│
├── docker-compose.yml
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── README.md
```

---

# 📜 Smart Contract

The main contract is:

```text
contracts/private_fund.compact
```

It maintains three pieces of public campaign state:

```text
goal
totalRaised
campaignState
```

The contributor's amount is supplied as private witness data.

## Contract State

| State | Purpose |
|---|---|
| `goal` | Campaign funding target |
| `totalRaised` | Public aggregate amount |
| `campaignState` | `Active` or `Funded` |

## Main Circuits

### `contribute()`

Validates the private contribution and updates the public aggregate.

The circuit checks:

```text
campaignState == Active
contribution.amount > 0
totalRaised + contribution.amount <= goal
```

Only the resulting aggregate value is made public.

### `finalize()`

Marks the campaign as funded once:

```text
totalRaised >= goal
```

The resulting campaign state becomes:

```text
Funded
```

---

# 🔄 Application Flow

```text
1. User opens PrivateFund
        │
        ▼
2. Connect Midnight Wallet
        │
        ▼
3. Validate Preview Network
        │
        ▼
4. Read campaign state through Indexer
        │
        ▼
5. User enters private contribution
        │
        ▼
6. ZK proof is generated
        │
        ▼
7. Wallet signs transaction
        │
        ▼
8. Transaction submitted to Midnight Network
        │
        ▼
9. Smart contract verifies contribution constraints
        │
        ▼
10. Aggregate total is updated
        │
        ▼
11. Indexer updates campaign state
        │
        ▼
12. Frontend displays new status
```

---

# 🧪 Demo Proof Flow

The current frontend includes a **proof-generation simulation** for demonstration purposes.

In a production deployment, the flow would involve:

```text
Private Witness
      │
      ▼
ZK Configuration
      │
      ▼
Midnight Proof Server
      │
      ▼
Generated ZK Proof
      │
      ▼
Wallet Transaction
      │
      ▼
Midnight Network
```

The demo UI simulates the proof-generation step while maintaining the privacy-focused user experience.

---

# 💻 Prerequisites

| Requirement | Minimum |
|---|---|
| Node.js | 22.x |
| npm | 9.x |
| Docker | 20.x |
| Docker Compose | v2 |
| Compact Compiler | 0.5.x |
| Git | 2.x |

### Recommended Environment

**Linux / WSL2** is recommended for development.

For Windows users, use WSL2 and run development commands inside the WSL environment. Avoid mixing Windows and WSL tooling.

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/siddharththorat933-debug/PrivateFund.git
cd PrivateFund
```

## 2. Install Root Dependencies

```bash
npm install
```

## 3. Install Frontend Dependencies

```bash
cd frontend
npm install
cd ..
```

## 4. Verify Compact Compiler

```bash
compact --version
```

Expected:

```text
compact 0.5.x
```

---

# ⚙️ Environment Variables

## Root `.env`

Create a `.env` file in the project root if required:

```env
MIDNIGHT_WALLET_MNEMONIC=
MIDNIGHT_WALLET_SEED=
MIDNIGHT_PROOF_SERVER_URL=http://127.0.0.1:6300
PRIVATEFUND_GOAL=1000000
PRIVATE_STATE_PASSWORD=
```

| Variable | Purpose |
|---|---|
| `MIDNIGHT_WALLET_MNEMONIC` | Optional wallet recovery phrase |
| `MIDNIGHT_WALLET_SEED` | Optional wallet seed |
| `MIDNIGHT_PROOF_SERVER_URL` | Proof server endpoint |
| `PRIVATEFUND_GOAL` | Campaign funding goal |
| `PRIVATE_STATE_PASSWORD` | Encryption password for private state |

> ⚠️ **Never commit wallet mnemonics, private keys, seeds, or passwords to GitHub.**

## Frontend `.env`

Create:

```text
frontend/.env
```

Example:

```env
VITE_NETWORK=preview
VITE_CONTRACT_ADDRESS=
```

After deploying the contract, configure the deployed contract address here.

---

# 🐳 Local Development

The repository includes:

```text
docker-compose.yml
```

for the local development infrastructure.

The local architecture can include:

```text
Midnight Node
      │
      ├── Indexer
      │
      └── Proof Server
```

Start the development infrastructure using the project's Docker Compose configuration.

---

# 🧪 Testing

The project uses **Vitest**.

Run:

```bash
npm test
```

Integration tests are located at:

```text
tests/private_fund.test.ts
```

The project also contains an E2E smoke test:

```text
scripts/e2e-check.ts
```

---

# 🌐 Frontend

The frontend is built using:

- React
- TypeScript
- Vite
- Midnight SDK
- Midnight wallet integration

### `WalletConnect.tsx`

Handles:

- Wallet discovery
- Wallet connection
- Network validation
- Connection errors
- User rejection
- Missing wallet states

### `CampaignView.tsx`

Displays:

- Campaign goal
- Total raised
- Remaining amount
- Progress
- Funding status

### `ContributeForm.tsx`

Handles:

- Private contribution input
- Privacy messaging
- Proof-generation flow
- Contribution submission

### `useMidnight.ts`

Handles wallet discovery and Midnight network interaction.

---

# 🔍 Privacy Design

PrivateFund follows a simple rule:

> **Private inputs should remain private.**

The application is designed so that individual contribution amounts are not intentionally exposed through:

- Public ledger state
- Frontend URLs
- Local storage
- Console logging
- Public events
- UI state intended for public display

The public campaign state contains only the information necessary for the crowdfunding campaign:

```text
goal
totalRaised
campaignState
```

---

# 📌 Privacy Disclosure Model

The project deliberately minimizes the use of `disclose()`.

| Location | Value | Reason |
|---|---|---|
| Constructor | `initialGoal` | Campaign goal is public |
| `contribute()` | `newTotal` | Aggregate must be publicly trackable |
| `finalize()` | `CampaignState.Funded` | Final campaign status is public |

### Never Intentionally Disclosed

```text
Individual contribution amount
```

---

# 🎓 Bootcamp Context

**Project:** PrivateFund

**Program:** INTO the Midnight — SPPU

**Platform:** Rise In

**Blockchain:** Midnight Network

PrivateFund demonstrates how privacy-preserving smart contracts and zero-knowledge proofs can be applied to a practical crowdfunding use case.

---

# 📈 Future Improvements

Potential future enhancements include:

- Full production ZK proof generation
- Complete Preview Network deployment
- Multiple campaign support
- Campaign creation by users
- Campaign expiration
- Privacy-preserving contributor receipts
- Improved wallet transaction handling
- Production-grade indexer subscriptions
- Advanced campaign analytics without compromising privacy
- Formal privacy and security testing

---

# ⚠️ Security Notes

This repository is intended as a **bootcamp / educational project**.

Do not use real funds or sensitive wallet credentials unless the implementation has been independently audited.

Never commit:

```text
.env
wallet mnemonics
private keys
wallet seeds
private state passwords
```

Use environment variables and secure secret management instead.

---

# 📄 License

This project is provided for educational and demonstration purposes as part of the **INTO the Midnight — SPPU Rise In Bootcamp**.

---

# 👨‍💻 Author

**Siddharth Thorat**

### PrivateFund

> **Privacy-preserving crowdfunding powered by Midnight Network.**

**Proved without revealing your input. 🔐**
