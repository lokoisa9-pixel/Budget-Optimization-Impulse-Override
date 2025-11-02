# Budget-Optimization-Impulse-Override

## Overview

Budget-Optimization-Impulse-Override is a blockchain-based system designed to bring transparency and control to online shopping behaviors and subscription management. The system balances spreadsheets against midnight online carts of mysterious gadgets while providing visibility into recurring charges that often go unnoticed.

## Description

This project implements smart contracts on the Stacks blockchain using Clarity to create a decentralized solution for managing impulse purchases and subscription tracking. By leveraging blockchain technology, users gain immutable records of their spending patterns and subscription commitments.

## Smart Contracts

### 1. wishlist-to-cart-pipeline

An ETL (Extract, Transform, Load) pipeline that transforms 'maybe someday' items into 'arriving tomorrow' purchases. This contract:

- Tracks items in wishlist state
- Monitors conversion from wishlist to cart
- Records purchase decisions and timestamps
- Provides analytics on impulse buying patterns
- Enables users to set purchase thresholds and alerts

### 2. subscription-fog-of-war

Maps recurring charges you forgot about, then politely asks if you're sure again. This contract:

- Maintains a registry of active subscriptions
- Tracks subscription renewal dates and amounts
- Sends alerts before renewal charges
- Provides subscription analytics and insights
- Allows users to mark subscriptions for review or cancellation

## Architecture

The system is built using:

- **Clarity Smart Contracts**: Core business logic running on Stacks blockchain
- **Clarinet**: Development and testing framework
- **No Cross-Contract Calls**: Each contract operates independently for maximum security and simplicity

## Features

- **Transparency**: All transactions and state changes are recorded on-chain
- **User Control**: Users maintain full ownership of their data
- **Privacy**: Personal financial data stays under user control
- **Immutability**: Historical records cannot be altered
- **Decentralization**: No central authority controls the system

## Getting Started

### Prerequisites

- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd Budget-Optimization-Impulse-Override

# Install dependencies
npm install
```

### Development

```bash
# Check contract syntax
clarinet check

# Run tests
npm test

# Start local development environment
clarinet integrate
```

## Contract Interactions

### Wishlist to Cart Pipeline

Users can:
- Add items to wishlist
- Move items to cart
- Complete purchases
- View purchase history
- Set spending limits

### Subscription Fog of War

Users can:
- Register subscriptions
- View all active subscriptions
- Set renewal reminders
- Mark subscriptions for review
- Track spending over time

## Security Considerations

- All contracts are independently auditable
- No external dependencies or trait usage
- Simple, clean implementations following best practices
- Read-only functions for data queries
- Protected write operations requiring proper authorization

## Testing

The project includes comprehensive test suites for both contracts. Run tests using:

```bash
clarinet test
```

## Contributing

Contributions are welcome! Please follow the standard fork and pull request workflow.

## License

MIT License - see LICENSE file for details

## Support

For questions and support, please open an issue in the GitHub repository.

## Roadmap

- [ ] Enhanced analytics dashboard
- [ ] Mobile wallet integration
- [ ] Multi-chain support
- [ ] AI-powered spending insights
- [ ] Social features for accountability

## Acknowledgments

Built with Clarity and Clarinet on the Stacks blockchain.
