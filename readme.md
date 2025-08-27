
### **Deliverable 1: Formal Model of the Tokenized Requirements Market**

**(File: `/design/formal_model.md`)**

#### **1. Introduction**
This document provides the formal definitions for the core economic primitives within the Tokenized Requirements Market (TRM). It specifies how the abstract Non-Functional Requirements (NFRs) of Accuracy, Fairness, and Sustainability are translated into quantifiable, tokenized assets. It also defines the utility functions that will govern the behavior of the economically rational agents in our simulation.

#### **2. KPI Formalization Table**
This table defines the Key Performance Indicators (KPIs) that the `NFR Audit Function` will use to measure contributions and mint new tokens.

| NFR            | Token | KPI Name                    | Mathematical Definition                                                                                              | Rationale / Notes                                                                                                                                                                                           |
| :------------- | :---- | :-------------------------- | :------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Accuracy**       | AC-T  | Global Model Improvement      | `ΔAcc = Acc_global(t) - Acc_global(t-1)`                                                                                 | Measures the marginal contribution to global model accuracy. This incentivizes updates that genuinely improve the collective model, not just those from clients with already high-performing local models.      |
| **Fairness**       | FA-T  | Performance Variance Reduction | `1 / Var(Acc_client_1, ..., Acc_client_n)`                                                                             | Adopts a *performance fairness* metric. This approach is privacy-preserving as it doesn't require sensitive demographic data. It rewards clients whose updates help the model perform more uniformly for everyone. |
| **Sustainability** | SU-T  | Carbon Efficiency             | `1 / CarbonIntensity_avg (gCO2eq/kWh)`                                                                                 | Directly based on your literature review of Green AI. This metric rewards clients for training when their local power grid has low carbon intensity. It creates a real-time, market-based incentive for green computing. |

#### **3. Agent Utility Functions**
These functions define the optimization goals for our primary economic agents.

##### **3.1. Client Agent Utility Function**
The Client Agent is a profit-maximizer. It will choose to participate in a training round if its expected revenue from selling NFR tokens exceeds its local operational cost.

*   **Formula:**
    `Maximize: Profit = Revenue - Cost`

*   **Where:**
    *   `Revenue = (P_AC * Q_AC) + (P_FA * Q_FA) + (P_SU * Q_SU)`
        *   `P_x` = The current market price of token `x` on the DEX.
        *   `Q_x` = The quantity of token `x` the client *expects* to be minted for its contribution.
    *   `Cost = Cost_compute = (Energy_kWh * PUE) * Price_electricity`
        *   `Energy_kWh` = The electricity consumed during local training.
        *   `PUE` (Power Usage Effectiveness) = A factor representing the efficiency of the client's hardware (based on your research). A higher PUE means higher costs.
        *   `Price_electricity` = The local cost of electricity for the client.

##### **3.2. Sponsor Agent Utility Function**
The Sponsor Agent represents the project's goals. It aims to acquire a portfolio of NFRs (represented by the tokens) for the final model at the lowest possible cost.

*   **Formula:**
    `Minimize: Cost_total = Σ(P_AC*T_AC + P_FA*T_FA + P_SU*T_SU)`

*   **Where:**
    *   `P_x` = The price the Sponsor pays for token `x`.
    *   `T_x` = The total target quantity of token `x` the Sponsor needs to acquire for the project to be considered "complete."

---
### **Deliverable 2: Mechanism Design and Architecture**

**(File: `/design/mechanism_design.md`)**

#### **1. Introduction**
This document specifies the architecture and operational flow of the Tokenized Requirements Market. It details the interaction between the agents and the core smart contracts that govern the system's economic activity.

#### **2. Core Components**
*   **Client Agents (~10,000):** Economically rational participants who own data and computational resources. They decide whether to participate in training to earn NFR tokens.
*   **Orchestrator Agent (1):** A decentralized, autonomous agent responsible for facilitating the FL process (aggregating models) and running the `NFR Audit Function` to mint and distribute tokens. It is a neutral facilitator, not a central controller.
*   **Sponsor Agent (1):** The economic driver of the system. It expresses the project's goals by placing buy orders for NFR tokens on the DEX.
*   **DEX Smart Contract (1):** An on-chain Automated Market Maker (AMM) where NFR tokens can be freely traded. This contract is the source of the price signals.

#### **3. Mechanism Flow (Single Round)**
This sequence diagram illustrates the interactions during one operational round of the TRM.

```mermaid
sequenceDiagram
    participant Sponsor
    participant DEX
    participant Client
    participant Orchestrator

    Sponsor->>DEX: Place standing buy orders for NFR token baskets
    Orchestrator->>Client: Announce new training round
    Client->>DEX: Observe current NFR token prices (AC-T, FA-T, SU-T)
    Client->>Client: Calculate potential profit (Utility Function)
    alt If Profit > 0
        Client->>Orchestrator: Participate and submit model update
    end
    
    Orchestrator->>Orchestrator: Aggregate model updates
    Orchestrator->>Orchestrator: Run NFR Audit Function (measure contributions)
    Orchestrator->>Client: Mint and distribute NFR tokens as rewards

    Client->>DEX: Sell earned tokens to Sponsor's buy orders
    DEX->>Client: Send payment
    DEX->>DEX: Update token prices based on trade
```

#### **4. Detailed Logic**

*   **Price Discovery via AMM:**
    The DEX will be implemented as a **Constant Product Automated Market Maker (AMM)**, similar to Uniswap V2. For each NFR token, there will be a liquidity pool (e.g., SU-T/USD). The price is determined by the ratio of assets in the pool, following the `x * y = k` formula. When the Sponsor places buy orders, it adds demand, and when Clients sell their earned tokens, they add supply. This decentralized mechanism allows the marginal value of each NFR to be discovered continuously and autonomously without a central price-setter.

*   **The `NFR Audit Function`:**
    This is the core smart contract logic run by the Orchestrator. It acts as the system's "trusted oracle."
    *   **Inputs:** Aggregated model update, individual client contributions, real-time carbon intensity data for each client's location.
    *   **Process:** For each participating client, it executes the mathematical formulas defined in the `formal_model.md` to calculate the exact quantity of AC-T, FA-T, and SU-T to be awarded.
    *   **Outputs:** Triggers the minting function of the NFR token contracts to issue new tokens directly to the clients' wallets.

---

This completes the theoretical design. We now have a robust, well-defined, and theoretically sound model to take into the next phase. My next step will be to begin architecting the agent-based simulation based on these specifications.
