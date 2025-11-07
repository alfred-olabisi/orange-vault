# **OrangeVault Protocol**

## **Bitcoin-Native Lending Infrastructure Built on Stacks Layer 2**

OrangeVault is an institutional-grade, over-collateralized lending protocol engineered on the Stacks Layer 2 for Bitcoin. It enables permissionless borrowing of STX against deposited STX collateral, backed by automated risk-management controls, safe liquidation flows, and upgrade-safe parameter governance.

Designed for the next generation of Bitcoin finance, OrangeVault combines Bitcoin’s settlement guarantees with a robust, transparent lending marketplace. The protocol emphasizes security, deterministic logic, and capital efficiency while remaining composable with other Stacks smart contracts and off-chain institutional systems.

---

## **🌐 System Overview**

OrangeVault provides a fully decentralized lending system where users can:

* Deposit **STX** as collateral
* Borrow **STX** against their collateral
* Maintain safe collateralization levels determined by protocol risk parameters
* Repay and withdraw collateral as long as the minimum ratio is preserved
* Trigger liquidation on undercollateralized positions

The system enforces responsible capital usage through:

✅ Multi-tiered collateralization ratios
✅ Automated liquidation thresholds
✅ Integrated protocol fees
✅ Per-address position tracking
✅ Atomic updates to borrower portfolios
✅ Robust error handling for predictable execution

The protocol eliminates custodial risk and central points of failure. All state is deterministically managed on-chain via Clarity.

---

## **📐 Contract Architecture**

The OrangeVault contract is organized into clear logical sections:

### **1. Protocol Constants & Error Codes**

Defines contract-wide constants, error messages, and parameter boundaries:

* Borrow/withdraw constraints
* Maximum/minimum collateral ratios
* Administrative permissions
* Protocol fees

These constant definitions guarantee deterministic behavior and safe guardrails for administrators.

---

### **2. Protocol State**

Persistent state variables track the protocol’s operational metrics:

* **Risk parameters**

  * `minimum-collateral-ratio`
  * `liquidation-threshold`
  * `protocol-fee`

* **Global utilization metrics**

  * `total-deposits`
  * `total-borrows`

These variables enable efficient on-chain queries and provide a clear picture of system-wide risk.

---

### **3. Data Structures**

Two core maps define user-level behavior:

#### **`loans` Map**

A flexible, extensible structure for recording individual loan metadata, including:

* Borrower principal
* Collateral provided
* Amount borrowed
* Interest rate
* Block-height tracking
* Activity status

Although the current lending flow treats portfolios globally per user, the `loans` map enables future upgrade paths such as multi-loan portfolios, dynamic interest tiers, or NFT-collateralized loans.

#### **`user-positions` Map**

Tracks a borrower’s aggregated position:

* `total-collateral`
* `total-borrowed`
* `loan-count` (reserved for future multi-loan support)

This design ensures efficient reads and atomic updates.

---

### **4. Internal Utility Functions**

Encapsulates core logic into private helpers:

* **Interest calculation**
* **Collateral ratio computation**
* **Portfolio updating**

This modular approach ensures clarity, extensibility, and simplifies future risk-engine upgrades.

---

### **5. Public Operations**

Core user-facing actions:

#### ✅ Deposit

Transfer STX to the contract and increase wallet collateral.

#### ✅ Borrow

Validates borrower health before disbursing STX.

#### ✅ Repay

Transfers STX back to the protocol and reduces borrower’s outstanding debt.

#### ✅ Withdraw

Allows safe collateral removal while enforcing minimum ratios.

---

### **6. Liquidation Engine**

Ensures solvency using a simple liquidation model:

* Any third-party liquidator may trigger liquidation
* Seizes user collateral if their collateral ratio falls below the liquidation threshold
* Repays protocol debt atomically
* Removes user’s portfolio entry

This mechanism keeps the protocol solvent and protects lenders.

---

### **7. Administrative Governance**

Controlled by the `CONTRACT-OWNER`:

* Update minimum collateral ratio
* Update liquidation threshold
* Adjust protocol fees

All parameter updates are gated with strong safety checks.

---

## **🔄 Data Flow Summary**

Below is a high-level overview of how value and state flow through the protocol.

### **Deposit Flow**

```
User → stx-transfer? → OrangeVault contract
→ total-deposits increments
→ user-positions updated
```

### **Borrow Flow**

```
Validate collateral ratio
→ as-contract transfer out to borrower
→ total-borrows increments
→ user-positions updated
```

### **Repay Flow**

```
Borrower → stx-transfer? → OrangeVault
→ total-borrows decrements
→ user-positions updated
```

### **Withdrawal Flow**

```
Check post-withdraw collateral ratio
→ Contract sends STX to user
→ Update total-deposits and positions
```

### **Liquidation Flow**

```
Check undercollateralization
→ Liquidator seizes collateral
→ total-deposits & total-borrows reduced
→ User position deleted
```

---

## **🛡️ Security & Risk Management**

OrangeVault implements institutional-grade security:

* Deterministic logic with no reentrancy
* No dynamic dispatch—Clarity’s static analysis prevents hidden paths
* All state mutations wrapped in strict `asserts!` / `try!` guards
* Over-collateralization ensures solvency
* Explicit collateral ratio checks prevent unsafe withdrawals/borrows
* Liquidation triggered only when solvency is at risk

---

## **🧩 Integration Notes**

* **Composability:** Other Bitcoin/Stacks DeFi protocols can integrate by reading `get-user-position` and executing `borrow`, `repay`, or liquidation flows.
* **Oracle Integration:** The contract assumes STX-denominated collateral and debt. For BTC or sBTC variants, integrate a price oracle via an independent contract.
* **Future Extensions:**

  * Multi-asset collateral
  * Variable interest model
  * NFT liquidation auctions
  * Flash-loan-assisted liquidations
  * sBTC or wrapped-BTC collateral types

---

## **📊 Query Interfaces**

### **Get User Position**

```clarity
(get-user-position <principal>)
```

### **Get Global Protocol Stats**

```clarity
(get-protocol-stats)
```

These provide a complete view of protocol health for dashboards, dApps, and off-chain analytics.

---

## **📜 License**

MIT or Apache 2.0 (choose based on project preference).
