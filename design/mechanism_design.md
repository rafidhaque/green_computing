\### \*\*Deliverable 2: Mechanism Design and Architecture\*\*



\*\*(File: `/design/mechanism\_design.md`)\*\*



\#### \*\*1. Introduction\*\*

This document specifies the architecture and operational flow of the Tokenized Requirements Market. It details the interaction between the agents and the core smart contracts that govern the system's economic activity.



\#### \*\*2. Core Components\*\*

\*   \*\*Client Agents (~10,000):\*\* Economically rational participants who own data and computational resources. They decide whether to participate in training to earn NFR tokens.

\*   \*\*Orchestrator Agent (1):\*\* A decentralized, autonomous agent responsible for facilitating the FL process (aggregating models) and running the `NFR Audit Function` to mint and distribute tokens. It is a neutral facilitator, not a central controller.

\*   \*\*Sponsor Agent (1):\*\* The economic driver of the system. It expresses the project's goals by placing buy orders for NFR tokens on the DEX.

\*   \*\*DEX Smart Contract (1):\*\* An on-chain Automated Market Maker (AMM) where NFR tokens can be freely traded. This contract is the source of the price signals.



\#### \*\*3. Mechanism Flow (Single Round)\*\*

This sequence diagram illustrates the interactions during one operational round of the TRM.



```mermaid

sequenceDiagram

&nbsp;   participant Sponsor

&nbsp;   participant DEX

&nbsp;   participant Client

&nbsp;   participant Orchestrator



&nbsp;   Sponsor->>DEX: Place standing buy orders for NFR token baskets

&nbsp;   Orchestrator->>Client: Announce new training round

&nbsp;   Client->>DEX: Observe current NFR token prices (AC-T, FA-T, SU-T)

&nbsp;   Client->>Client: Calculate potential profit (Utility Function)

&nbsp;   alt If Profit > 0

&nbsp;       Client->>Orchestrator: Participate and submit model update

&nbsp;   end

&nbsp;   

&nbsp;   Orchestrator->>Orchestrator: Aggregate model updates

&nbsp;   Orchestrator->>Orchestrator: Run NFR Audit Function (measure contributions)

&nbsp;   Orchestrator->>Client: Mint and distribute NFR tokens as rewards



&nbsp;   Client->>DEX: Sell earned tokens to Sponsor's buy orders

&nbsp;   DEX->>Client: Send payment

&nbsp;   DEX->>DEX: Update token prices based on trade

```



\#### \*\*4. Detailed Logic\*\*



\*   \*\*Price Discovery via AMM:\*\*

&nbsp;   The DEX will be implemented as a \*\*Constant Product Automated Market Maker (AMM)\*\*, similar to Uniswap V2. For each NFR token, there will be a liquidity pool (e.g., SU-T/USD). The price is determined by the ratio of assets in the pool, following the `x \* y = k` formula. When the Sponsor places buy orders, it adds demand, and when Clients sell their earned tokens, they add supply. This decentralized mechanism allows the marginal value of each NFR to be discovered continuously and autonomously without a central price-setter.



\*   \*\*The `NFR Audit Function`:\*\*

&nbsp;   This is the core smart contract logic run by the Orchestrator. It acts as the system's "trusted oracle."

&nbsp;   \*   \*\*Inputs:\*\* Aggregated model update, individual client contributions, real-time carbon intensity data for each client's location.

&nbsp;   \*   \*\*Process:\*\* For each participating client, it executes the mathematical formulas defined in the `formal\_model.md` to calculate the exact quantity of AC-T, FA-T, and SU-T to be awarded.

&nbsp;   \*   \*\*Outputs:\*\* Triggers the minting function of the NFR token contracts to issue new tokens directly to the clients' wallets.



---



