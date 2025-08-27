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
