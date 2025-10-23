# Insurance Captive Management

Smart contract system that enables captive insurance managers to handle company formation, regulatory compliance, claims processing, and financial reporting. This decentralized platform provides transparency and immutability for captive insurance operations.

## How It Works

The contract manages the complete lifecycle of captive insurance companies—from formation through regulatory approval to active operations. Companies start in "pending" status and must receive regulatory approval before activation. Once active, they can process claims, submit financial reports, and maintain compliance records.

## Core Capabilities

- Company formation with ownership tracking and regulatory status management
- Claims filing and processing with approval workflows
- Financial reporting with period-based tracking (premiums, claims, reserves)
- Compliance record submission and review coordination
- Multi-tier access control (contract owner vs company owner)

Using composite keys for financial reports (company-id + period) and compliance records (company-id + record-id) allows efficient organization of time-series data. The regulatory workflow ensures companies can't file claims until fully approved and activated.
