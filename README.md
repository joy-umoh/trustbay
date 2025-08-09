# TrustBay - Enterprise Commerce Protocol

[![Clarity](https://img.shields.io/badge/Clarity-v3-blue?logo=stacks)](https://clarity-lang.org/)
[![Stacks](https://img.shields.io/badge/Stacks-Blockchain-orange)](https://www.stacks.co/)
[![License](https://img.shields.io/badge/License-ISC-green)](./LICENSE)

> A next-generation commerce infrastructure built on Stacks blockchain that revolutionizes digital commerce through trustless transactions, dynamic pricing mechanisms, and community-driven quality assurance.

## 🌟 Overview

TrustBay establishes a new paradigm for digital commerce by eliminating traditional intermediaries while maintaining enterprise-grade security and user experience. The protocol transforms traditional e-commerce limitations into blockchain advantages, creating a transparent, efficient, and globally accessible marketplace that scales with network effects.

### Core Features

- **🏪 Merchant Authentication System**: Cryptographically verified seller profiles with multi-tier reputation scoring and community validation
- **⚡ Hybrid Trading Engine**: Seamlessly integrates fixed-price transactions with real-time auction mechanics for optimal price discovery
- **🔐 Autonomous Settlement**: Bitcoin-secured payment processing with instant finality and automated dispute resolution
- **🎯 Decentralized Quality Control**: Immutable review system powered by stake-weighted community governance
- **💰 Economic Sustainability**: Self-sustaining fee structure that rewards network participation and platform development

## 🏗️ Architecture

### Smart Contract Structure

```text
TrustBay Protocol
├── Merchant Management
│   ├── Brand Registration
│   └── Verification System
├── Commerce Engine
│   ├── Direct Sales
│   └── Auction System
├── Quality Assurance
│   └── Review System
└── Economic Layer
    └── Fee Distribution
```

### Data Models

| Entity | Description | Key Attributes |
|--------|-------------|----------------|
| **Brands** | Merchant profiles | `name`, `verified`, `created-at` |
| **Products** | Item listings | `brand`, `name`, `description`, `price`, `is-auction` |
| **Auctions** | Time-bound bidding | `end-block`, `highest-bid`, `highest-bidder` |
| **Reviews** | Community feedback | `rating`, `comment`, `timestamp` |

## 🚀 Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Stacks Wallet](https://www.hiro.so/wallet) or compatible

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/joy-umoh/trustbay.git
   cd trustbay
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run tests**

   ```bash
   npm test
   ```

4. **Deploy locally**

   ```bash
   clarinet console
   ```

### Project Structure

```text
trustbay/
├── contracts/
│   └── trustbay.clar          # Main protocol contract
├── tests/
│   └── trustbay.test.ts       # Test suite
├── settings/
│   ├── Devnet.toml           # Development configuration
│   ├── Testnet.toml          # Testnet settings
│   └── Mainnet.toml          # Production settings
├── Clarinet.toml             # Project configuration
└── package.json              # Dependencies and scripts
```

## 📚 API Reference

### Merchant Functions

#### Register Brand

```clarity
(register-brand (name (string-ascii 50)))
```

Register a new merchant profile on the platform.

**Parameters:**

- `name`: Merchant brand name (1-50 characters)

**Returns:** `(response bool uint)`

#### Verify Brand (Admin Only)

```clarity
(verify-brand (brand principal))
```

Verify a merchant for trusted status (contract owner only).

### Product Management

#### List Product

```clarity
(list-product 
  (name (string-ascii 100))
  (description (string-ascii 500))
  (price uint))
```

Create a fixed-price product listing.

**Parameters:**

- `name`: Product name (1-100 characters)
- `description`: Product description (1-500 characters)
- `price`: Price in microSTX (> 0)

#### Purchase Product

```clarity
(purchase-product (product-id uint))
```

Execute instant purchase with automated settlement.

### Auction System

#### Create Auction

```clarity
(create-auction
  (name (string-ascii 100))
  (description (string-ascii 500))
  (min-price uint)
  (duration uint))
```

Initialize a time-bound auction with reserve pricing.

**Parameters:**

- `duration`: Auction duration in blocks (minimum 10)
- `min-price`: Reserve price in microSTX

#### Place Bid

```clarity
(place-bid (product-id uint) (bid-amount uint))
```

Submit a competitive bid with automatic refund mechanism.

#### End Auction

```clarity
(end-auction (product-id uint))
```

Finalize auction and execute winning transaction.

### Quality Assurance

#### Add Review

```clarity
(add-review
  (product-id uint)
  (rating uint)
  (comment (string-ascii 200)))
```

Submit immutable product review and rating.

**Parameters:**

- `rating`: Score from 1-5
- `comment`: Review text (1-200 characters)

### Read-Only Functions

```clarity
;; Query functions
(get-product (product-id uint))
(get-brand (brand principal))
(get-auction (product-id uint))
(get-review (product-id uint) (reviewer principal))
```

## 🧪 Testing

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage report
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Categories

- **Unit Tests**: Individual function testing
- **Integration Tests**: Multi-contract interactions
- **Economic Tests**: Fee calculation and distribution
- **Security Tests**: Access control and validation

### Example Test

```typescript
import { describe, expect, it } from "vitest";

describe("TrustBay Protocol", () => {
  it("should register a new brand", () => {
    const { result } = simnet.callPublicFn(
      "trustbay",
      "register-brand",
      [Cl.stringAscii("TestBrand")],
      address1
    );
    expect(result).toBeOk(Cl.bool(true));
  });
});
```

## 💼 Economic Model

### Fee Structure

- **Platform Fee**: 2.5% (25 basis points) on all transactions
- **Fee Distribution**:
  - Protocol Development: 60%
  - Community Rewards: 25%
  - Infrastructure: 15%

### Revenue Streams

1. **Transaction Fees**: Primary revenue from sales and auctions
2. **Verification Fees**: Premium merchant verification services
3. **Advanced Features**: Enhanced listing capabilities

## 🔒 Security Features

### Access Control

- **Role-based permissions** for administrative functions
- **Merchant verification** system for trusted sellers
- **Community governance** for dispute resolution

### Economic Security

- **Collateral requirements** for high-value auctions
- **Automated escrow** for all transactions
- **Slashing mechanisms** for malicious behavior

### Data Integrity

- **Immutable reviews** prevent manipulation
- **Cryptographic verification** of all transactions
- **Blockchain audit trail** for complete transparency

## 🛣️ Roadmap

### Phase 1: Foundation (Current)

- [x] Core protocol implementation
- [x] Basic testing suite
- [ ] Security audit
- [ ] Testnet deployment

### Phase 2: Enhancement

- [ ] Advanced auction mechanisms (Dutch, English, Sealed-bid)
- [ ] Multi-token support (SIP-010 tokens)
- [ ] Reputation scoring algorithms
- [ ] Mobile SDK development

### Phase 3: Ecosystem

- [ ] Third-party integrations
- [ ] DAO governance implementation
- [ ] Cross-chain bridge support
- [ ] Enterprise API suite

### Phase 4: Scale

- [ ] Layer 2 optimizations
- [ ] Global merchant onboarding
- [ ] Institutional partnerships
- [ ] Regulatory compliance framework

## 🤝 Contributing

We welcome contributions from the community! Please read our [Contributing Guidelines](./CONTRIBUTING.md) before submitting pull requests.

### Development Workflow

1. **Fork** the repository
2. **Create** a feature branch
3. **Implement** your changes
4. **Add tests** for new functionality
5. **Run** the test suite
6. **Submit** a pull request

### Code Standards

- Follow [Clarity best practices](https://docs.stacks.co/clarity/best-practices)
- Write comprehensive tests for all functions
- Document public interfaces thoroughly
- Use meaningful variable and function names

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](./LICENSE) file for details.
